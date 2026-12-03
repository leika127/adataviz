# 🎸 Adataviz — Les Trans Musicales de Rennes en données

Application web qui explore l'historique des concerts du festival **Les Trans Musicales de Rennes**, à partir des **données ouvertes de Rennes Métropole**.

Projet réalisé dans le cadre de ma formation à **Ada Tech School** (Titre Pro Concepteur Développeur d'Applications).

🔗 **Voir le site en ligne : [adataviz-anthony.netlify.app](https://adataviz-anthony.netlify.app)**

---

## ✨ Fonctionnalités

- Récupération de **toutes les données** depuis l'API open data de Rennes Métropole. L'API renvoie les résultats par pages : l'appli lit d'abord le nombre total d'enregistrements, puis lance les requêtes en parallèle.
- Affichage des artistes sous forme de **cartes groupées par année** : nom, date du premier concert et salle
- **Recherche** par nom d'artiste
- **Filtre** par année
- **Tri** par date ou par nom
- **Statistiques** : nombre de concerts par décennie et top des salles
- Gestion des **données manquantes** (« Date inconnue », « Salle inconnue ») et des états de chargement et d'erreur
- Carte de Rennes intégrée

## 🛠️ Stack technique

- **JavaScript** natif (modules ES), HTML, CSS
- **Vite** pour le serveur de développement et le build
- **Vitest** pour les tests unitaires

## 🧪 Tests

La logique métier (formatage des données, filtres, tris, dates en français) est isolée dans `src/utils.js`. Elle est couverte par **une vingtaine de tests unitaires** dans `src/utils.test.js`.

```bash
npm test
```

## 📁 Organisation du projet

```
adataviz/
├── index.html
├── src/
│   ├── main.js          # Appel à l'API et affichage (DOM)
│   ├── utils.js         # Fonctions pures : formatage, filtres, tris, statistiques
│   ├── utils.test.js    # Tests unitaires (Vitest)
│   └── style.css
└── package.json
```

## 🚀 Lancer le projet en local

**Prérequis** : Node.js installé.

```bash
npm install
npm run dev
```

Ouvrir ensuite l'adresse affichée dans le terminal (en général `http://localhost:5173`).

## 📊 Source des données

[Rennes Métropole — Open Data : artistes et concerts des Trans Musicales](https://data.rennesmetropole.fr/explore/dataset/artistes_concerts_transmusicales/)
