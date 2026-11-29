# 2. Ramas y commits

| Rama | Uso |
|---|---|
| `main` | Producción. Protegida: los cambios entran por Pull Request |
| `feature/*`, `fase/*` | Desarrollo de un módulo o fase |
| `fix/*` | Corrección de un error |
| `ci/*`, `docs/*`, `chore/*` | Pipelines, documentación y mantenimiento |

El flujo GitFlow planteado incluye también `develop`, `release/*` y `hotfix/*`; hoy el equipo integra directamente en `main`.

1. Parte siempre de `main` actualizado y crea tu rama:

```bash
git switch main
git pull
git switch -c feature/07-mi-modulo
```

2. Guarda cambios pequeños con un mensaje que diga el tipo de cambio (`feat`, `fix`, `docs`, `ci`, `chore`):

```bash
git add frontend/src/app/pages/catalog
git commit -m "feat(catalogo): mostrar duración de cada servicio"
git push -u origin feature/07-mi-modulo
```

3. Si `main` avanzó y hay conflicto, intégralo en tu rama y resuélvelo en tu equipo:

```bash
git fetch origin
git merge origin/main
# edita los archivos marcados con <<<<<<< ======= >>>>>>>
git add <archivos resueltos>
git commit
git push
```

No subas contraseñas, tokens ni archivos `.env`: `.gitignore` ya los excluye.
