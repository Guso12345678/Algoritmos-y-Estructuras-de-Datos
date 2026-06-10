# 🎲 Trivial — Juego de preguntas por consola
 
Proyecto final de la asignatura **Algoritmos y Estructuras de Datos** (IMAT 1ºB).  
Implementación en Python de un juego tipo Trivial para múltiples jugadores, con preguntas de verdadero/falso en cuatro categorías temáticas.
 
---
 
## 📋 Descripción
 
El jugador lanza un dado virtual que determina la categoría de la pregunta. Si acierta 3 preguntas de una misma categoría, consigue el quesito de esa categoría. El primer jugador en conseguir los 4 quesitos gana la partida.
 
**Categorías:**
- 🌍 Geografía
- 📜 Historia
- ⚗️ Ciencias Naturales
- ⚽ Deportes
---
 
## 🗂️ Estructura del proyecto
 
```
trivial/
├── MAINPROYECTOFINAL.py        # Punto de entrada y lógica del juego
├── FUNCIONESPROYECTOFINAL.py   # Funciones auxiliares (menú, dado, opciones)
├── OBJETOSPROYECTOFINAL.py     # Clase Jugador con atributos y métodos
└── README.md
```
 
| Archivo | Responsabilidad |
|---|---|
| `MAIN...` | Flujo principal, preguntas y turno de cada jugador |
| `FUNCIONES...` | Menú de bienvenida, lectura de jugadores, tirada de dado |
| `OBJETOS...` | Clase `Jugador`: puntuación, quesitos y condición de victoria |
 
---
 
## ▶️ Cómo ejecutar
 
**Requisitos:** Python 3.x
 
```bash
# Clona el repositorio
git clone https://github.com/tuusuario/trivial-python.git
cd trivial-python
 
# Ejecuta el juego
python MAINPROYECTOFINAL.py
```
 
El programa pedirá el número de jugadores y sus nombres. A partir de ahí, el juego es interactivo por consola.
 
---
 
## 🎮 Cómo se juega
 
1. Se indica el número de jugadores (1–4) y sus nombres.
2. En cada turno, se lanza un dado virtual (1–4) que asigna una categoría.
3. Aparece una pregunta de verdadero/falso en inglés.
4. El jugador responde escribiendo `True` o `False`.
5. Con **3 respuestas correctas** en una categoría se obtiene su quesito.
6. El jugador que complete los **4 quesitos** gana la partida.
---
 
## 🧱 Diseño orientado a objetos
 
La clase `Jugador` encapsula el estado completo de cada participante:
 
```python
jugador = Jugador(
    name="Pablo",
    sportquestion=0,   # respuestas correctas por categoría
    historyquestion=0,
    geographyquestion=0,
    sciencequestion=0,
    sport_cheese=False,    # quesitos obtenidos
    history_cheese=False,
    geography_cheese=False,
    science_cheese=False
)
```
 
El método `sumarpreg(tematica)` actualiza el contador de la categoría y activa automáticamente el quesito al alcanzar 3 aciertos. Cuando los 4 quesitos están activos, `is_full` pasa a `True` y el juego termina.
 
---
 
## 🛠️ Tecnologías
 
- Python 3
- Módulo `random` — tirada de dado y selección aleatoria de preguntas
- Módulo `time` — pausa entre turnos
- Programación orientada a objetos
---
 
## 👥 Autores
 
- **Pablo Güell**
- **Guzman Pérez**
Proyecto entregado en mayo de 2023 — IMAT 1ºB, Algoritmos y Estructuras de Datos.
