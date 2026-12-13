# Security Scanner

Escáner de vulnerabilidades en código fuente usando IA (Google Gemini). Lee un archivo, lo envía al modelo y muestra cada hallazgo con su severidad coloreada en la terminal.

Python
Security
Gemini

## Ejemplo de salida

```
---
SEVERITY: CRITICAL
TYPE: SQL Injection
DESCRIPTION: ...
IMPACT: ...
FIX: ...
---
```

## Instalación

```bash
git clone https://github.com/DAMB18/Security_Scanner.git
cd Security_Scanner
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux
pip install -r requirements.txt
```

## Configuración

1. Consigue una clave de API en [Google AI Studio](https://aistudio.google.com/).
2. Copia `.env.example` como `.env` y escribe tu clave:

```
GOOGLE_API_KEY=tu_clave_aqui
```

## Uso

```bash
python scanner.py <ruta_del_archivo>
```

Para probarlo, el repositorio incluye `vulnerable.py`, un archivo **intencionalmente inseguro** (inyección SQL, MD5 para contraseñas, inyección de comandos y credenciales escritas en el código):

```bash
python scanner.py vulnerable.py
```

> Las credenciales de `vulnerable.py` son ficticias y existen solo como ejemplo para el escáner.

## Niveles de severidad

| Nivel | Color |
|-------|-------|
| CRITICAL | Rojo |
| HIGH | Amarillo |
| MEDIUM | Azul |
| LOW | Verde |

## Aviso

El análisis lo genera un modelo de IA y puede tener falsos positivos o pasar por alto problemas. Úsalo como apoyo, no como sustituto de una revisión de seguridad.
