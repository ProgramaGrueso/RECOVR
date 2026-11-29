# 5. GitHub Actions: integración y despliegue

| Workflow | Archivo | Cuándo corre |
|---|---|---|
| RECOVR CI Pipeline | `.github/workflows/ci.yml` | Push a `main` o `feature/*` y Pull Requests hacia `main` |
| RECOVR CD Pipeline | `.github/workflows/cd.yml` | Cuando el CI de `main` termina en verde, o a mano |

**Ver una ejecución:** pestaña *Actions* → elige el workflow → abre la ejecución → entra a cada job para leer sus pasos.

**Lanzar el despliegue a mano:** *Actions → RECOVR CD Pipeline → Run workflow* sobre `main`, o `gh workflow run cd.yml`.

**Secretos y variables** (*Settings → Secrets and variables → Actions*):

| Nombre | Tipo | Uso |
|---|---|---|
| `VERCEL_TOKEN` | Secreto | Autoriza el despliegue en Vercel |
| `VERCEL_ORG_ID` | Variable | Equipo de Vercel |
| `VERCEL_PROJECT_ID` | Variable | Proyecto de Vercel |

`GITHUB_TOKEN` lo genera GitHub en cada ejecución y permite publicar las imágenes en GitHub Container Registry. El token de Vercel nunca se escribe en el código; si se filtra, se revoca en Vercel y se crea otro.

**Si falla:** abre el job en rojo, lee el último paso, corrige en una rama y vuelve a abrir un Pull Request.
