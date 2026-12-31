# Outils du mXlab

De petites applications web pour la communauté du mXlab : https://mxlab.github.io/outils/

Chaque outil est une page autonome, sans installation, sans compte et sans envoi de données.

| Outil | Dossier |
|---|---|
| Vignettes de rapports techniques | `rapports-techniques-vignettes/` |

## Ajouter un outil

1. Créer un dossier avec un fichier `index.html`.
2. Ajouter une image de 900 × 600 dans `img/`.
3. Copier le bloc `<li class="outil">` dans `index.html`, à la racine, et l'adapter.
4. Ajouter une ligne au tableau ci-dessus.

Un outil qui doit conserver des données ou gérer des comptes n'a pas sa place ici.

## Licence

Le code est distribué sous la licence GNU GPL v3 (voir [`LICENSE`](LICENSE)). Exceptions :

- le logo et l'identité visuelle du mXlab ne sont pas couverts par cette licence ;
- la police Arimo est sous licence SIL Open Font License (voir `polices/LICENSE-Arimo.txt`).
