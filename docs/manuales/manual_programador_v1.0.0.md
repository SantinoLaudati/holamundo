---
tipo: manual
kicker: Manual del Programador
titulo: Hola Mundo LPR 2026
subtitulo: Actividad 2 – El taller del programador
proyecto: holamundo
actividad: Actividad 2 – LPR 2026
version: v1.0.0
salida: manual_programador_v1.0.0.pdf
---

**Autor:** Santino Laudati – 5.º 3.ª · Cuenta de GitHub: [SantinoLaudati](https://github.com/SantinoLaudati)

# 1. Propósito del documento

Este manual explica cómo preparar el entorno de desarrollo (VS Code + MinGW/MSYS2 o OnlineGDB), la estructura del proyecto **holamundo** y cómo compilar y ejecutar el primer programa en C++.

# 2. Configuración del entorno

1. Instalar **Visual Studio Code** y las extensiones: `C/C++` (Microsoft), `C/C++ Extension Pack` y `Code Runner`.
2. Instalar **MSYS2** (`mingw-w64-ucrt-x86_64-gcc`) y agregar `C:\msys64\ucrt64\bin` al **Path** de Windows. En equipos del laboratorio sin permisos de administrador, utilizar **OnlineGDB**.
3. Verificar el compilador con `g++ --version`.

# 3. Estructura del repositorio

```
holamundo/
├── .gitignore
├── LICENSE
├── README.md
├── docs/InformeProyectoholamundo.pdf
├── docs/manuales/manual_programador_v1.0.0.(md|pdf)
├── src/main.cpp
└── capturas/
```

# 4. Referencia del código (`src/main.cpp`)

| Elemento | Función |
|---|---|
| `#include <iostream>` | Incluye la biblioteca estándar de entrada/salida (`cout`, `cin`). |
| `using namespace std;` | Permite utilizar identificadores estándar sin prefijo `std::`. |
| `int main()` | Punto de entrada principal del programa en C++. |
| `return 0;` | Indica al sistema operativo que el programa finalizó sin errores. |

# 5. Compilación y ejecución

```powershell
g++ src/main.cpp -o src/holamundo.exe
.\src\holamundo.exe
```