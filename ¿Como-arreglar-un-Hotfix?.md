Si necesitas aplicar un hotfix (corrección urgente en producción), sigue estos pasos para garantizar un historial limpio usando squash merge:

1. Crea una rama para el hotfix
Desde la rama principal:

bash
git checkout main
git pull
git checkout -b hotfix/nombre-del-hotfix


2. Realiza los cambios necesarios
Haz las modificaciones para solucionar el problema, luego realiza uno o más commits:
https://github.com/MoonWolfMW/MoonWolf-Game/wiki/_new

bash
git add .
git commit -m "Describe el hotfix"

3. Sube la rama al repositorio remoto
bash
git push origin hotfix/nombre-del-hotfix

4. Abre un Pull Request (PR) en GitHub
Selecciona la rama base (main o master).
Explica claramente el motivo del hotfix.

5. Fusiona usando “Squash and merge”
Al aprobar el PR, elige la opción “Squash and merge”.
Esto combinará todos tus commits del hotfix en un solo commit en la rama principal.