# Exercices — JavaScript (DOM et Asynchrone)

> **Prérequis** : Avoir lu [cours.md](./cours.md)
> **Comment tester** : Créez un fichier `.html` et ouvrez-le dans votre navigateur

---

## Exercice 1 — Compteur Interactif

**Objectif** : Manipuler le DOM et réagir aux événements.

Créez une page avec un compteur qui affiche `0`. Ajoutez trois boutons :
- **`+`** : incrémente le compteur
- **`-`** : décrémente le compteur (minimum 0)
- **`Reset`** : remet à zéro

**Bonus :** La valeur affichée devient rouge si elle est à 0, verte sinon.

<details>
<summary>Solution</summary>

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Compteur</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: Arial, sans-serif; display: flex; justify-content: center; align-items: center; height: 100vh; background: #f5f5f5; }
    .compteur { background: white; border-radius: 12px; padding: 40px; box-shadow: 0 4px 12px rgba(0,0,0,0.1); text-align: center; }
    .valeur { font-size: 4rem; font-weight: bold; margin: 20px 0; transition: color 0.3s; }
    .valeur.zero { color: #f44336; }
    .valeur.positif { color: #4CAF50; }
    .boutons { display: flex; gap: 12px; justify-content: center; }
    button { padding: 12px 24px; font-size: 1.25rem; border: none; border-radius: 8px; cursor: pointer; font-weight: bold; }
    #btnMoins { background: #f44336; color: white; }
    #btnPlus { background: #4CAF50; color: white; }
    #btnReset { background: #9e9e9e; color: white; font-size: 1rem; }
  </style>
</head>
<body>
  <div class="compteur">
    <h1>Compteur</h1>
    <div class="valeur zero" id="valeur">0</div>
    <div class="boutons">
      <button id="btnMoins">−</button>
      <button id="btnReset">Reset</button>
      <button id="btnPlus">+</button>
    </div>
  </div>

  <script>
    let count = 0;
    const valeurElem = document.querySelector("#valeur");

    function afficher() {
      valeurElem.textContent = count;
      valeurElem.className = "valeur " + (count === 0 ? "zero" : "positif");
    }

    document.querySelector("#btnPlus").addEventListener("click", () => {
      count++;
      afficher();
    });

    document.querySelector("#btnMoins").addEventListener("click", () => {
      if (count > 0) count--;
      afficher();
    });

    document.querySelector("#btnReset").addEventListener("click", () => {
      count = 0;
      afficher();
    });
  </script>
</body>
</html>
```
</details>

---

## Exercice 2 — Formulaire Interactif avec Validation

**Objectif** : Gérer les événements de formulaire et valider les données côté client.

Créez un formulaire d'inscription avec :
- Champ "Nom" (minimum 3 caractères)
- Champ "Email" (format email valide)
- Champ "Mot de passe" (minimum 8 caractères, au moins 1 chiffre)
- Champ "Confirmer le mot de passe" (doit correspondre)

Pour chaque champ :
- Afficher un message d'erreur en rouge si invalide
- Afficher un message ✓ en vert si valide
- La validation se déclenche en temps réel (`input`) ET à la soumission

Au clic sur "S'inscrire" :
- Si tout est valide, afficher "Inscription réussie pour [nom] !"
- Sinon, afficher tous les messages d'erreur

<details>
<summary>Solution</summary>

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Inscription</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: Arial, sans-serif; background: #f0f2f5; display: flex; justify-content: center; padding: 40px 20px; }
    form { background: white; padding: 40px; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.1); width: 100%; max-width: 420px; }
    h1 { margin-bottom: 24px; font-size: 1.4rem; }
    .champ { margin-bottom: 20px; }
    label { display: block; margin-bottom: 6px; font-weight: 600; font-size: 0.9rem; color: #444; }
    input { width: 100%; padding: 10px 12px; border: 2px solid #ddd; border-radius: 6px; font-size: 1rem; transition: border-color 0.2s; }
    input:focus { outline: none; border-color: #2196F3; }
    input.valide { border-color: #4CAF50; }
    input.invalide { border-color: #f44336; }
    .message { font-size: 0.8rem; margin-top: 4px; min-height: 18px; }
    .message.erreur { color: #f44336; }
    .message.succes { color: #4CAF50; }
    button { width: 100%; padding: 12px; background: #2196F3; color: white; border: none; border-radius: 6px; font-size: 1rem; font-weight: 600; cursor: pointer; }
    button:hover { background: #1976D2; }
    .alerte { padding: 12px; border-radius: 6px; margin-bottom: 16px; font-size: 0.9rem; }
    .alerte.succes { background: #e8f5e9; color: #2e7d32; border: 1px solid #a5d6a7; }
    .alerte.erreur { background: #ffebee; color: #c62828; border: 1px solid #ef9a9a; }
  </style>
</head>
<body>
  <form id="formulaire" novalidate>
    <h1>Créer un compte</h1>
    <div id="alerte"></div>

    <div class="champ">
      <label for="nom">Nom complet</label>
      <input type="text" id="nom" placeholder="Alice Dupont">
      <div class="message" id="msg-nom"></div>
    </div>
    <div class="champ">
      <label for="email">Email</label>
      <input type="email" id="email" placeholder="alice@exemple.com">
      <div class="message" id="msg-email"></div>
    </div>
    <div class="champ">
      <label for="mdp">Mot de passe</label>
      <input type="password" id="mdp" placeholder="Minimum 8 caractères + 1 chiffre">
      <div class="message" id="msg-mdp"></div>
    </div>
    <div class="champ">
      <label for="confirm">Confirmer le mot de passe</label>
      <input type="password" id="confirm" placeholder="Répéter le mot de passe">
      <div class="message" id="msg-confirm"></div>
    </div>
    <button type="submit">S'inscrire</button>
  </form>

  <script>
    function validerNom(valeur) {
      if (!valeur) return "Le nom est requis";
      if (valeur.length < 3) return "Minimum 3 caractères";
      return null;
    }

    function validerEmail(valeur) {
      if (!valeur) return "L'email est requis";
      if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(valeur)) return "Format email invalide";
      return null;
    }

    function validerMdp(valeur) {
      if (!valeur) return "Le mot de passe est requis";
      if (valeur.length < 8) return "Minimum 8 caractères";
      if (!/\d/.test(valeur)) return "Doit contenir au moins un chiffre";
      return null;
    }

    function validerConfirm(valeur) {
      const mdp = document.querySelector("#mdp").value;
      if (!valeur) return "Confirmez votre mot de passe";
      if (valeur !== mdp) return "Les mots de passe ne correspondent pas";
      return null;
    }

    function afficherEtat(inputId, msgId, erreur) {
      const input = document.querySelector(`#${inputId}`);
      const msg = document.querySelector(`#${msgId}`);
      if (erreur) {
        input.className = "invalide";
        msg.className = "message erreur";
        msg.textContent = erreur;
      } else {
        input.className = "valide";
        msg.className = "message succes";
        msg.textContent = "✓";
      }
      return !erreur;
    }

    const champs = [
      { id: "nom",     msgId: "msg-nom",     valider: validerNom },
      { id: "email",   msgId: "msg-email",   valider: validerEmail },
      { id: "mdp",     msgId: "msg-mdp",     valider: validerMdp },
      { id: "confirm", msgId: "msg-confirm", valider: validerConfirm }
    ];

    champs.forEach(({ id, msgId, valider }) => {
      document.querySelector(`#${id}`).addEventListener("input", (e) => {
        afficherEtat(id, msgId, valider(e.target.value));
      });
    });

    document.querySelector("#formulaire").addEventListener("submit", (e) => {
      e.preventDefault();
      const alerte = document.querySelector("#alerte");

      const toutValide = champs.every(({ id, msgId, valider }) => {
        const val = document.querySelector(`#${id}`).value;
        return afficherEtat(id, msgId, valider(val));
      });

      if (toutValide) {
        const nom = document.querySelector("#nom").value;
        alerte.className = "alerte succes";
        alerte.textContent = `Inscription réussie pour ${nom} !`;
      } else {
        alerte.className = "alerte erreur";
        alerte.textContent = "Veuillez corriger les erreurs avant de continuer.";
      }
    });
  </script>
</body>
</html>
```
</details>

---

## Exercice 3 — Appel API et Affichage Dynamique

**Objectif** : Utiliser `fetch` + `async/await` pour afficher des données d'une API publique.

Utilisez l'API publique `https://jsonplaceholder.typicode.com/posts` pour :

1. Au chargement de la page, récupérer les 10 premiers posts et les afficher sous forme de cartes
2. Afficher un indicateur de chargement pendant la requête
3. En cas d'erreur, afficher un message d'erreur
4. Ajouter un bouton "Charger plus" qui charge 10 posts supplémentaires
5. Ajouter un champ de recherche qui filtre les posts affichés par titre (en local)

**Structure d'un post :**
```json
{ "id": 1, "userId": 1, "title": "...", "body": "..." }
```

<details>
<summary>Solution</summary>

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Posts</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: Arial, sans-serif; background: #f5f5f5; padding: 24px; }
    h1 { margin-bottom: 20px; }
    .barre { display: flex; gap: 12px; margin-bottom: 24px; }
    .barre input { flex: 1; padding: 10px 14px; border: 2px solid #ddd; border-radius: 6px; font-size: 1rem; }
    .barre input:focus { outline: none; border-color: #2196F3; }
    .grille { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 16px; }
    .carte { background: white; border-radius: 8px; padding: 16px; box-shadow: 0 2px 6px rgba(0,0,0,0.08); }
    .carte h2 { font-size: 1rem; margin-bottom: 8px; color: #333; }
    .carte p { font-size: 0.85rem; color: #666; line-height: 1.5; }
    .carte .id { font-size: 0.75rem; color: #999; margin-bottom: 8px; }
    .chargement { text-align: center; padding: 40px; color: #888; }
    .erreur { background: #ffebee; color: #c62828; padding: 16px; border-radius: 8px; margin-bottom: 16px; }
    .pied { text-align: center; margin-top: 24px; }
    .btn { padding: 10px 24px; background: #2196F3; color: white; border: none; border-radius: 6px; cursor: pointer; font-size: 1rem; }
    .btn:disabled { background: #bdbdbd; cursor: not-allowed; }
  </style>
</head>
<body>
  <h1>Articles</h1>
  <div class="barre">
    <input type="text" id="recherche" placeholder="Rechercher par titre...">
  </div>
  <div id="erreur" style="display:none" class="erreur"></div>
  <div id="grille" class="grille"></div>
  <div id="chargement" class="chargement" style="display:none">Chargement...</div>
  <div class="pied">
    <button id="btnPlus" class="btn">Charger plus</button>
  </div>

  <script>
    let tousLesPosts = [];
    let postAffiches = [];
    let page = 1;
    const PAR_PAGE = 10;

    async function chargerPosts(debut, fin) {
      const chargement = document.querySelector("#chargement");
      const erreurDiv = document.querySelector("#erreur");
      chargement.style.display = "block";
      erreurDiv.style.display = "none";

      try {
        const response = await fetch("https://jsonplaceholder.typicode.com/posts");
        if (!response.ok) throw new Error(`Erreur ${response.status}`);
        const posts = await response.json();
        tousLesPosts = posts;
        postAffiches = posts.slice(0, PAR_PAGE);
        afficherPosts(postAffiches);
      } catch (e) {
        erreurDiv.style.display = "block";
        erreurDiv.textContent = `Erreur : ${e.message}`;
      } finally {
        chargement.style.display = "none";
      }
    }

    function afficherPosts(posts) {
      const grille = document.querySelector("#grille");
      grille.innerHTML = "";

      if (posts.length === 0) {
        grille.innerHTML = '<p style="grid-column:1/-1;text-align:center;color:#888">Aucun résultat</p>';
        return;
      }

      posts.forEach(post => {
        const carte = document.createElement("div");
        carte.className = "carte";
        carte.innerHTML = `
          <div class="id">Post #${post.id} — Utilisateur ${post.userId}</div>
          <h2>${post.title}</h2>
          <p>${post.body}</p>
        `;
        grille.append(carte);
      });
    }

    document.querySelector("#btnPlus").addEventListener("click", () => {
      page++;
      const fin = page * PAR_PAGE;
      postAffiches = tousLesPosts.slice(0, fin);
      afficherPosts(postAffiches);

      const btnPlus = document.querySelector("#btnPlus");
      if (fin >= tousLesPosts.length) {
        btnPlus.disabled = true;
        btnPlus.textContent = "Tous les posts sont chargés";
      }
    });

    document.querySelector("#recherche").addEventListener("input", (e) => {
      const terme = e.target.value.toLowerCase();
      const filtres = postAffiches.filter(p => p.title.toLowerCase().includes(terme));
      afficherPosts(filtres);
    });

    chargerPosts();
  </script>
</body>
</html>
```
</details>
