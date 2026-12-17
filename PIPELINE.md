# Pipeline CI/CD básico

Pipeline de **4 etapas** construido con **GitHub Actions** para una calculadora en Python.
Configuración: [`.github/workflows/pipeline.yml`](.github/workflows/pipeline.yml)

```
 git push / Pull Request
          │
          ▼
┌──────────┐   ┌──────────┐   ┌───────────┐   ┌───────────┐
│ 1. BUILD │──▶│ 2. TEST  │──▶│ 3. QUALITY│──▶│ 4. DEPLOY │
└──────────┘   └──────────┘   └───────────┘   └───────────┘
 ◀────────────── CI ──────────────────────▶◀──── CD ─────▶
```

## ¿Cuándo se activa?

Automáticamente cada vez que alguien hace **push** o abre un **Pull Request** hacia la rama `main`.
Nadie tiene que ejecutarlo a mano.

## Etapas

### 1. Build (Construcción)
- Descarga el código del repositorio.
- Prepara el entorno (Python 3.12) e **instala las dependencias** de `requirements.txt`.
- **Compila** el código para comprobar que no tenga errores de sintaxis.
- Genera un **artefacto** (`app-build.tar.gz`): el paquete que después se despliega.

**Si falla:** el código ni siquiera arranca y el pipeline se detiene.

### 2. Test (Pruebas)
- Ejecuta las **pruebas automáticas** con `pytest`.
- Mide la **cobertura de código**: exige que al menos el 80 % del código esté probado.

**Si falla:** hay un bug o falta probar código. El equipo recibe una alerta y nada avanza.

### 3. Quality (Calidad)
- `ruff check` analiza el **estilo** y las **buenas prácticas** (imports sin usar, errores comunes, PEP 8).
- `ruff format --check` verifica que el código tenga un formato uniforme.
- `bandit` busca **vulnerabilidades de seguridad** (contraseñas en el código, funciones peligrosas, etc.).

**Si falla:** el código funciona, pero es inseguro o de baja calidad, así que no se publica.

### 4. Deploy (Despliegue, simulado)
- Solo se ejecuta con un **push a `main`**. En un Pull Request se valida el código, pero no se despliega.
- Descarga el artefacto creado en el Build y simula su publicación en el servidor de producción.

**Si falla:** la versión anterior sigue funcionando en producción.

## Reglas clave

| Concepto | Cómo se aplica |
|---|---|
| **Etapas en cadena** | `needs:` hace que cada etapa espere a que la anterior pase |
| **CI** (Integración Continua) | Etapas 1-3: integrar y verificar cada cambio |
| **CD** (Entrega Continua) | Etapa 4: entregar a producción solo lo que pasó todas las verificaciones |
| **Mismo artefacto** | Se despliega exactamente lo que se construyó y se probó |

## Ejecutar las verificaciones en local

```bash
pip install -r requirements.txt
pytest --cov=app --cov-fail-under=80   # Test
ruff check app tests                   # Quality: estilo
ruff format --check app tests          # Quality: formato
bandit -r app                          # Quality: seguridad
```
