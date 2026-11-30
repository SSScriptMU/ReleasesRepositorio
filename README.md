# PaqueteClubScript (`ReleasesRepositorio`)

![Python-3.8+-blue?logo=python](https://img.shields.io/badge/github-repo-blue?logo=github)
![Release-v0.1.0-brightgreen?logo=github](https://img.shields.io/badge/just%20the%20message-8A2BE2)
![Build-Passing-success](https://img.shields.io/badge/coverage-95%25-orange)

Mi primer paquete `pip` de prueba desarrollado como ejercicio práctico del curso de **Git y GitHub** en **Platzi**. Este proyecto demuestra cómo estructurar un paquete en Python, gestionar versiones mediante *Releases* y automatizar la compilación de distribuciones (`.whl` y `.tar.gz`) usando **GitHub Actions**.

---

## Estructura del Proyecto

```text
ReleasesRepositorio/
├── .github/
│   └── workflows/
│       └── build.yml          # Automatización de compilación con GitHub Actions
├── PaqueteClubScript/
│   └── __init__.py            # Código fuente principal del paquete
├── README.md                  # Documentación del proyecto
└── setup.py                   # Configuración de empaquetado
```

---

## Instalación

Puedes instalar este paquete directamente desde los archivos compilados del **Release** o clonando el repositorio con `pip`:

**Opción 1: Desde el archivo compilado (`.whl`) del último Release**
```bash
pip install https://github.com
```

**Opción 2: Directamente desde el repositorio de GitHub**
```bash
pip install git+https://github.com
```

---

## Ejemplo de Uso

Una vez instalado, importa la función `saludar` en cualquier script de Python:

```python
from PaqueteClubScript import saludar

mensaje = saludar("Platzi")
print(mensaje)
# Salida: Hola Platzi, este es mi primer paquete pip!
```

---

## Automatización (CI/CD)

Cada vez que se publica un nuevo **Release** en este repositorio, un flujo de trabajo de **GitHub Actions** compila automáticamente el código fuente y adjunta los binarios listos para distribución en la sección *Assets*.

---

## Autor

* **SSScriptMU** – *Desarrollo y práctica* – [Perfil de GitHub](https://github.com)
