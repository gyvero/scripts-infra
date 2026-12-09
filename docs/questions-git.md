1. **Git** suit les versions du code. **GitHub** et **GitLab** hébergent les dépôts pour partager le code, relire les changements et lancer des tests.

2. **Contribution**. Modifiez le fichier, vérifiez avec `git status`, préparez-le avec `git add fichier`, enregistrez avec `git commit -m "Message"`, puis synchronisez avec `git pull` et envoyez avec `git push`.

3. **Pull avant push**. `git pull` intègre les commits des collègues. Si vous l’oubliez et que la branche distante a avancé, Git peut refuser le `push`.

4. **Messages de commit**
   - Bons : `Corrige le calcul de la TVA`, `Ajoute un test de connexion`, `Supprime un lien cassé`.
   - Mauvais : `fix`, `modifs`, `ça marche`.
   
   Un bon message dit précisément ce qui a changé.
