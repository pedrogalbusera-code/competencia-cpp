# 🏆 Sistema de Torneo por Disciplinas

Ejercicio de programación orientada a objetos en C++ desarrollado para la materia **Programación II** de la Tecnicatura en Programación.

## 📋 Descripción

Simula un torneo deportivo donde múltiples competidores participan en distintas disciplinas. Cada disciplina tiene un handicap propio, y el puntaje final de cada competidor depende de su posición en cada disciplina multiplicada por ese handicap.

El sistema responde dos preguntas:
- ¿Quién es el **ganador** del torneo y con cuántos puntos?
- ¿Qué competidor **gastó más dinero** en inscripciones?

## 🗂️ Estructura de datos

El programa utiliza una **estructura tipo guirnalda**:

```
TORNEO
  └── DISCIPLINA → DISCIPLINA → DISCIPLINA → NULL
          └── COMPETIDOR → COMPETIDOR → NULL
```

- `TORNEO`: clase principal que contiene la lista de disciplinas.
- `DISCIPLINA`: cada nodo tiene nombre, handicap y lista de competidores en orden de clasificación.
- `COMPETIDOR`: cada nodo representa un participante inscripto en esa disciplina.

## ⚙️ Conceptos aplicados

- Programación Orientada a Objetos (clases, constructores, destructores)
- Listas enlazadas simples
- Estructura guirnalda (lista de listas)
- Memoria dinámica con `new`
- Punteros y manejo de strings en C

## 🔢 Sistema de puntaje

| Posición | Puntos |
|----------|--------|
| 1° | 10 |
| 2° | 9 |
| 3° | 8 |
| 4° | 7 |
| 5° | 6 |
| Resto | 2 |

Puntaje final = posición × handicap de la disciplina  
Costo de inscripción = $1000 × handicap

## 🛠️ Compilación

```bash
g++ competencia.cpp -o competencia
./competencia
```

> Requiere compilador g++ con soporte C++11 o superior.

## 📚 Materia

**Programación II** — Tecnicatura en Programación  
Temas: listas enlazadas, guirnaldas, OOP en C++
