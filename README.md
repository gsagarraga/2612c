# 2612/c

[Abrir el proyecto](https://gsagarraga.github.io/2612c/) · [Más proyectos de Gonzalo Sagarraga](https://gsagarraga.github.io/)

Sitio de servicios de relevamiento, tableros, estudios de mercado y comunicación para municipios e instituciones de Córdoba.

Recorré las líneas de trabajo en la portada y accedé a las herramientas desde el pie.

## Vista local

Desde la raíz del repositorio, ejecutá `python -m http.server 8000 --bind 127.0.0.1` con Python 3 y abrí [la portada](http://127.0.0.1:8000/). En Windows también podés usar `py` en lugar de `python`. Algunos recursos externos pueden requerir conexión.

## Mantenimiento

- [Arquitectura y recorrido de los datos](ARCHITECTURE.md)
- [Guía de cambios y pruebas](AGENTS.md)
- [Contexto para Claude](CLAUDE.md)
- [Historial](CHANGELOG.md) y [tareas propuestas](TODO.md)


## Identidad visual

<a href="https://gsagarraga.github.io/2612c/"><img src="marca.png" alt="Abrir 2612/c" width="150"></a>

## Verificación local

Ejecutá `python3 tests/sitio.py` desde la raíz antes de publicar. Requiere Python 3 y Node.js.
