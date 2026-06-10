## Modifications prévues : 

---

### Story 1 : Chargement initial plus rapide
Mise en place du lazy loading.
Chargement différé des composants secondaires.
Réduction du poids des ressources les plus volumineuses.
Optimisation du chargement des éléments visibles dès l'arrivée sur la page.

---

### Story 2 : Réduction poids images
Conversion des images au format WebP.
Compression des images volumineuses.
Suppression des images inutilisées.

---

### Story 3 : Accessibilité améliorée
Ajout des attributs alt sur les images.
Correction de la hiérarchie des titres (h1, h2, h3...).
Ajout d'une balise main pour améliorer la structure sémantique.

---

### Story 4 : Réduction du nombre de requêtes
Analyse des ressources chargées au démarrage.
Mise en cache des ressources statiques.
Suppression des appels réseau inutiles ou redondants.

---

### Story 5 : Réduction du poids JS
Suppression du code JavaScript inutilisé.
Suppression des dépendances non utilisées.
Minification des fichiers JavaScript.
Supression ou changement des bibliothèques non essentielles.

---

### Story 6 : Optimisation du CSS
Suppression du CSS inutilisées.
Nettoyage des styles redondants.
Réduction de la taille des feuilles de style.

---

### Story 7 : Optimisation des animations
Réduction de l'impact des animations sur les performances.
Optimisation (suppression ?) des animations.
Simplification des effets visuels coûteux.

---

### Ordre de réalisation

Réduction du poids des images
Optimisation des animations
Optimisation du CSS
Réduction du poids JavaScript
Réduction du nombre de requêtes
Chargement initial plus rapide
Amélioration de l'accessibilité

### Résultats attendus

EcoIndex : D (44,99) --> A ou B (> 65)
Poids total de la page : 17 Mo --> moins de 5 Mo
Poids JavaScript : 8,9 Mo --> moins de 3 Mo
Images : 6,7 Mo --> moins de 2 Mo
Nombre de requêtes : 1467 --> moins de 200
Largest Contentful Paint (LCP) : 18,1 s --> moins de 4 s
First Contentful Paint (FCP) : 7 s --> moins de 2 s
Score Lighthouse Performance : 49 --> supérieur à 80
Score Lighthouse Accessibilité : 75 --> supérieur à 90