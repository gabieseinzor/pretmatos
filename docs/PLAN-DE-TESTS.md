| Route ou règle                    | Test unitaire ? | Test d'intégration ? | Commentaire                                      |
| --------------------------------- | --------------- | -------------------- | ------------------------------------------------ |
| GET /api/health                   | oui             | non                  | répond ok avec la version                        |
| GET /api/materiels                | oui             |  oui                  | liste le matériel et dit s'il est disponible     |
| POST /api/prets                   | oui             | oui                  | prête un matériel, il devient indisponible       |
| Emprunteur vide → 400             | oui             | non                  | règle de validation, l'unitaire suffit           |
| Matériel déjà prêté → 409         | oui             |  oui                  | on ne peut pas prêter deux fois le même matériel |
| Matériel inexistant → 404         | oui             | non                  | pas testé avec la vraie base                     |
| PUT /api/prets/:id/retour         | oui             |  oui                  | le matériel redevient disponible                 |
| Retour d'un prêt inexistant → 404 | oui             | non                  | testé seulement sans base                        |
| Prêt déjà rendu → 409             | oui             | oui                  | la règle oubliée, ajouté en 1.3             |
