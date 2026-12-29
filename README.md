# Despeja: versiones instalables

Aquí se publican los instaladores de **Despeja**, una aplicación para Windows 10 y 11 que analiza todos tus discos, explica qué ocupa el espacio y propone qué quitar.

## Instalar

1. Descarga `Despeja-Setup-x.y.z.exe` de la [última versión](../../releases/latest) y ábrelo.
2. Si Windows muestra «Windows protegió su PC», pulsa **Más información** y **Ejecutar de todas formas**. Sale porque el instalador no lleva un certificado comercial de firma.

No necesita permisos de administrador. Si falta .NET 8, el instalador lo descarga de Microsoft y Windows pide permiso para instalarlo.

## Actualizaciones

La aplicación comprueba este repositorio al abrirse, descarga la versión nueva y la instala al cerrar. Se puede desactivar en Ajustes.

El archivo `.firma` de cada versión lo usa la propia aplicación para comprobar que el instalador es auténtico. No hace falta descargarlo.
