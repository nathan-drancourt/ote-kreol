# Oté ! Kréol

![Aperçu du projet ote-kreol](docs/banner.png)

Application web pour apprendre le créole réunionnais, en leçons courtes et ludiques.

## Contenu

Le projet tient dans un seul fichier, `index.html` (HTML, CSS et JavaScript), sans installation ni dépendance à construire. Il est publié sur https://ote-kreol.pages.dev (Cloudflare Pages, déploiement automatique depuis `main`).

## Lancer en local

Ouvrir `index.html` dans un navigateur.

## Fonctionnalités

- **Comptes simples** : pseudo et code à 4 chiffres. Chaque compte a sa propre progression, ses niveaux et ses badges. La progression est gardée dans le navigateur puis sauvegardée en ligne (Supabase, fonctions `ote_*` du schéma `ote`) : on la retrouve sur un autre appareil avec le même pseudo et code. Sans réseau, tout continue de marcher en local. Le code n'a que 4 chiffres : 5 essais, puis verrou de 15 minutes. Aucun moyen de retrouver un code oublié. L'export de la page Profil reste disponible comme copie de secours.
- **Niveaux sans fin** : dix niveaux fixes, puis un niveau toutes les 100 XP de plus que le précédent.
- **Parcours sans fin** : après le Gran Final, des chapitres de leçons de mots, de grammaire et de bilans sont générés sans limite, à partir du vocabulaire existant.
- **Entraînement** : révision intelligente, erreurs, écoute, défi chrono, Défi sans fin (paliers de plus en plus rapides) et exercices à l'infini.

Les libellés créoles ajoutés lors de ces évolutions (badges, titres de fin de défi) n'ont pas été relus par un locuteur.
