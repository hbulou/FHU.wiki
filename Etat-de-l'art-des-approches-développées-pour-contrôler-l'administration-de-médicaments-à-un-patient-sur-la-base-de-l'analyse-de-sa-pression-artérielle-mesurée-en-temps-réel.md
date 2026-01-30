# Table des matières

[source](https://gemini.google.com/app/98fd6d8bb02911b3)

[Créer un dépôt GitHub à partir d'un fichier local](#creer-un-depot-github-a-partir-d-un-fichier-local)

[Ajouter un fichier à un dépôt](#ajouter-un-fichier-a-un-depot)

[Connection par clef ssh](#Connection-par-clef-ssh)

[Guide](#guide)

[Les erreurs à éviter](#les-erreurs-a-eviter)

[Conclusion](#conclusion)

# Créer un dépôt GitHub à partir d'un fichier local

[cf](https://gemini.google.com/app/98fd6d8bb02911b3)


## Étape 1 : Créer le dépôt sur GitHub
* Connectez-vous à votre compte sur [github.com](https://github.com/).
* Cliquez sur le bouton "+" en haut à droite, puis sur "New repository".
* Donnez un nom à votre dépôt (ex: ATOMOD).
* Important : Ne cochez pas "Initialize this repository with a README" (nous allons le faire depuis votre ordinateur).
* Cliquez sur Create repository.
* Copiez l'URL qui s'affiche (elle ressemble à https://github.com/votre-pseudo/ATOMOD.git).

## Étape 2 : Initialiser Git sur votre ordinateur
* Ouvrez votre terminal et déplacez-vous dans votre dossier de travail (cd /home/bulou/ownCloud/zim/Projets/PEPR_DIADEM/Modelisation/ATOMOD)
* Ensuite, exécutez les commandes suivantes pour transformer ce dossier en dépôt Git local et y ajouter votre fichier :
<pre>
1. Initialiser le dépôt local
    git init
</pre>
<pre>
2. Ajouter votre script à la liste des fichiers à envoyer
    git add Stand_Alone_ATOMOD.py
</pre>
<pre>
3. (Optionnel mais recommandé) Ajouter un fichier d'introduction
   echo "# Projet ATOMOD" > README.md
   git add README.md
</pre>
<pre>
4. Créer votre premier point de sauvegarde (commit)
   git commit -m "Premier commit : Ajout du script Stand_Alone_ATOMOD.py"
</pre>
<pre>
5. Renommer la branche principale en 'main'
   git branch -M main
</pre>

## Étape 3 : Relier et envoyer vers GitHub
  Maintenant, vous devez connecter votre dossier local au dépôt vide que vous avez créé sur GitHub (utilisez l'URL copiée à l'étape 1) :
<pre>
1. Lier le dépôt local au dépôt distant (GitHub)
   git remote add origin https://github.com/votre-pseudo/ATOMOD.git
ou
   git remote set-url origin git@github.com:hbulou/ATOMOD.git         # pour utliser ssh avec une clefs publique
</pre>
<pre>
2. Envoyer vos fichiers vers GitHub
   git push -u origin main
</pre>

# Ajouter un fichier à un dépôt

Si vous avez un fichier script.py dans un dossier nommé src, utilisez son chemin relatif :
<pre>
1. Ajouter un fichier spécifique situé dans un sous-dossier
   git add src/script.py
</pre>
<pre>
2. Ajouter tout le contenu d'un répertoire
  Pour ajouter tous les fichiers d'un dossier d'un seul coup :
  git add nom_du_repertoire/
</pre>
<pre>
3. Ajouter tous les fichiers modifiés (la méthode "globale")
Si vous avez ajouté ou modifié plusieurs fichiers un peu partout, vous pouvez tout ajouter d'un coup avec :
  git add .
(Le point . signifie "ici et tous les sous-répertoires")
</pre>

Il ne suffit pas de faire git add pour que le fichier soit sur GitHub. Il faut suivre ces trois étapes :
<pre>
git add : Vous placez le fichier dans la "zone de transit" (Staging Area). C'est comme préparer un carton avant un déménagement.

git commit -m "votre message" : Vous validez les changements. C'est comme fermer le carton et y coller une étiquette.

git push : Vous envoyez le tout sur les serveurs de GitHub.
</pre>

<pre>
 Vérifier ce qui est prêt à être envoyé
À tout moment, vous pouvez taper cette commande pour voir quels fichiers sont suivis (en vert) ou non suivis (en rouge) : 
   git status
</PRE>

----------------------------------------------------------------------------------
# Connection par clef ssh

C'est un excellent choix. La clé SSH est la méthode la plus fiable : une fois configurée, vous n'aurez plus jamais de mot de passe ou de token à saisir pour ce PC.

Voici les 3 étapes pour configurer cela sur votre machine Linux :

### 1. Générer la paire de clés SSH

Ouvrez votre terminal et tapez la commande suivante (en remplaçant par votre email GitHub) :

```bash
ssh-keygen -t ed25519 -C "votre-email@exemple.com"

```

* Appuyez sur **Entrée** pour tout laisser par défaut (ne mettez pas de "passphrase" si vous voulez une connexion automatique sans rien taper).

### 2. Ajouter la clé à votre compte GitHub

Il faut maintenant donner la "clé publique" à GitHub pour qu'il reconnaisse votre ordinateur.

1. Affichez le contenu de votre clé publique :
```bash
cat ~/.ssh/id_ed25519.pub

```


2. **Copiez tout le texte** qui s'affiche (il commence par `ssh-ed25519...`).
3. Allez sur GitHub.com -> **Settings** -> **SSH and GPG keys**.
4. Cliquez sur **New SSH key**, donnez-lui un nom (ex: "PC-Herve-Cal") et collez votre texte dans la case **Key**.

### 3. Modifier votre dépôt pour utiliser le SSH

Actuellement, votre dépôt local essaie de se connecter via `HTTPS` (d'où la demande de mot de passe). Il faut lui dire de passer par `SSH`.

Dans votre dossier `/home/bulou/.../ATOMOD`, tapez :

```bash
# On change l'URL de HTTPS vers SSH
git remote set-url origin git@github.com:hbulou/ATOMOD.git

# On tente l'envoi
git push -u origin main

```

---

### Pourquoi c'est mieux ?

Désormais, la communication entre votre PC et GitHub se fait par un échange de clés chiffrées. C'est transparent et plus sécurisé que de manipuler des tokens.

**Une dernière chose importante :**
Puisque vous travaillez dans un dossier synchronisé avec **ownCloud**, attention à ne pas copier votre dossier `.ssh` (caché dans votre home) sur le cloud, car il contient votre clé *privée*. Gardez toujours vos clés SSH uniquement sur la machine physique.

----------------------------------------------------------------------------------
# Guide
[référence](#2)

## Commandes à utiliser tous les jours

<pre>
git status            # Où en suis-je ? Qu'est-ce qui a changé ?
git add .             # Ajouter toutes les modifications à l'index 
git commit -m "msg"   # Enregistrer cet instantané
git push              # L'envoyer sur le cloud
git pull              # Récupérer les modifications des autres
</pre>

## Les commandes « Oh mince » (quand on fait une bêtise)

<pre>
git reset --hard     # Solution radicale : tout annuler
git revert <commit>  # Annuler poliment (conserve l'historique)
git stash            # Masquer temporairement les modifications
git stash pop        # Restaurer les modifications
</pre>

## Maîtrise des branches (Utilisation des fonctionnalités) :

<pre>
git branch       # Lister les branches 
git checkout -b  # Créer une nouvelle branche 
git merge        # Fusionner les branches 
git rebase       # Rendre l'historique plus clair (dangereux, mais amusant )
</pre>

## Les fonctionnalités avancées

<pre>
git log --oneline    # Nettoyer l'historique des commits
git diff             # Qu'est-ce qui a changé ?
git blame            # Qui a cassé ça ? (généralement moi)
git cherry-pick      # Voler des commits spécifiques
</pre>

## « Je me suis engagé dans la mauvaise branche »

<pre>
# Pas de souci, déplacez simplement le commit :
 git reset HEAD~ 1              # Annuler le dernier commit (conserver les modifications)
 git checkout branche-correcte  # Changer de branche 
 git add .                      # Ajouter à nouveau les paramètres 
 git commit -m "message"        # Commit sur la bonne branche
 </pre>
 
## « Je dois annuler ma dernière validation »

<pre>
# Réinitialisation logicielle (conserver les modifications)
 git reset --soft HEAD~ 1
</pre>
<pre>
# Réinitialisation forcée (supprimez tout, attention) 
git reset --hard HEAD~1
</pre>

## « J’ai poussé quelque chose que je n’aurais pas dû »
<pre>
# Si personne n'a encore effectué de pull request,
 git reset --hard HEAD~ 1
 git push --force   # À utiliser avec une extrême prudence
</pre>
<pre
># Si d'autres ont déjà effectué une extraction (meilleure option) 
git revert HEAD 
git push # Ceci crée un nouveau commit qui annule les modifications
</pre>
## « Tout est cassé, je veux juste recommencer à zéro. »
<pre>
# Solution radicale :
 git fetch origin 
git reset --hard origin/main 
# Vos modifications locales sont perdues, vous revenez à l'état distant
</pre>
----------------------------------------------------------------------------------
# Les erreurs à éviter
## Erreur n° 1 : Ne pas s’engager suffisamment
Avant, je travaillais pendant des heures, j'apportais 50 modifications, puis je validais tout d'un coup avec un message du genre « problème résolu ».

C'est absurde. Il faut faire des petits changements, mais souvent. Si quelque chose ne fonctionne pas, il faut savoir exactement quel changement en est la cause.

Bons commits :
* « Ajouter l’authentification utilisateur »
* « Correction d’un pointeur nul dans le gestionnaire de connexion »
* « Mise à jour de la validation du point de terminaison de l'API »

Mauvais commits :
* « mises à jour »
* « Correction de quelques bugs »
* « asdfasdf » (on est tous passés par là)

## Erreur n° 2 : Avoir peur des branches
Les brnaches sont gratuites. Elles sont légères. Elles sont là pour vous aider.

* Branche principale = code de production (ne pas modifier) 
* ​​Branche de fonctionnalités = votre terrain de jeu (modifiez ce que vous voulez)

Arrêtez de travailler directement sur la branche principale. Arrêtez tout simplement. Créez une branche, effectuez vos modifications, puis fusionnez-la une fois qu'elle est prête.

## Erreur n° 3 : Ne pas utiliser .gitignore
Si j'avais un euro à chaque fois que quelqu'un a partagé son dossier `__py_cache__`, ses clés API ou ses fichiers `*~`, j'écrirais ceci depuis une plage de Bali.

Créez un fichier `.gitignore`. Ajoutez-y les éléments qui ne devraient pas être versionnés. Vous vous épargnerez ainsi bien des ennuis.

## Erreur n° 4 : Conflits de fusion = Mode panique
Les conflits de fusion ne sont pas des urgences. Git vous dit simplement : « Vous et votre coéquipier avez modifié la même ligne. Quelle version souhaitez-vous ? »

Ouvrez le fichier, examinez les marqueurs, sélectionnez le code souhaité, supprimez les marqueurs, validez. Terminé.


----------------------------------------------------------------------------------
# Exemples de flux GitHub

## Projet solo
<pre>
git add .
git commit -m "what I did"
git push
</pre>

## Le flux simple pour plusieurs développeurs

1. Récupérer les dernières modifications : `git pull origin main`
2. Créer une branche de fonctionnalité : `git checkout -b feature/awesome-thing`
3. Apportez vos modifications
4. Engagez-vous fréquemment : `git commit -m "clear message"`
5. Poussez votre branche : `git push origin feature/awesome-thing`
6. Demande de fusion ouverte
7. Faire examiner, fusionner, supprimer la branche

Voilà. Pas de stratégies de branchement complexes. Pas de processus de publication en 15 étapes. Juste : branche, code, commit, merge, et on recommence.

----------------------------------------------------------------------------------
# Conclusion

* Répertoire de travail = Votre niveau de jeu actuel
* Zone de préparation = Articles de votre panier
* Répertoire = Vos jeux sauvegardés
* À distance = Sauvegarde dans le cloud

Lorsque vous utilisez `git add`  &rArr; vous ajoutez des articles à votre panier. 

Lorsque vous utilisez ` git commit` &rArr; vous sauvegardez la partie. 

Lorsque vous utilisez `git push` &rArr; vous effectuez une sauvegarde sur le cloud. 

Lorsque vous utilisez `git git pull` &rArr; vous téléchargez la sauvegarde d'un autre joueur.

----------------------------------------------------------------------------------
# Bibliographie
[1] [Gemini](https://gemini.google.com/app/98fd6d8bb02911b3)

<a id="2"></a>[2] [Git Confused Me for Years Until I Found This Simple Guide, The Unwritten Algorithm, 2025](https://medium.com/lets-code-future/git-confused-me-for-years-until-i-found-this-simple-guide-a45223bebb40)

