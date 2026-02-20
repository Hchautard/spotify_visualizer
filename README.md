# 🎵 Spotify Artist Visualizer

Une petite app web qui permet de rechercher un artiste et d'afficher ses infos en un clin d'œil : genre musical, pays d'origine, années d'activité et bien plus.

Construit avec **Astro** + **React** + **Motion**, et alimenté par l'API [TheAudioDB](https://www.theaudiodb.com/).

---

## 🚀 Démarrage rapide

```sh
npm install
npm run dev
```

L'app tourne sur **http://localhost:4321** par défaut.

---

## 📁 Structure du projet

```
/
├── public/
│   └── favicon.svg
├── src/
│   ├── assets/          # Images et SVGs
│   ├── components/      # Composants React et Astro
│   │   ├── SearchBar.jsx
│   │   └── Button.jsx
│   ├── layouts/
│   │   └── Layout.astro
│   ├── models/
│   │   └── artist.ts    # Modèle de données Artist
│   ├── motions/         # Animations Motion
│   ├── pages/
│   │   ├── index.astro
│   │   └── Home.astro
│   └── services/
│       └── call-api.ts  # Appels à TheAudioDB
└── package.json
```

---

## 🔑 Variables d'environnement

Crée un fichier `.env` à la racine du projet :

```env
PUBLIC_API_KEY=ta_clé_api_theaudiodb
```

> Sans clé, l'app utilise automatiquement la clé publique de test (`123`), qui peut être limitée.

---

## 🛠️ Commandes disponibles

| Commande             | Action                                      |
| :------------------- | :------------------------------------------ |
| `npm install`        | Installe les dépendances                    |
| `npm run dev`        | Lance le serveur de dev sur `localhost:4321`|
| `npm run build`      | Build le site dans `./dist/`                |
| `npm run preview`    | Prévisualise le build en local              |
| `npm run pretty`     | Formate le code avec Prettier               |

---

## 🧰 Stack technique

- [Astro](https://astro.build) — framework principal
- [React](https://react.dev) — composants interactifs
- [Motion](https://motion.dev) — animations fluides
- [TheAudioDB API](https://www.theaudiodb.com/api_guide.php) — données musicales