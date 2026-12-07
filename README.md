# 🚲 Location de Vélos Interactive

![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Leaflet](https://img.shields.io/badge/Leaflet-1.5-199900?style=for-the-badge&logo=leaflet&logoColor=white)

> Application « Single Page Application » de réservation de vélos : carte interactive des stations JCDecaux de Rouen, formulaire de réservation avec signature électronique et compte à rebours.

## ✨ Fonctionnement

1. Un **diaporama** présente le parcours d'utilisation.
2. La **carte interactive** (Leaflet) affiche en temps réel les stations du réseau JCDecaux de Rouen (nom, adresse, vélos et places disponibles).
3. En cliquant sur une station puis sur « Réserver », le visiteur saisit nom et prénom, puis **signe sur un canvas** pour confirmer.
4. La réservation expire au bout de 20 minutes : un **compte à rebours** s'affiche et l'état est conservé via `sessionStorage` / `localStorage` (rechargement de page géré).

## 🧱 Technologies

- **JavaScript vanilla** (POO, classes ES6, sans framework) ;
- **Leaflet** pour la carte et les marqueurs ;
- **API JCDecaux** pour les données temps réel des stations ;
- **Canvas API** pour la signature, **Web Storage** pour la persistance.

## 🚀 Installation

L'application nécessite une **clé d'API JCDecaux** (gratuite sur [developer.jcdecaux.com](https://developer.jcdecaux.com)) :

1. Copiez le fichier de configuration :

   ```bash
   cp js/config.example.js js/config.js
   ```

2. Renseignez votre clé dans `js/config.js` :

   ```js
   window.VELIB_API_KEY = 'votre_clé_api'
   ```

3. Servez les fichiers statiques, par exemple avec Docker :

   ```bash
   docker-compose up -d
   ```

   puis ouvrez `http://localhost:8080/` (ou n'importe quel serveur statique : `php -S localhost:8000`, extension Live Server…).

> ⚠️ `js/config.js` contient votre clé personnelle : il est ignoré par Git et ne doit jamais être commité.

## 🖼️ Capture

![Carte des stations](docs/screenshot-map.png)

*(capture à ajouter)*

## 📁 Structure

```
index.html      Page unique (SPA)
js/             Classes : Map, Diaporama, Infos, Canvas, Timer, RestoreData
style.css       Styles
assets/         Images du diaporama et marqueurs
```
