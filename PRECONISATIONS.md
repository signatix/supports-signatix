# Préconisations d'amélioration — Supports Signatix

## Vue d'ensemble

Application web statique (HTML/CSS/JS vanilla) servant d'assistant de recommandation de supports d'impression Signatix. ~443 lignes de code, Tailwind CSS via CDN, aucun framework JS.

Structure actuelle :

```
index.html   (57 lignes)  - Structure UI
style.css    (28 lignes)  - Styles custom
script.js    (96 lignes)  - Logique applicative
data.js      (262 lignes) - Catalogue produits
favicon.ico
```

---

## Préconisations

### 1. HAUTE PRIORITE — Éliminer la duplication dans `data.js`

**Constat** : Le fichier `data.js` contient ~144 entrées produit avec environ 40% de duplication. Par exemple, "Plexi 5mm" et "Plexi 8mm" apparaissent chacun 6 fois dans différentes catégories d'usage.

**Risque** : Incohérence lors des mises à jour — modifier un prix ou un nom oblige à retrouver et modifier N entrées.

**Préconisation** : Restructurer en un catalogue de produits uniques référencés par ID :

```js
const produits = {
  1: { nom: "Panneau PVC 2mm", prix: "À partir de 9,00€", url: "https://..." },
  2: { nom: "Panneau PVC 3mm", prix: "À partir de 10,00€", url: "https://..." },
  // ...
};

const recommandations = {
  "vitrine-magasin": [1, 2, 5, 12],
  "signalétique-extérieure": [1, 5, 27],
  // ...
};
```

**Effort** : Moyen

---

### 2. HAUTE PRIORITE — Corriger les fautes de frappe dans les données

**Constat** : 8+ noms de produits ont des espaces en trop en fin de chaîne :
- "Plexi 5mm " (6 occurrences)
- "Papier peint pré-encollé " (3 occurrences)
- "Papier dos bleu 120g " (1 occurrence)
- "Panneau alvéolé 3mm " (3 occurrences)
- etc.

**Risque** : Problèmes d'affichage et incohérence visuelle.

**Effort** : Faible

---

### 3. MOYENNE PRIORITE — Sécuriser l'injection HTML (XSS)

**Constat** : `script.js` utilise `innerHTML` avec interpolation directe de variables :

```js
<h3>${rec.nom}</h3>
<a href="${rec.url}">...
```

Les données proviennent de `data.js` (source de confiance), donc le risque actuel est faible. Cependant, si les données proviennent un jour d'une API ou d'une saisie utilisateur, c'est une faille XSS exploitable.

**Préconisation** : Utiliser `document.createElement()` / `textContent` au lieu de `innerHTML`, ou ajouter une fonction d'échappement HTML.

**Effort** : Moyen

---

### 4. MOYENNE PRIORITE — Ajouter la validation des entrées

**Constat** :
- `script.js` : la valeur du `<select>` n'est pas validée avant d'accéder à `recommandations[usage]`
- Aucune vérification que les éléments DOM existent avant d'y attacher des listeners

**Préconisation** :

```js
if (usage && usage in recommandations) {
  showResults(usage);
}

const usageSelect = document.getElementById("usageSelect");
if (!usageSelect) {
  console.error("Élément usageSelect introuvable");
  return;
}
```

**Effort** : Faible

---

### 5. MOYENNE PRIORITE — Ajouter le Subresource Integrity (SRI) sur les CDN

**Constat** : `index.html` charge Tailwind CSS et Google Fonts sans hash d'intégrité. Si le CDN est compromis, du code malveillant pourrait être injecté.

**Préconisation** : Ajouter les attributs `integrity` et `crossorigin`, ou intégrer Tailwind localement via un build.

**Effort** : Faible

---

### 6. MOYENNE PRIORITE — Mettre en place des tests automatisés

**Constat** : Aucune infrastructure de test. Toute régression est détectable uniquement manuellement.

**Préconisation** : Ajouter au minimum des tests unitaires sur la cohérence des données :
- Toutes les URLs de produits sont valides
- Pas de doublons non voulus
- Pas d'espaces en trop dans les noms
- Chaque catégorie a au moins un produit

Outils recommandés : Vitest ou Jest.

**Effort** : Moyen

---

### 7. MOYENNE PRIORITE — Ajouter ESLint + Prettier

**Constat** : Pas de linter ni de formatteur. Le code mélange guillemets simples et doubles de façon incohérente.

**Préconisation** : Configurer ESLint + Prettier avec une config minimale.

**Effort** : Faible

---

### 8. BASSE PRIORITE — Améliorer l'accessibilité (a11y)

**Constat** :
- Pas d'`aria-label` sur le dropdown de sélection
- Pas de gestion du focus après affichage des résultats
- Les icônes SVG n'ont pas `aria-hidden="true"`
- Le bouton "Réinitialiser" utilise `.hidden` sans attribut ARIA

**Préconisation** : Ajouter les attributs ARIA nécessaires et tester avec un lecteur d'écran.

**Effort** : Moyen

---

### 9. BASSE PRIORITE — Ajouter un fichier `.gitignore`

**Constat** : Le dépôt n'a pas de `.gitignore`. Des fichiers indésirables (`.DS_Store`, `node_modules/`, etc.) pourraient être commités accidentellement.

**Effort** : Faible

---

### 10. BASSE PRIORITE — Gérer les erreurs de chargement des images

**Constat** : Les images produit sont hébergées sur `signatix.fr/img/...`. Aucun fallback en cas d'erreur réseau.

**Préconisation** : Ajouter un attribut `onerror` sur les images ou un fallback CSS/placeholder.

**Effort** : Faible

---

### 11. BASSE PRIORITE — Adopter une convention de commits

**Constat** : L'historique git contient des messages génériques ("Add files via upload", "Update script.js").

**Préconisation** : Adopter [Conventional Commits](https://www.conventionalcommits.org/) pour améliorer la traçabilité.

**Effort** : Faible

---

## Résumé

| # | Priorité | Préconisation | Effort |
|---|----------|--------------|--------|
| 1 | Haute | Refactorer la duplication dans `data.js` | Moyen |
| 2 | Haute | Corriger les espaces en trop dans les noms | Faible |
| 3 | Moyenne | Sécuriser l'injection HTML (XSS) | Moyen |
| 4 | Moyenne | Ajouter la validation des entrées | Faible |
| 5 | Moyenne | Ajouter le SRI sur les CDN | Faible |
| 6 | Moyenne | Mettre en place des tests | Moyen |
| 7 | Moyenne | Ajouter ESLint + Prettier | Faible |
| 8 | Basse | Améliorer l'accessibilité | Moyen |
| 9 | Basse | Ajouter `.gitignore` | Faible |
| 10 | Basse | Gérer les erreurs images | Faible |
| 11 | Basse | Convention de commits | Faible |

## Points positifs

- Code simple et lisible, pas de sur-ingénierie
- Bonne séparation données / logique / vue
- README clair et bien structuré
- UI moderne et responsive grâce à Tailwind
- Aucune dépendance serveur, déploiement immédiat
- Temps de chargement rapide
