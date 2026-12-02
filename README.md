"""
API REST - Solemne 3: Control de Recargas de Bencina para Vehículo Familiar.
Versión todo-en-uno para correr en GitHub Codespaces o localmente con Flask + SQLite.
"""

import json
import math
import sqlite3
from datetime import datetime
from urllib.parse import urlparse, parse_qs

from flask import Flask, request, jsonify, g

# ============================================================
# CONFIGURACIÓN
# ============================================================
VERSION = "1.0.0"
CAMPOS = ["fecha", "kilometraje", "litros", "costo_total", "estacion"]

MAX_CARGAS = 100
MAX_TEXTO = 60
MAX_LITROS = 200
MAX_COSTO = 1000000
MAX_CUERPO = 2048

PRESUPUESTO_MENSUAL_MAX = 120000

DB_PATH = "cargas.db"

app = Flask(__name__)


# ============================================================
# BASE DE DATOS
# ============================================================
def get_db():
    if "db" not in g:
        g.db = sqlite3.connect(DB_PATH)
        g.db.row_factory = sqlite3.Row
    return g.db


@app.teardown_appcontext
def close_db(exception):
    db = g.pop("db", None)
    if db is not None:
        db.close()


def init_db():
    with sqlite3.connect(DB_PATH) as db:
        db.execute("""
            CREATE TABLE IF NOT EXISTS cargas (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                fecha TEXT NOT NULL,
                kilometraje INTEGER NOT NULL,
                litros REAL NOT NULL,
                costo_total INTEGER NOT NULL,
                estacion TEXT NOT NULL
            )
        """)
        db.commit()


# ============================================================
# UTILIDADES
# ============================================================
def con_calculos(fila):
    litros = fila["litros"] if fila["litros"] else 0
    costo = fila["costo_total"] if fila["costo_total"] else 0
    precio_litro = round(costo / litros, 1) if litros > 0 else 0
    estado_presupuesto = (
        "Presupuesto Excedido (> $120.000)"
        if costo > PRESUPUESTO_MENSUAL_MAX
        else "Dentro del Presupuesto"
    )
    res = dict(fila)
    res["precio_por_litro_clp"] = precio_litro
    res["estado_presupuesto"] = estado_presupuesto
    return res


def validar(datos, parcial=False):
    if not isinstance(datos, dict):
        return "El cuerpo debe ser un objeto JSON"
    desconocidos = [c for c in datos if c not in CAMPOS]
    if desconocidos:
        return f"Campos no permitidos: {desconocidos}. Use {CAMPOS}"
    if parcial and not datos:
        return f"Envíe al menos un campo de {CAMPOS}"
    if not parcial:
        faltan = [c for c in CAMPOS if c not in datos]
        if faltan:
            return f"Faltan campos obligatorios: {faltan}"
    if "fecha" in datos:
        f = datos["fecha"]
        if not isinstance(f, str) or len(f) != 10:
            return "'fecha' debe ser un texto YYYY-MM-DD"
    if "kilometraje" in datos:
        km = datos["kilometraje"]
        if isinstance(km, bool) or not isinstance(km, (int, float)) or km < 0 or km > 1000000:
            return "'kilometraje' debe ser un entero válido"
    if "litros" in datos:
        l = datos["litros"]
        if isinstance(l, bool) or not isinstance(l, (int, float)) or not math.isfinite(l) or l <= 0 or l > MAX_LITROS:
            return f"'litros' debe ser número positivo hasta {MAX_LITROS}"
    if "costo_total" in datos:
        c = datos["costo_total"]
        if isinstance(c, bool) or not isinstance(c, (int, float)) or not math.isfinite(c) or c <= 0 or c > MAX_COSTO:
            return f"'costo_total' debe ser entero positivo hasta {MAX_COSTO}"
    if "estacion" in datos:
        e = datos["estacion"]
        if not isinstance(e, str) or not e.strip() or len(e.strip()) > MAX_TEXTO:
            return f"'estacion' debe ser texto no vacío hasta {MAX_TEXTO} caracteres"
    return None


# ============================================================
# RUTA RAIZ
# ============================================================
@app.route("/", methods=["GET", "OPTIONS"])
def raiz():
    if request.method == "OPTIONS":
        return "", 204
    return jsonify({
        "api": "API REST - Control de Recargas de Bencina",
        "version": VERSION,
        "endpoints": [
            "GET /cargas",
            "GET /cargas?estacion=Shell",
            "GET /cargas/{id}",
            "POST /cargas",
            "PUT /cargas/{id}",
            "PATCH /cargas/{id}",
            "DELETE /cargas/{id}",
        ],
    })


