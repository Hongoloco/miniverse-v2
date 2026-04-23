# Miniverse Alito

Aplicacion local para abrir Miniverse como una ventana tipo app y ver a Codex trabajando mientras programas en Visual Studio Code.

## Abrir

Doble click en:

```text
Miniverse Pixel.cmd
```

Tambien existe un acceso directo en el Escritorio llamado `Miniverse Pixel`.

## Archivos

```text
Miniverse Pixel.cmd   # lanzador principal
MiniverseApp/         # app, scripts y proyecto Miniverse
```

## Verificar conexion

Desde PowerShell:

```powershell
.\MiniverseApp\miniverse-check.ps1
```

Si muestra `API: OK`, `Ventana: OK` y `Codex: conectado`, esta funcionando.

## VS Code

Abre la carpeta `MiniverseApp` en VS Code y usa:

```text
Tasks: Run Task -> Miniverse: Check connection
```
