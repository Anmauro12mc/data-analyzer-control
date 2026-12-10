# data-analyzer-control

Control y distribución de **Data Analyzer** (Baker Tilly). Este repositorio es público y **no tiene código ni datos**:
solo el interruptor y las versiones compiladas del programa.

## estado.json (lo edita el administrador)

- `"activo": false` → nadie puede abrir Data Analyzer; si está abierto muestra la página de mantenimiento y se
  cierra en pocos minutos. `true` lo vuelve a habilitar.
- `"mensaje"` → texto que ven los usuarios mientras está apagado.
- `"usuarios_bloqueados"` → usuarios (nombre de usuario o correo) que no pueden entrar.

Si este repositorio se borra o se vuelve privado, Data Analyzer queda bloqueado en todos los PCs.

## version.json y Releases (no editar a mano)

Los escribe la compilación automática del repositorio privado. Al abrir **DataAnalyzer.exe** cada PC compara su
versión con `version.json`; si hay una nueva la descarga, verifica el sha256 y se actualiza sola.
