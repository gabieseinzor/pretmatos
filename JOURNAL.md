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

| Problème | Ce que j'ai fait |
|----------|------------------|
| node:latest : la version change sans prévenir | j'ai mis `node:22-alpine` |
| COPY . . avant l'installation : tout est réinstallé à chaque changement | je copie d'abord package.json, j'installe, puis je copie le code |
| `npm install` : les versions peuvent changer | `npm ci` |
| outils de développement dans l'image | `--omit=dev` |
| mot de passe écrit dans l'image (`ENV DB_PASSWORD`) | supprimé |
| le conteneur tourne en root | `USER node` |
| `CMD npm start` | `CMD ["node", "src/server.js"]` |
| pas de `.dockerignore` | créé |

J'ai aussi ajouté `APP_VERSION` (la version de l'image) en m'appyant sur le support de cours et un des tp.
Test : `docker compose up -d --build` puis `curl http://localhost:3000/api/health` répond ok.