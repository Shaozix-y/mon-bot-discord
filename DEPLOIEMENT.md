# Guide de déploiement du bot Discord

Votre bot est maintenant prêt à être déployé ! Voici 3 options gratuites populaires :

## Option 1 : Railway (Recommandé - Simple et gratuit)

1. **Créer un compte sur Railway** : https://railway.app/
2. **Connecter votre projet** :
   - Cliquez sur "New Project"
   - Sélectionnez "Deploy from GitHub repo"
   - Autorisez Railway à accéder à votre GitHub
   - Sélectionnez votre repository

3. **Configurer les variables d'environnement** :
   - Dans Railway, allez dans l'onglet "Variables"
   - Ajoutez `BOT_TOKEN` avec la valeur de votre token Discord

4. **Déployer** :
   - Railway détectera automatiquement le Procfile
   - Le bot se déploiera automatiquement

## Option 2 : Render

1. **Créer un compte sur Render** : https://render.com/
2. **Créer un nouveau Web Service** :
   - Cliquez sur "New +"
   - Sélectionnez "Background Worker"
   - Connectez votre repository GitHub

3. **Configuration** :
   - Build Command : `pip install -r requirements.txt`
   - Start Command : `python diagnose_bot.py`
   - Dans "Environment", ajoutez `BOT_TOKEN`

4. **Déployer** - Render déploiera automatiquement

## Option 3 : Heroku

1. **Créer un compte Heroku** : https://heroku.com/
2. **Installer Heroku CLI** (dans PowerShell) :
   ```powershell
   # Télécharger depuis : https://devcenter.heroku.com/articles/heroku-cli
   ```

3. **Déployer** :
   ```powershell
   cd c:\Users\USUARIO\devbot
   heroku login
   heroku create nom-de-votre-bot
   heroku config:set BOT_TOKEN=votre_token_discord
   git init
   git add .
   git commit -m "Initial commit"
   git push heroku main
   ```

## Avant de déployer (Important !)

1. **Créer un repository Git** (si pas déjà fait) :
   ```powershell
   cd c:\Users\USUARIO\devbot
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. **Pousser sur GitHub** :
   - Créez un nouveau repository sur https://github.com/
   - Suivez les instructions pour pousser votre code

3. **Vérifiez que .env n'est PAS poussé sur GitHub** (il est dans .gitignore)

## Notes importantes

- Le fichier `.env` ne sera PAS poussé sur GitHub (c'est voulu pour la sécurité)
- Vous devrez configurer `BOT_TOKEN` comme variable d'environnement sur la plateforme de déploiement
- Le bot tournera 24/7 une fois déployé
- Railway et Render offrent des plans gratuits suffisants pour un bot Discord simple

## Récupérer votre token Discord

Si vous n'avez pas encore de token :
1. Allez sur https://discord.com/developers/applications
2. Sélectionnez votre application
3. Allez dans "Bot"
4. Cliquez sur "Reset Token" pour voir/copier le token
5. Activez les "Privileged Gateway Intents" nécessaires (Message Content Intent)