# ============================================================
# /cargas
# ============================================================
@app.route("/cargas", methods=["GET", "POST", "OPTIONS"])
def cargas():
    if request.method == "OPTIONS":
        return "", 204

    db = get_db()

    if request.method == "GET":
        estacion = request.args.get("estacion")
        if estacion:
            filas = db.execute(
                "SELECT * FROM cargas WHERE lower(estacion) = lower(?) ORDER BY id LIMIT ?",
                (estacion, MAX_CARGAS),
            ).fetchall()
        else:
            filas = db.execute(
                "SELECT * FROM cargas ORDER BY id LIMIT ?", (MAX_CARGAS,)
            ).fetchall()
        return jsonify({
            "total": len(filas),
            "cargas": [con_calculos(f) for f in filas],
        })

    if request.method == "POST":
        if request.content_length and request.content_length > MAX_CUERPO:
            return jsonify({"error": f"El cuerpo supera {MAX_CUERPO} bytes"}), 413
        if not request.is_json:
            return jsonify({"error": "El cuerpo no es JSON válido"}), 400
        datos = request.get_json(silent=True)
        if datos is None:
            return jsonify({"error": "El cuerpo no es JSON válido"}), 400

        error = validar(datos)
        if error:
            return jsonify({"error": error}), 400

        total = db.execute("SELECT COUNT(*) AS n FROM cargas").fetchone()["n"]
        if total >= MAX_CARGAS:
            return jsonify({"error": f"Máximo de {MAX_CARGAS} registros alcanzado"}), 409

        cur = db.execute(
            "INSERT INTO cargas (fecha, kilometraje, litros, costo_total, estacion) "
            "VALUES (?, ?, ?, ?, ?)",
            (
                datos["fecha"].strip(),
                int(datos["kilometraje"]),
                float(datos["litros"]),
                int(datos["costo_total"]),
                datos["estacion"].strip(),
            ),
        )
        db.commit()
        fila = db.execute("SELECT * FROM cargas WHERE id = ?", (cur.lastrowid,)).fetchone()
        nueva = con_calculos(fila)
        respuesta = jsonify(nueva)
        respuesta.headers["Location"] = f"/cargas/{nueva['id']}"
        return respuesta, 201

    return jsonify({"error": "Método no permitido"}), 405


# ============================================================
# /cargas/{id}
# ============================================================
@app.route("/cargas/<id_carga>", methods=["GET", "PUT", "PATCH", "DELETE", "OPTIONS"])
def carga_por_id(id_carga):
    if request.method == "OPTIONS":
        return "", 204

    if not id_carga.isdigit():
        return jsonify({"error": "El ID debe ser un entero"}), 400

    id_carga = int(id_carga)
    db = get_db()
    fila = db.execute("SELECT * FROM cargas WHERE id = ?", (id_carga,)).fetchone()

    if fila is None:
        return jsonify({"error": f"No existe la carga con ID {id_carga}"}), 404

    if request.method == "GET":
        return jsonify(con_calculos(fila))

    if request.method in ("PUT", "PATCH"):
        if request.content_length and request.content_length > MAX_CUERPO:
            return jsonify({"error": f"El cuerpo supera {MAX_CUERPO} bytes"}), 413
        datos = request.get_json(silent=True)
        if datos is None:
            return jsonify({"error": "El cuerpo no es JSON válido"}), 400

        error = validar(datos, parcial=(request.method == "PATCH"))
        if error:
            return jsonify({"error": error}), 400

        actual = dict(fila)
        nuevo = {**actual, **datos}
        db.execute(
            "UPDATE cargas SET fecha = ?, kilometraje = ?, litros = ?, costo_total = ?, estacion = ? "
            "WHERE id = ?",
            (
                str(nuevo["fecha"]).strip(),
                int(nuevo["kilometraje"]),
                float(nuevo["litros"]),
                int(nuevo["costo_total"]),
                str(nuevo["estacion"]).strip(),
                id_carga,
            ),
        )
        db.commit()
        fila_actualizada = db.execute(
            "SELECT * FROM cargas WHERE id = ?", (id_carga,)
        ).fetchone()
        return jsonify(con_calculos(fila_actualizada))

    if request.method == "DELETE":
        db.execute("DELETE FROM cargas WHERE id = ?", (id_carga,))
        db.commit()
        return jsonify({
            "mensaje": f"Carga {id_carga} eliminada exitosamente",
            "eliminada": con_calculos(fila),
        })

    return jsonify({"error": "Método no permitido"}), 405


# ============================================================
# MANEJADOR DE ERRORES
# ============================================================
@app.errorhandler(404)
def no_encontrado(e):
    return jsonify({"error": "Ruta no encontrada"}), 404


@app.errorhandler(405)
def metodo_no_permitido(e):
    return jsonify({"error": "Método no permitido"}), 405


@app.errorhandler(500)
def error_interno(e):
    return jsonify({"error": "Error interno del servidor"}), 500


# ============================================================
# MAIN
# ============================================================
if __name__ == "__main__":
    init_db()
    app.run(host="0.0.0.0", port=5000, debug=True)
