# PaqueteClubScript (`ReleasesRepositorio`)

![Python](https://img.shields.io/badge/Realease-Repositorio-blue?logo=github)
![GitHub release](https://img.shields.io/badge/Python%20Paquete%20pip-8A2BE2)
![Build Status](https://img.shields.io/badge/Packages-V0.1.0-orange)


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
