# not_android_menu

Usa paneles táctiles para recorrer opciones o editar coordenadas en Android y PC. Puedes activar por separado las integraciones con YSI.

## Documentación

- [Instalación y ejemplos en Pawn](https://github.com/by-not/not_android_menu/wiki/Guia)
- [Cambios, migración y pruebas](https://github.com/by-not/not_android_menu/wiki/Cambios)
- [Referencia en español](https://github.com/by-not/not_android_menu/blob/main/README.es.md) · [English README](https://github.com/by-not/not_android_menu/blob/main/README.md)

## Mejoras de esta versión

- Reabrir el panel activo conserva los valores y recupera el cursor sin volver a crear los elementos.
- Cerrar un panel distinto del activo devuelve falso. El estado se limpia antes de cancelar la selección para evitar cierres repetidos.
- El soporte para argumentos de formato y callbacks base de YSI se puede activar por separado.
