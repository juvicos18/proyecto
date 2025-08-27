# Proyecto: El impacto de las nuevas tecnologías en la sociedad
# Autor: JOAN JESUS MENA MORENO
# Fecha: 2025
# Descripción: Programa que analiza tecnologías y sus posibles impactos futuros

# ==========================
# UNIDAD 1: CONDICIONALES
# ==========================

def clasificar_impacto(nivel):
    """Clasifica el impacto según un puntaje numérico"""
    if nivel >= 8:
        return "Impacto MUY ALTO 🚀"
    elif 5 <= nivel < 8:
        return "Impacto MEDIO ⚖️"
    else:
        return "Impacto BAJO 🌱"

# ==========================
# UNIDAD 2: ESTRUCTURAS DE DATOS
# ==========================

# Lista de tecnologías
tecnologias = ["Inteligencia Artificial", "Blockchain", "Realidad Virtual", "Biotecnología"]

# Tupla con áreas de impacto
areas = ("Economía", "Salud", "Educación", "Sociedad")

# Diccionario con puntajes hipotéticos de impacto
impactos = {
    "Inteligencia Artificial": {"Economía": 9, "Salud": 8, "Educación": 9, "Sociedad": 7},
    "Blockchain": {"Economía": 8, "Salud": 5, "Educación": 6, "Sociedad": 7},
    "Realidad Virtual": {"Economía": 6, "Salud": 7, "Educación": 8, "Sociedad": 6},
    "Biotecnología": {"Economía": 7, "Salud": 9, "Educación": 6, "Sociedad": 8},
}

# ==========================
# UNIDAD 3: FUNCIONES
# ==========================

def analizar_tecnologia(tecnologia, area="Sociedad"):
    """
    Analiza el impacto de una tecnología en un área específica.
    Si no se especifica área, usa "Sociedad" por defecto.
    """
    if tecnologia in impactos:
        puntaje = impactos[tecnologia][area]
        return f"{tecnologia} en {area}: {clasificar_impacto(puntaje)}"
    else:
        return "Tecnología no encontrada."

# ==========================
# UNIDAD 4: FUNCIONES AVANZADAS
# ==========================

def reporte_general(*args, **kwargs):
    """
    Genera un reporte general de varias tecnologías y áreas.
    *args: lista de tecnologías
    **kwargs: filtros como area="Salud"
    """
    area = kwargs.get("area", "Sociedad")
    print(f"\n📊 REPORTE GENERAL - Área: {area}\n")
    for tecnologia in args:
        print(analizar_tecnologia(tecnologia, area))

# ==========================
# PROGRAMA PRINCIPAL
# ==========================

print("=== El impacto de las nuevas tecnologías en la sociedad ===")
print("Tecnologías disponibles:", tecnologias)

# Ejemplo 1: Analizar una tecnología en un área específica
print("\n👉 Análisis puntual:")
print(analizar_tecnologia("Inteligencia Artificial", "Educación"))
=== El impacto de las nuevas tecnologías en la sociedad ===
Tecnologías disponibles: ['Inteligencia Artificial', 'Blockchain', 'Realidad Virtual', 'Biotecnología']

👉 Análisis puntual:
Inteligencia Artificial en Educación: Impacto MUY ALTO 🚀

👉 Reporte general:

📊 REPORTE GENERAL - Área: Salud

Blockchain en Salud: Impacto BAJO 🌱
Biotecnología en Salud: Impacto MUY ALTO 🚀
# Ejemplo 2: Generar un reporte general con *args y **kwargs
print("\n👉 Reporte general:")
reporte_general("Blockchain", "Biotecnología", area="Salud")
