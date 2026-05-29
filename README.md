# Questionnaire de satisfaction LECTIO — version en ligne

Questionnaire de satisfaction interactif, **anonyme**, à héberger gratuitement sur **GitHub Pages**.
Les réponses arrivent automatiquement dans une **feuille Google Sheets** — **sans e-mail**, sans serveur à gérer.

- ✅ Nom et prénom **facultatifs** (l'apprenant peut rester anonyme)
- ✅ Remontée **automatique** des réponses (pas de `mailto:`, pas de copier-coller)
- ✅ Fonctionne sur téléphone, tablette et ordinateur
- ✅ Boutons 😊 / 😐 / 🙁 adaptés aux publics A2–B1

---

## Comment ça marche

```
Apprenant (navigateur)  ──►  Application Google Apps Script  ──►  Feuille Google Sheets
   index.html (GitHub Pages)        (reçoit et range)                 (1 ligne par réponse)
```

Vous devez faire **deux choses** : préparer la collecte (Google), puis publier la page (GitHub).

---

## ÉTAPE 1 — Créer la feuille de réponses

1. Allez sur https://sheets.google.com et créez une **nouvelle feuille de calcul vierge**.
2. Renommez-la, par exemple : **« Satisfaction LECTIO »**.
3. Laissez-la ouverte.

> L'onglet « Réponses » et les colonnes seront créés **automatiquement** à la première réponse.

---

## ÉTAPE 2 — Ajouter le script de réception

1. Dans la feuille, menu **Extensions ▸ Apps Script**.
2. Effacez le code affiché par défaut.
3. Ouvrez le fichier **`Code.gs`** fourni, **copiez tout son contenu** et collez-le dans l'éditeur.
4. Cliquez sur l'icône **Enregistrer** (💾).

---

## ÉTAPE 3 — Publier l'application et récupérer l'URL

1. En haut à droite, cliquez sur **Déployer ▸ Nouveau déploiement**.
2. Cliquez sur la roue dentée ⚙️ puis choisissez le type **« Application Web »**.
3. Réglez :
   - **Description** : `Questionnaire LECTIO`
   - **Exécuter en tant que** : **Moi**
   - **Qui a accès** : **Tout le monde** *(indispensable pour que les apprenants puissent répondre)*
4. Cliquez sur **Déployer**.
5. Autorisez l'accès quand Google le demande (choisissez votre compte ▸ *Avancé* ▸ *Accéder à … (non sécurisé)* ▸ *Autoriser*). C'est normal : c'est **votre** propre script.
6. Copiez l'**URL de l'application Web** affichée. Elle ressemble à :
   ```
   https://script.google.com/macros/s/AKfycb.............../exec
   ```

> 💡 Test : ouvrez cette URL dans le navigateur. Un message de confirmation doit s'afficher.

---

## ÉTAPE 4 — Brancher la page sur votre feuille

1. Ouvrez **`index.html`** avec un éditeur de texte (Bloc-notes, VS Code…).
2. Trouvez cette ligne (tout en haut du `<script>`) :
   ```js
   var ENDPOINT_URL = "COLLEZ_ICI_VOTRE_URL_GOOGLE_APPS_SCRIPT";
   ```
3. Remplacez le texte entre guillemets par **votre URL** copiée à l'étape 3 :
   ```js
   var ENDPOINT_URL = "https://script.google.com/macros/s/AKfycb.../exec";
   ```
4. Enregistrez le fichier.

> Tant que cette URL n'est pas remplie, la page fonctionne en **mode démonstration** : elle affiche le message de remerciement mais **n'envoie rien**.

---

## ÉTAPE 5 — Mettre en ligne sur GitHub Pages

1. Créez un dépôt sur https://github.com (ex. `satisfaction-lectio`).
2. Déposez le fichier **`index.html`** à la racine du dépôt (le nom **doit** être `index.html`).
3. Dans le dépôt : **Settings ▸ Pages**.
4. Sous **Source**, choisissez la branche **`main`** et le dossier **`/ (root)`**, puis **Save**.
5. Au bout d'une minute, GitHub affiche l'adresse publique, du type :
   ```
   https://votre-compte.github.io/satisfaction-lectio/
   ```
6. Partagez ce lien (ou un QR code) avec les apprenants. C'est prêt !

---

## Voir les réponses

Toutes les réponses s'ajoutent en temps réel dans l'onglet **« Réponses »** de votre feuille Google Sheets,
une ligne par participant. Vous pouvez les trier, filtrer, ou créer un graphique directement dans Google Sheets.

---

## Modifier les questions

Les questions sont définies en clair dans `index.html`, dans les listes `QUESTIONS_1` et `QUESTIONS_2`.
Si vous ajoutez/retirez une question (q8, q9…), pensez à ajouter la colonne correspondante
dans `HEADERS` **et** dans `sheet.appendRow([...])` du fichier `Code.gs`, puis **redéployez**
(Déployer ▸ Gérer les déploiements ▸ ✏️ ▸ Nouvelle version).

---

## Confidentialité

- Aucune adresse e-mail, aucune connexion ni identifiant n'est demandé à l'apprenant.
- Le nom est **facultatif** : un champ laissé vide reste vide.
- Aucune adresse IP n'est enregistrée par le script.
- Les données restent dans **votre** feuille Google, accessible à vous seul·e.
