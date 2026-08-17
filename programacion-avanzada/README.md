# Sistema de gestion academica

Proyecto realizado para la materia **Programacion Avanzada** de la Tecnicatura Universitaria en Programacion de la **Universidad Nacional Guillermo Brown (UNaB)**.

La aplicacion permite administrar alumnos, profesores y materias desde una interfaz de consola. El objetivo academico es aplicar programacion orientada a objetos, herencia, abstraccion y persistencia de datos.

## Funcionalidades

- Alta, baja, modificacion y consulta de alumnos.
- Alta, baja, modificacion y consulta de profesores.
- Gestion de materias, docentes y estudiantes inscriptos.
- Persistencia local mediante archivos JSON.
- Validacion basica de fechas y opciones del menu.

## Tecnologias

- Python 3
- Biblioteca estandar de Python
- JSON para persistencia

No requiere dependencias externas.

## Ejecucion

```bash
git clone https://github.com/alexanderhuth98/Academicos.git
cd Academicos/programacion-avanzada
python main.py
```

## Estructura

```text
.
|-- main.py          # Menu y operaciones principales
|-- usuario.py       # Clase abstracta base
|-- alumno.py        # Modelo de alumno
|-- profesor.py      # Modelo de profesor
|-- materia.py       # Modelo de materia
|-- persistencia.py  # Lectura y escritura de JSON
|-- alumnos.json
|-- profesores.json
`-- materias.json
```

## Contexto academico

- Institucion: Universidad Nacional Guillermo Brown
- Carrera: Tecnicatura Universitaria en Programacion
- Materia: Programacion Avanzada
- Docente: Felipe Morales
