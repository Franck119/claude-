# Guide de Configuration Détaillé

## 🎯 Vue d'ensemble

Ce guide vous accompagne pas à pas pour déployer votre site de réservation.

## 📋 Prérequis

- Compte GitHub (gratuit)
- Compte Vercel (gratuit)
- Compte Telegram

---

## 🤖 ÉTAPE 1: Créer le Bot Telegram

### 1.1 Créer le bot

1. Ouvrir l'application **Telegram**
2. Chercher **@BotFather** dans la barre de recherche
3. Démarrer une conversation avec BotFather
4. Envoyer la commande: `/newbot`
5. BotFather demande un nom: `Nuit de la Traversée Bot`
6. BotFather demande un username: `nuit_traversee_2026_bot`
7. **IMPORTANT**: Copier le TOKEN fourni (format: `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`)

### 1.2 Obtenir le Chat ID

**Option A: Groupe Telegram**
1. Créer un nouveau groupe Telegram
2. Ajouter votre bot au groupe (chercher son username)
3. Envoyer un message test dans le groupe
4. Ouvrir dans un navigateur:
   ```
   https://api.telegram.org/bot<VOTRE_TOKEN>/getUpdates
   ```
   (Remplacer `<VOTRE_TOKEN>` par votre token)
5. Chercher `"chat":{"id":-1001234567890}`
6. **Copier le CHAT_ID** (le nombre négatif, avec le signe -)

**Option B: Chat privé**
1. Chercher **@userinfobot** sur Telegram
2. Démarrer une conversation
3. Le bot vous donne votre Chat ID
4. **Copier le CHAT_ID** (nombre positif)

---

## 📦 ÉTAPE 2: Préparer le Code sur GitHub

### 2.1 Créer un repository

