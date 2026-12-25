# CueLingo

App móvil Android para aprender sobre IA poco a poco, con sesiones diarias cortas. De momento, para un solo usuario.

## Proyecto
- Stack: .NET 10 MAUI (C#), solo Android. Código en `CueLingo/`.
- Compilar: GitHub Actions (`.github/workflows/android.yml`). En local: `dotnet publish CueLingo -f net10.0-android -c Release`
- Probar: instalar el APK de la última release en el móvil.

## Flujo de trabajo
- Trabajar siempre en una rama y abrir un pull request; no hacer commits directos en `main`.
- Fusionar el PR solo cuando el usuario lo pida (la puesta en marcha inicial del repo lo incluye).
- No guardar contraseñas, tokens, claves de firma, datos personales ni información de empresa (el repo es público).

## Registro de cambios
Cada cambio importante (funcionalidad nueva, cambio que rompe compatibilidad, cambio de arquitectura) se añade a `CHANGELOG.json` en el mismo PR.

Campos de cada entrada:
- `fecha`: AAAA-MM-DD
- `version`: versión del proyecto (semver: MAYOR.MENOR.PARCHE)
- `codigo`: correlativo `CHG-0001`, `CHG-0002`...
- `pr`: número del pull request
- `descripcion`: resumen breve

`version_actual` coincide con la versión de la última entrada y es la versión que muestra Android.
