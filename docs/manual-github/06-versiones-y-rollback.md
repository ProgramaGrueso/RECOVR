# 6. Versiones y rollback

**Etiquetar una versión** (versionado semántico MAYOR.MENOR.PARCHE):

```bash
git switch main
git pull
gh release create v1.0.0 --target main --title "RECOVR v1.0.0" --generate-notes
```

**Volver atrás sin borrar historial:**

```bash
git switch -c fix/revertir-cambio origin/main
git revert -m 1 <commit de fusión>
git push -u origin fix/revertir-cambio
gh pr create --base main --fill
```

Al fusionar ese Pull Request, el CI valida la reversión y el CD publica de nuevo.

**Rollback inmediato de la web:** en Vercel abre el proyecto, elige un despliegue anterior y usa *Instant Rollback*.

**Rollback con contenedores:** cada imagen queda etiquetada con el commit que la generó:

```bash
docker pull ghcr.io/programagrueso/recovr-web:<commit>
docker pull ghcr.io/programagrueso/recovr-backend:<commit>
```
