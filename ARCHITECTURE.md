# Arquitectura · 2612/c

## Entrada y datos

index.html reúne navegación, estilos, imágenes embebidas y comportamiento de la portada. El pie enlaza a herramientas/index.html.

## Componentes y dependencias

Las carpetas encuestas/ y herramientas/ tienen contenidos separados. Informe_La_Carlota.html es un informe independiente de la portada.

## Verificación de extremo a extremo

Comprobá el menú en pantalla angosta, los enlaces internos, el logo y la navegación al pie. Abrí el informe por su ruta directa.


## Pruebas de la actualización

Publicá marca.png junto a index.html. El archivo conserva el PNG original. Probá el logotipo con caché vacía y el menú a 375 px. Las rutas de herramientas, encuestas e informes se mantienen.

[Volver al proyecto](README.md)

## Navegación móvil

El bloque de navegación al final del HTML usa pushState y popstate para cerrar una capa por vez mediante sus controles. Al cambiar esos controles, revisar los selectores de layers y probar el cierre manual y con Atrás.

## Control de publicación

Ejecutá `python3 tests/sitio.py` antes de integrar cambios. Verifica metadatos, dependencias locales, sintaxis JavaScript y los controles de datos disponibles. Si cambia la interfaz, revisá el teclado y el ancho móvil.
