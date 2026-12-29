# Journal des modifications

Tenu sur ordre de Joana (27 décembre 2026). Chaque modification et chaque suppression y est inscrite au moment où elle est faite, dans l'ordre. Chaque entrée dit trois choses :

* ce qui a été modifié ou supprimé ;
* pourquoi ;
* ce qui l'a remplacé, avec l'ancienne valeur.

Les modifications d'avant le 29 décembre 2026 n'y sont pas : elles sont dans l'historique git.

---

### 29 décembre 2026 — le formulaire de contact et l'inscription à la newsletter (`assets/js/main.js`, `assets/css/main.css`)

**Pourquoi :** FormSubmit, le service qui transmet les messages des formulaires, était en panne : son serveur ne répondait plus (erreur Cloudflare 521). Le visiteur qui envoyait un message arrivait sur la page d'erreur de FormSubmit, et son message était perdu. Joana l'a constaté sur son téléphone le 29 décembre.

**Modifié : l'envoi des deux formulaires (`assets/js/main.js`, à la fin de `init`).** Cela concerne le formulaire de contact et l'inscription à la newsletter, dans la colonne du blog.

* Avant : un envoi classique. Le navigateur quittait la page pour `https://formsubmit.co/<adresse>`, puis FormSubmit renvoyait vers `_next` : la page de remerciement, ou la page du blog avec `?subscribed=1`. En cas de panne, le visiteur restait sur la page d'erreur.
* Maintenant, le message part en arrière-plan, par `https://formsubmit.co/ajax/<adresse>`, avec les mêmes champs. Trois cas :
  * envoi réussi : le visiteur arrive sur la même page qu'avant (`_next`) ;
  * FormSubmit ne répond pas (panne, coupure, plus de quinze secondes) : le visiteur reste sur la page, sans rien perdre de ce qu'il a écrit. Il voit un message et un bouton « Envoyer par e-mail », qui ouvre son application d'e-mail avec le message déjà écrit pour notre adresse ;
  * FormSubmit répond mais refuse (un formulaire encore à activer) : le formulaire repart par l'envoi classique, comme avant.
* Sans JavaScript, les formulaires partent comme avant.

**Ajouté :** le style de ce message, `.form__fallback` (et sa variante dans la newsletter, `.nl .form__fallback`), dans `assets/css/main.css`, après `.form__note`. Rien n'a été retiré. Aucun article du blog n'a été touché.
