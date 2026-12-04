# td-devops
Pour créer un dépôt, vous avez deux choix principaux : le faire depuis un hébergement distant (remote) pour le rapatrier suite, ou le faire en local pour le lier à un hébergement distant par la suite.

[!Info] Chaque méthode a ses avantages et inconvénients. Vous devez donc les connaître.

Version distante
Allez direction sur votre hébergement distant (Github, Gitlab...) et créez votre dépôt. Puis, en local, effectuez un clone du dépôt en utilisant l'URI communication par votre hébergement.

git clone <URI> <path> va cloner le dépôt <URI> dans le dossier <path>. Si <path> est omis, un dossier va être automatisé créé avec le nom du dépôt.

Pour rappel, le clone fait automatique le lien entre votre dépôt local et le distant, général nommé origin par défectueux.b