1. Aller sur [github.com](https://github.com)
2. Se connecter (ou créer un compte)
3. Cliquer sur le bouton **"New"** (ou "New repository")
4. Nom du repository: `nuit-traversee-2026`
5. Description: `Site de réservation pour la Nuit de la Traversée 2026`
6. Visibilité: **Public** (ou Private si vous préférez)
7. Cliquer **"Create repository"**

### 2.2 Uploader les fichiers

1. Extraire le fichier ZIP téléchargé
2. Dans votre repository GitHub, cliquer **"uploading an existing file"**
3. Glisser-déposer TOUS les fichiers du dossier extrait
4. Ajouter un message de commit: `Initial commit - Site complet`
5. Cliquer **"Commit changes"**

---

## 🚀 ÉTAPE 3: Déployer sur Vercel

### 3.1 Créer un compte Vercel

1. Aller sur [vercel.com](https://vercel.com)
2. Cliquer **"Sign Up"**
3. Choisir **"Continue with GitHub"**
4. Autoriser Vercel à accéder à vos repositories

### 3.2 Importer le projet

1. Sur le dashboard Vercel, cliquer **"Add New..."**
2. Sélectionner **"Project"**
3. Chercher votre repository `nuit-traversee-2026`
4. Cliquer **"Import"**

### 3.3 Configurer les variables d'environnement

**⚠️ IMPORTANT: À faire AVANT de déployer!**

1. Sur la page d'import, chercher la section **"Environment Variables"**
2. Ajouter la première variable:
   - **Key**: `TELEGRAM_BOT_TOKEN`
   - **Value**: Coller votre token (de l'étape 1.1)
   - Cliquer **"Add"**

3. Ajouter la deuxième variable:
   - **Key**: `TELEGRAM_CHAT_ID`
   - **Value**: Coller votre chat ID (de l'étape 1.2)
   - Cliquer **"Add"**

### 3.4 Déployer

1. Vérifier que les 2 variables sont bien ajoutées
2. Cliquer **"Deploy"**
3. Attendre 1-2 minutes (Vercel build le site)
4. ✅ **Votre site est en ligne!**

### 3.5 Obtenir l'URL

1. Une fois le déploiement terminé, Vercel affiche l'URL
2. Format: `https://nuit-traversee-2026.vercel.app`
3. Cliquer sur l'URL pour ouvrir votre site

---

## 🧪 ÉTAPE 4: Tester

### 4.1 Test du site

1. Ouvrir l'URL de votre site
2. Vérifier que:
   - Le compte à rebours fonctionne
   - Le design s'affiche correctement
   - Le formulaire est visible

### 4.2 Test du formulaire

1. Remplir tous les champs:
   - Nom & Prénom
   - Email
   - Téléphone
   - Nombre d'invités
   - Code vestimentaire
2. Cliquer **"CONFIRMER MA RÉSERVATION DIVINE"**
3. Vérifier le message de succès
4. **Vérifier Telegram**: Vous devez recevoir une notification!

---

## ❌ Résolution de Problèmes

### Problème: Le formulaire ne s'envoie pas

**Solution 1**: Vérifier les variables d'environnement
1. Aller dans Vercel → Votre projet
2. Cliquer **Settings** → **Environment Variables**
3. Vérifier que `TELEGRAM_BOT_TOKEN` et `TELEGRAM_CHAT_ID` sont présents
4. Vérifier qu'il n'y a pas d'espaces avant/après les valeurs
5. Si besoin, supprimer et recréer les variables
6. Redéployer: **Deployments** → **...** → **Redeploy**

**Solution 2**: Vérifier les logs
1. Aller dans **Deployments**
2. Cliquer sur le dernier déploiement
3. Cliquer **"View Function Logs"**
4. Chercher les erreurs

### Problème: Pas de notification Telegram

**Solution 1**: Vérifier le bot
1. Ouvrir Telegram
2. Chercher votre bot
3. Vérifier qu'il est bien dans le groupe
4. Envoyer un message test dans le groupe

**Solution 2**: Vérifier le Chat ID
1. Le Chat ID d'un groupe est **négatif** (ex: `-1001234567890`)
2. Le Chat ID d'un chat privé est **positif** (ex: `123456789`)
3. Vérifier que vous avez copié le bon ID

**Solution 3**: Tester manuellement
1. Ouvrir dans un navigateur:
   ```
   https://api.telegram.org/bot<TOKEN>/sendMessage?chat_id=<CHAT_ID>&text=Test
   ```
2. Remplacer `<TOKEN>` et `<CHAT_ID>` par vos valeurs
3. Si ça fonctionne, le problème vient du code
4. Si ça ne fonctionne pas, le problème vient de Telegram

### Problème: Le compte à rebours ne fonctionne pas

**Solution**: Vérifier la date
1. Ouvrir `js/script.js`
2. Ligne 2: `const eventDate = new Date('2025-12-31T20:00:00').getTime();`
3. Vérifier que la date est dans le futur
4. Format: `YYYY-MM-DDTHH:MM:SS`

### Problème: Le design ne s'affiche pas correctement

**Solution 1**: Vider le cache
1. Appuyer sur `Ctrl + Shift + R` (Windows) ou `Cmd + Shift + R` (Mac)
2. Cela force le rechargement complet de la page

**Solution 2**: Vérifier les fichiers
1. Aller dans votre repository GitHub
2. Vérifier que tous les fichiers sont présents:
   - `index.html`
   - `css/styles.css`
   - `js/script.js`
   - `api/register.js`
   - `vercel.json`
   - `package.json`

---

## 🔄 Mettre à Jour le Site

### Méthode simple (via GitHub)

1. Aller dans votre repository GitHub
2. Cliquer sur le fichier à modifier
3. Cliquer sur l'icône crayon (Edit)
4. Faire vos modifications
5. Cliquer **"Commit changes"**
6. Vercel redéploie automatiquement! (1-2 minutes)

### Méthode avancée (via Git)

```bash
git clone https://github.com/VOTRE_USERNAME/nuit-traversee-2026.git
cd nuit-traversee-2026
# Faire vos modifications
git add .
git commit -m "Description des modifications"
git push
```

---

## 📞 Support

Si vous rencontrez toujours des problèmes:

1. **Vérifier les logs Vercel**:
   - Deployments → [votre déploiement] → Function Logs

2. **Vérifier la console du navigateur**:
   - Appuyer sur F12
   - Onglet "Console"
   - Chercher les erreurs en rouge

3. **Contacter le support**:
   - Préparer: URL du site, captures d'écran, messages d'erreur
   - Contacter Impact Centre Chrétien

---

## 🎉 Félicitations!

Votre site est maintenant en ligne et fonctionnel!

**Prochaines étapes**:
- Partager l'URL avec vos invités
- Surveiller les réservations sur Telegram
- Personnaliser le design si besoin

Bon événement! ✨