## Partie 1 : lancer la stack et les tests

Résultats des commandes dans `api/` :

npm ci : 0 vulnérabilité trouvée.
npm run lint : aucun résultat, donc aucune erreur.
npm run test:unit : les 2 fichiers de tests ont réussi (au premier lancement 8 + 9 tests, tous verts).
Tests d'intégration (base MySQL de Docker Compose, port 3307) : tout est vert.
Test Files 1 passed (1) : 1 fichier de test sur 1 a réussi.
Tests 4 passed (4) : 4 tests sur 4 ont réussi (au premier lancement).

## Règle oubliée (partie 1.3)

La règle « on ne peut pas rendre deux fois le même prêt » (409) n'était pas testée.
J'ai ajouté 3 tests unitaires sur verifierRetour (prêt non rendu, déjà rendu → 409, inexistant → 404)
et 1 test d'intégration avec MySQL (rendre deux fois le même prêt → 409).
Nouveaux résultats : 20 tests unitaires verts (8 + 12) et 5 tests d'intégration verts.

## Seuil de couverture (partie 2.1)

Seuil à 99 : npm run coverage échoue (couverture des lignes à 92,5 %).
Seuil remis à 70 : la commande passe (95 % après l'ajout des tests de verifierRetour).

## Protection de main (partie 2.3)

PR #2 « test: casse volontairement un test » : le job « Lint et tests unitaires » échoue
(`expected 200 to be 201` dans tests/unit/app.test.js), le job d'intégration est ignoré,
le bouton Merge est bloqué. PR fermée sans fusion.

Pendant cette étape j'ai dû refaire mon workflow à cause d'erreurs dans mon fichier ci.yml
(un job qui dépendait d'un job inconnu, les mots de passe et le port de MySQL pas cohérents, etc.), ça m'a pris beaucoup de temps.
Je l'ai corrigé grâce aux détails des erreurs sur github au moment de l'exécution de la ci avec la PR #3 : les deux jobs sont verts.

## Dockerfile (partie 3.1)

| Problème                                                                | Ce que j'ai fait                                                 |
| ----------------------------------------------------------------------- | ---------------------------------------------------------------- |
| node:latest : la version change sans prévenir                           | j'ai mis `node:22-alpine`                                        |
| COPY . . avant l'installation : tout est réinstallé à chaque changement | je copie d'abord package.json, j'installe, puis je copie le code |
| `npm install` : les versions peuvent changer                            | `npm ci`                                                         |
| outils de développement dans l'image                                    | `--omit=dev`                                                     |
| mot de passe écrit dans l'image (`ENV DB_PASSWORD`)                     | supprimé                                                         |
| le conteneur tourne en root                                             | `USER node`                                                      |
| `CMD npm start`                                                         | `CMD ["node", "src/server.js"]`                                  |
| pas de `.dockerignore`                                                  | créé                                                             |

J'ai aussi ajouté `APP_VERSION` (la version de l'image) en m'appyant sur le support de cours et un des tp.
Test : `docker compose up -d --build` puis `curl http://localhost:3000/api/health` répond ok.

Le seuil est dans api/vitest.config.js (PR #9) : la CI lance npm run coverage, donc elle échoue si la couverture passe sous 70 %.

## Problème de sécurité hors du code (partie 3.2)

Avec git ls-files, j'ai vu que le fichier .env était suivi par Git, donc publié sur mon dépôt public, avec le mot de passe de la base de données. Le README contenait aussi ce mot de passe.

Ce que j'ai fait (PR #8) :

- git rm --cached .env : le fichier sort de Git mais reste sur mon poste
- .env ajouté au .gitignore pour qu'il ne revienne pas
- .env.example ajouté, avec les noms des variables et aucune valeur
- mot de passe retiré du README

Pourquoi ça ne suffit pas : .env n'est plus dans la dernière version, mais il reste dans l'historique de Git. N'importe qui peut ouvrir un ancien commit et lire le mot de passe. Il faut donc considérer ce mot de passe comme public et le **changer**. C'est ce que j'ai fait : nouveaux mots de passe, base recréée avec docker compose down -v, et les 5 tests d'intégration repassent. Réécrire l'historique serait possible, mais main est protégée et refuse le force-push.

## Livraison de l'image (partie 3.3)

J'ai créé .github/workflows/livraison.yml (PR #10). Il se lance quand on pousse un tag v\* et il a un seul job image qui fait, dans l'ordre : calcul des tags, build sans push, scan Trivy, connexion à GHCR, push de l'image ghcr.io/gabieseinzor/pretmatos-api. La version est envoyée au Dockerfile avec build-args: APP_VERSION. Seul ce job a packages: write.

## Dependabot et tag v1.0.0 (partie 3.4)

J'ai ajouté .github/dependabot.yml (PR #11) pour npm (/api), docker (/api) et github-actions (/). Dependabot a tout de suite ouvert 6 PR de mise à jour (#12 à #17).
Je ne les ai pas fusionnées : la mise à jour de Node 22 vers 26 ferait différer l'image et la CI, et les actions mises à jour sont celles de livraison.yml, que ces PR ne testent pas.

J'ai poussé le tag v1.0.0 depuis main. Résultat du run « Livraison » : ………… (vert / rouge, à compléter).
Le package pretmatos-api est ………… (public / à rendre public).
