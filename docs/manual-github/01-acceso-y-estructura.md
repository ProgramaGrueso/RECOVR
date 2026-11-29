# 1. Acceso y estructura del repositorio

1. Pide al líder técnico que agregue tu usuario como colaborador (*Settings → Collaborators*).
2. Configura una clave SSH en tu cuenta (*Settings → SSH and GPG keys*).
3. Clona el repositorio e identifícate:

```bash
git clone git@github.com:ProgramaGrueso/RECOVR.git
cd RECOVR
git config user.name "Tu nombre"
git config user.email "tu-correo@ejemplo.com"
```

| Carpeta o archivo | Contenido |
|---|---|
| `backend/` | API REST con Spring Boot y scripts SQL |
| `frontend/` | Aplicación web Angular |
| `.github/workflows/` | Pipelines `ci.yml` y `cd.yml` |
| `docs/manual-github/` | Esta guía |
| `docker-compose.yml` | Sistema completo en contenedores |
| `vercel.json` | Configuración del despliegue web |
