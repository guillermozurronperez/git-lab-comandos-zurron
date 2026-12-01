# Git Lab: Comandos Esenciales (`git-lab-comandos-zurron`)

**Autor:** Guillermo Zurrón  
**Correo:** guillermozurronperez@gmail.com  

Repositorio práctico con los 12 ejercicios del mini-lab de Git documentados paso a paso para que cualquier persona pueda reproducirlos.

## 1. Inicializar repositorio, configurar usuario y primer commit
```bash
mkdir git-lab-comandos-zurron
cd git-lab-comandos-zurron
git init -b main
git config user.name "Guillermo Zurrón"
git config user.email "guillermozurronperez@gmail.com"
echo "# Git Lab Comandos - Guillermo Zurrón" > README.md
git add README.md
git commit -m "chore: commit inicial con README"
```

## 2. Ciclo básico (`add`, `commit`, `diff`, `log`)
```bash
echo "console.log('Hola Git');" > app.js
git status
git add app.js
git commit -m "feat: añade app.js inicial"
echo "console.log('Version 2');" >> app.js
git diff
git add app.js
git commit -m "feat: actualiza mensaje en app.js"
git log --oneline
```

## 3. Ramas: crear rama de feature y volver a `main` con `switch`
```bash
git switch -c feature/saludo
echo "function saludar() { return 'Hola'; }" >> app.js
git commit -am "feat: añade función saludar"
git switch main
```

## 4. Merge con conflicto y resolución
Se modifica `app.js` tanto en `main` como en `feature/saludo` para provocar un conflicto al fusionar, se resuelve dejando ambas líneas limpias y se confirma:
```bash
echo "console.log('Cambio en main');" > app.js
git commit -am "fix: modifica app.js en main"
git merge feature/saludo
printf "console.log('Cambio en main');\nfunction saludar() { return 'Hola'; }\n" > app.js
git add app.js
git commit -m "merge: resuelve conflicto entre main y feature/saludo"
```

## 5. Rebase interactivo para ordenar y combinar commits
En la rama `feature/rebase-demo` se agrupan commits consecutivos mediante `squash` para dejar un historial limpio antes de integrarlo en `main`:
```bash
git switch -c feature/rebase-demo
echo "1" > notas.txt && git add notas.txt && git commit -m "feat: paso 1"
echo "2" >> notas.txt && git add notas.txt && git commit -m "fix: typo paso 1"
echo "3" >> notas.txt && git add notas.txt && git commit -m "feat: paso 2"
git rebase -i HEAD~3
git switch main
git merge feature/rebase-demo
```

## 6. Stash: guardar cambios, cambiar de rama y restaurar
```bash
echo "// trabajo sin terminar" >> app.js
git stash push -m "WIP: ajuste en app.js"
git switch -c feature/urgente
echo "hotfix" > hotfix.txt && git add hotfix.txt && git commit -m "fix: parche urgente"
git switch main
git stash pop
git commit -am "feat: completa ajuste tras stash"
```

## 7. Deshacer: comparación `revert` vs `reset --hard` (en rama desechable)
```bash
git switch -c test/deshacer
echo "linea A" > test.txt && git add test.txt && git commit -m "commit A"
echo "linea B" >> test.txt && git add test.txt && git commit -m "commit B"
git revert HEAD --no-edit
git reset --hard HEAD~2
git switch main
git branch -D test/deshacer
```
* **`git revert`:** crea un nuevo commit con los cambios inversos sin borrar el historial anterior (seguro en ramas compartidas).
* **`git reset --hard`:** retrocede el puntero de la rama eliminando commits y cambios locales en disco (solo para ramas desechables).

## 8. Recuperación de un commit con `reflog`
```bash
echo "dato importante" > secreto.txt
git add secreto.txt
git commit -m "feat: archivo importante"
git reset --hard HEAD~1
git reflog
git reset --hard HEAD@{1}
```

## 9. Remotos: añadir `origin`, `push -u` y `pull --rebase`
```bash
git remote add origin [https://github.com/guillermozurronperez/git-lab-comandos-zurron.git](https://github.com/guillermozurronperez/git-lab-comandos-zurron.git)
git push -u origin main
git pull --rebase origin main
```

## 10. `cherry-pick` y `bisect`
```bash
git switch -c feature/experimento
echo "bug" > fallo.txt && git add fallo.txt && git commit -m "feat: introduce bug"
echo "utilidad" > util.txt && git add util.txt && git commit -m "feat: utilidad aislada"
git switch main
git cherry-pick feature/experimento

git switch feature/experimento
git bisect start
git bisect bad
git bisect good main
git bisect reset
git switch main
```

## 11. Limpieza con `clean -n` y `clean -fd`
```bash
touch temporal1.tmp temporal2.log
mkdir carpeta_basura
git clean -n
git clean -fd
```
> **Riesgo de `git clean -fd`:** Elimina de forma **permanente e irreversible** todos los archivos (`-f`) y carpetas (`-d`) sin seguimiento (*untracked*). Como nunca se guardaron en el índice ni en un commit, **no se pueden recuperar con `git reflog`**. Por eso debe ejecutarse siempre antes `git clean -n` (modo simulación) para comprobar qué se va a borrar.

## 12. Etiquetas: crear `v1.0.0` y mostrarla
```bash
git tag -a v1.0.0 -m "Release v1.0.0 del mini-lab"
git show v1.0.0
git push origin v1.0.0
```
