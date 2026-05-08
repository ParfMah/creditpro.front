# 🌐 KreditProfi Deutschland — Frontend

Site web professionnel de prêts en ligne, marché allemand.

---

## 📁 Structure des fichiers

```
/frontend
  /assets
    /css        → main.css, components.css, layout.css, animations.css, responsive.css
    /js         → config.js, api.js, auth.js, ui.js, animations.js,
                  simulator.js, wizard.js, client.js, admin.js
  index.html          → Startseite (Accueil)
  leistungen.html     → Leistungen (Services)
  simulation.html     → Kreditrechner (Simulateur)
  ueber-uns.html      → Über uns (À propos)
  kontakt.html        → Kontakt (Contact)
  beantragen.html     → Kreditantrag (Formulaire 5 étapes)
  mein-konto.html     → Espace client
  admin.html          → Interface administrateur
  login.html          → Connexion
  404.html            → Page d'erreur
```

---

## ⚙️ Configuration

Avant de déployer, modifiez `assets/js/config.js` :

```js
// Remplacer par l'URL de votre backend déployé sur Render :
const API_BASE_URL = 'https://votre-backend.onrender.com/api';
```

---

## 🚀 Déploiement sur Netlify

### Option 1 — Interface Netlify (recommandé)

1. Connectez-vous sur [netlify.com](https://netlify.com)
2. Cliquez **"Add new site" → "Deploy manually"**
3. Glissez-déposez le dossier `/frontend` complet
4. Votre site est en ligne en 30 secondes ✅

### Option 2 — Netlify CLI

```bash
npm install -g netlify-cli
cd frontend
netlify deploy --prod --dir .
```

### Configuration `_redirects` (SPA)

Créez un fichier `_redirects` à la racine du frontend :
```
/*  /index.html  200
```

---

## 🚀 Déploiement sur Vercel

### Option 1 — Interface Vercel

1. Connectez-vous sur [vercel.com](https://vercel.com)
2. **"Add New Project" → "Import"** votre dépôt GitHub
3. Framework : **"Other"** (pas de framework)
4. Root directory : `frontend`
5. Cliquez **Deploy** ✅

### Option 2 — Vercel CLI

```bash
npm install -g vercel
cd frontend
vercel --prod
```

### `vercel.json` (à créer si nécessaire)

```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

---

## 🔗 Variables d'environnement

Aucune variable d'environnement côté frontend — tout est configuré dans `config.js`.

---

## 🔐 Accès administrateur

- URL : `votre-site.netlify.app/admin.html`
- Email : `admin@kreditprofi.de`
- Mot de passe : `Admin@2024Secure`

⚠️ **Changez le mot de passe admin immédiatement après le premier déploiement.**

---

## 📋 Checklist de déploiement

- [ ] Mettre à jour `API_BASE_URL` dans `config.js`
- [ ] Déployer le backend sur Render (voir backend/README.md)
- [ ] Tester la connexion admin
- [ ] Tester la soumission d'un formulaire de demande
- [ ] Vérifier les emails automatiques

---

## 🛠️ Développement local

Aucune dépendance npm requise côté frontend.

Ouvrez simplement `index.html` dans un navigateur, ou utilisez un serveur local :

```bash
# Avec Python
python -m http.server 3000

# Avec Node.js (npx)
npx serve .

# Avec VS Code → Extension "Live Server" (recommandé)
```

---

*KreditProfi Deutschland — © 2024*
