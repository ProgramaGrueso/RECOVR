# 3. Pull Requests

1. En GitHub abre *Pull requests → New pull request*, con base `main` y tu rama como comparación.
2. Describe qué cambia y cómo probarlo; enlaza el issue escribiendo `Closes #número`.
3. Espera a que los checks de **RECOVR CI Pipeline** terminen en verde.
4. Solicita la revisión de un integrante. La protección de `main` pide una aprobación (el administrador puede omitirla).
5. Fusiona con *Merge pull request* y borra la rama si ya no se usa.

Con la terminal:

```bash
gh pr create --base main --fill
gh pr checks --watch
gh pr merge --merge
```
