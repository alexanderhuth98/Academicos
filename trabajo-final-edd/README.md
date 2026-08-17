# Sistema de gestion hospitalaria con estructuras de datos

Trabajo final de la materia **Estructuras de Datos** de la Tecnicatura Universitaria en Programacion de la **Universidad Nacional Guillermo Brown (UNaB)**.

El proyecto aplica arboles y grafos a un sistema de consola para gestionar pacientes, historiales medicos, hospitales y conexiones entre centros de salud.

## Funcionalidades

- Registro, modificacion y eliminacion de pacientes.
- Gestion del historial de cada paciente.
- Organizacion de pacientes mediante un arbol binario de busqueda.
- Registro de hospitales como vertices de un grafo.
- Representacion de distancias entre hospitales mediante aristas.
- Consulta de la red hospitalaria para traslados de urgencia.

## Estructuras implementadas

- Arbol binario de busqueda.
- Arbol general.
- Grafos.
- Cola de prioridad.
- Recorridos y busquedas sobre las estructuras.

## Requisitos

- Python 3.8 o superior.
- No requiere dependencias externas.

## Ejecucion

```bash
git clone https://github.com/alexanderhuth98/Academicos.git
cd Academicos/trabajo-final-edd
python src/main.py
```

## Estructura

```text
.
|-- docs/                # Informe y documentacion academica
`-- src/
    |-- main.py          # Punto de entrada
    |-- models/          # Pacientes y operaciones relacionadas
    |-- graphs/          # Grafos y recorridos
    `-- trees/           # Arboles y cola de prioridad
```

## Equipo

- Alexander Huth
- Lucas Emanuel Diaz
- Jonathan Mangano

Docente: Felipe Morales.

Institucion: Universidad Nacional Guillermo Brown, Tecnicatura Universitaria en Programacion.
