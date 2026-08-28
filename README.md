# Devpefer Software

Repositorio oficial de distribución de aplicaciones desarrolladas y publicadas por Devpefer.

Este repositorio se utiliza exclusivamente para publicar instaladores, archivos ejecutables, notas de versión y documentación relacionada. No contiene el código fuente de las aplicaciones y no constituye un proyecto de código abierto.

## Descargas oficiales

Los instaladores se publican en:

https://github.com/devpefer/devpefer-software/releases

Cada publicación podrá incluir:

- Número de versión
- Fecha de publicación
- Sistemas operativos compatibles
- Arquitectura requerida
- Notas de la versión
- Tamaño del instalador
- Hash SHA-256 para verificar su integridad

No descargues aplicaciones de Devpefer desde páginas o enlaces que no estén identificados como canales oficiales.

## Verificación de archivos

En Windows puedes comprobar el hash SHA-256 de un instalador ejecutando:

```powershell
Get-FileHash .\NombreDelInstalador.exe -Algorithm SHA256
