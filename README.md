# ✨ Générateur de Citations

> Application web d'une seule page qui affiche une citation aléatoire récupérée depuis une API publique, avec système de repli à trois niveaux.

**Auteur :** Thomas Sonzogni

---

## 📌 À propos

Petit projet d'apprentissage centré sur la **consommation d'API REST côté navigateur** en JavaScript pur. Aucun framework, aucune dépendance, aucun build : un seul fichier `index.html` contenant le HTML, le CSS et le JavaScript.

L'intérêt du projet ne tient pas à la fonctionnalité — afficher une citation est trivial — mais à la **gestion des cas où l'API ne répond pas**. Un appel réseau échoue régulièrement : service indisponible, latence excessive, blocage CORS. L'application est construite pour rester utilisable dans tous ces cas.

---

## 🎯 Fonctionnalités

- **Citation aléatoire** au chargement de la page et à la demande
- **Test de connectivité** automatique au démarrage, avec indicateur d'état visible
- **Repli en cascade** sur une API alternative puis sur une base locale
- **Statistiques** de la citation affichée : nombre de caractères, nombre de mots, source
- **Bouton de diagnostic** listant le statut de chaque API
- **Raccourci clavier** : la barre d'espace génère une nouvelle citation
- **Interface responsive** au style « glassmorphism » (dégradé, flou d'arrière-plan)

---

## 🔄 La cascade de repli

C'est le cœur du projet. Trois niveaux se déclenchent successivement :

| Niveau | Source | Déclenchement |
|---|---|---|
| 1 | **Quotable API** (`api.quotable.io`) | Tentative par défaut, avec délai maximal de 5 secondes |
| 2 | **ZenQuotes API** (`zenquotes.io`) | Si Quotable échoue ou expire |
| 3 | **Citations locales** | Si les deux API sont injoignables — 5 citations en dur dans le code |

Deux mécanismes rendent cette cascade fiable :

**Le timeout explicite.** Un `fetch` sans limite de temps peut laisser l'interface bloquée indéfiniment. Un `AbortController` interrompt la requête au bout de 5 secondes et bascule sur le niveau suivant :

```javascript
const controller = new AbortController();
const timeoutId = setTimeout(() => controller.abort(), 5000);
const response = await fetch(url, { signal: controller.signal });
clearTimeout(timeoutId);
```

**La dégradation gracieuse.** À aucun moment l'utilisateur ne se retrouve devant une page vide ou un message d'erreur brut : il obtient toujours une citation, et l'indicateur d'état lui signale simplement le passage en mode hors ligne.

---

## 🗂️ Contenu

| Fichier | Rôle |
|---|---|
| `index.html` | Application complète — structure, styles et logique dans un seul fichier |

---

## 🚀 Utilisation

```bash
git clone https://github.com/ThomasSonzogni/Generateur_citations_API.git
cd Generateur_citations_API
```

Ouvrir `index.html` dans un navigateur. Aucune installation, aucun serveur requis.

> 💡 Pour publier l'application en ligne : *Settings → Pages → Source : branche `main`, dossier racine*. Le site sera accessible à l'adresse `https://thomassonzogni.github.io/Generateur_citations_API/`.

---

## ⚠️ Limites connues

- **CORS.** Les API publiques de citations n'autorisent pas toujours les requêtes directes depuis un navigateur. Selon l'état de leurs serveurs, l'application peut basculer systématiquement sur les citations locales — ce qui est précisément le comportement prévu.
- **Base de secours réduite.** Cinq citations en dur : suffisant pour démontrer le principe, limité à l'usage.
- **Aucune persistance.** Les citations affichées ne sont ni mémorisées ni mises en favori.

---

## 🛠️ Stack technique

`HTML5` · `CSS3` (Flexbox, Grid, `backdrop-filter`) · `JavaScript ES6+` (`async`/`await`, Fetch API, `AbortController`) — sans aucune dépendance externe

---

## 🎯 Compétences travaillées

- Consommation d'API REST et traitement de réponses JSON
- Programmation asynchrone avec `async`/`await`
- Gestion des erreurs réseau et stratégie de repli
- Maîtrise du timeout de requête via `AbortController`
- Manipulation du DOM et gestion des états d'interface (chargement, erreur, succès)
- Mise en page responsive en CSS moderne

---

## 📬 Contact

**Thomas Sonzogni** — Data Analyst
📧 thomas.paul.sonzogni@gmail.com
🌐 [Site professionnel](https://thomassonzogni.github.io/thomas_sonzogni_github.io/index.html)
🐙 [GitHub](https://github.com/ThomasSonzogni)
