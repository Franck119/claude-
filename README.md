# Nuit de la Traversée 2026

Site web de réservation pour l'événement "Nuit de la Traversée 2026" - Une Nuit pour Traverser avec Foi à Moscou.

## 🌟 Design

Design spatial élégant avec:
- **Fond galaxie animé**: Dégradé bleu → violet → rose avec étoiles animées
- **Drapeau russe**: Animation de flottement
- **Titre doré**: Typographie script élégante
- **Compte à rebours**: Timer en temps réel jusqu'à l'événement
- **3 sections**: Détails, Code Vestimentaire Élégant, Dress Code
- **Formulaire de réservation**: Design frosted glass

## 📋 Fonctionnalités

- ✅ Compte à rebours en temps réel
- ✅ Formulaire de réservation complet
- ✅ Validation des données
- ✅ Formatage automatique du téléphone (Russie/France)
- ✅ Notifications Telegram instantanées
- ✅ Design responsive
- ✅ Animations fluides
- ✅ Backend serverless Vercel

## 🚀 Déploiement Rapide

### 1. Créer un Bot Telegram

1. Ouvrir Telegram → Chercher **@BotFather**
2. Envoyer `/newbot` et suivre les instructions
3. **Copier le TOKEN** (ex: `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`)
4. Créer un groupe/canal et ajouter le bot
5. Obtenir le **CHAT_ID**:
   - Envoyer un message dans le groupe
   - Ouvrir: `https://api.telegram.org/bot<TOKEN>/getUpdates`
   - Copier le `chat.id` (nombre négatif pour les groupes)

### 2. Déployer sur Vercel

1. Aller sur [vercel.com](https://vercel.com) et se connecter avec GitHub
2. Créer un nouveau repository GitHub et uploader tous les fichiers
3. Dans Vercel: **Add New... → Project**
4. Importer votre repository
5. **AVANT de déployer**, ajouter les variables d'environnement:
   - `TELEGRAM_BOT_TOKEN` = Votre token
   - `TELEGRAM_CHAT_ID` = Votre chat ID
6. Cliquer **Deploy**
7. Votre site est en ligne! 🎉

## 📁 Structure

```
nuit-de-la-traversee-2026/
├── index.html              # Page principale
├── css/
│   └── styles.css         # Styles avec thème spatial
├── js/
│   └── script.js          # Countdown + Form logic
├── api/
│   └── register.js        # API Telegram
├── vercel.json            # Config Vercel
├── package.json           # Dépendances
└── README.md              # Documentation
```

## 🎯 Variables d'Environnement

Dans **Vercel Dashboard → Settings → Environment Variables**:

| Variable | Description | Exemple |
|----------|-------------|---------|
| `TELEGRAM_BOT_TOKEN` | Token du bot Telegram | `123456789:ABCdef...` |
| `TELEGRAM_CHAT_ID` | ID du chat/groupe | `-1001234567890` |

## 🎨 Personnalisation

### Changer la date de l'événement
Dans `js/script.js`, ligne 2:
```javascript
const eventDate = new Date('2025-12-31T20:00:00').getTime();
```

### Modifier les couleurs
Dans `css/styles.css`, section `:root`:
```css
--gold: #D4AF37;
--space-blue: #1a2b5f;
--purple: #4a2b5f;
--pink: #8b3a62;
```

## 📱 Support

Pour toute question, contactez Impact Centre Chrétien.

---

© 2026 Impact Centre Chrétien. Tous droits réservés.