# Vérifications, cohérence et revue

## Questions de découverte

Ce diagramme est un exemple de syntaxe, pas la solution du parcours de réservation.

```mermaid
flowchart TD
    A["Lire la demande"] --> B{"Demande complete ?"}
    B -->|Oui| C["Examiner la demande"]
    B -->|Non| D["Demander les dates manquantes"]
    C -->|Oui| E["Verifier le logement"]
```

1. Identifiant et libellé : L’identifiant (A) sert à relier les cases entre elles dans le code. Le libellé (Lire la demande) est le texte affiché sur le schéma.
2. Source et capture : Le texte Mermaid se suit facilement dans Git (git diff), se modifie sans refaire l’image et s’affiche sur plusieurs outils. Une capture d’écran fige seulement une image à un instant donné.
3. Erreur syntaxique et erreur métier : Une erreur syntaxique casse la lecture ou l’affichage du code (ex. : `}` oublié sur`{`"Dates valides ?"). Une erreur métier s’affiche bien mais contredit la règle (ex. : confirmer une réservation quand le paiement est refusé).

## Diagnostics et corrections

Pour chaque extrait A, B et C : code initial, diagnostic, correction et justification.

## Scénarios de vérification

Au moins huit lignes ; préciser qu’il ne s’agit pas de résultats de tests exécutés.


| ID | Règle | Précondition et entrée ou événement | Résultat observable attendu | Diagramme |
| --- | --- | --- | --- | --- |
| T01 | R01 | Arrivée et départ le 10/03/2027 | Message de correction ; aucune réservation ni paiement | Parcours, séquence |
| T02 | R01 | Arrivée le 15/03/2027, départ le 10/03/2027 | Message de correction ; aucune réservation ni paiement | Parcours, séquence |
| T03 | R02 | Dates valides, logement indisponible | Demande refusée ; aucune réservation ni paiement | Parcours, séquence |
| T04 | R03 | Du 10/03/2027 au 15/03/2027, logement disponible | Une réservation `EN_ATTENTE` ; dates bloquées avant la demande de paiement | Séquence, états |
| T05 | R04 | Réservation `EN_ATTENTE`, paiement accepté | Statut enregistré `CONFIRMEE`, puis confirmation affichée ; dates toujours bloquées | Parcours, séquence, états |
| T06 | R05 | Réservation `EN_ATTENTE`, paiement refusé | Statut `REFUSEE`, dates libérées, refus affiché | Parcours, séquence, états |
| T07 | R06 | Réservation `EN_ATTENTE`, abandon du client | Statut `ANNULEE`, dates libérées | États |
| T08 | R07 | Réservation `EN_ATTENTE`, 15 minutes simulées sans issue | Statut `EXPIREE`, dates libérées | États |
| T09 | R08 | Réservation `CONFIRMEE`, fin du séjour | Statut `TERMINEE` | États |
| T10 | R08 (transition interdite) | Réservation `EXPIREE`, événement « paiement accepté » injecté | Action refusée ; statut toujours `EXPIREE` | États, classes |
| T11 | R06 (transition interdite) | Réservation `CONFIRMEE`, tentative d’annulation | Action refusée ; statut toujours `CONFIRMEE` | États, classes |
| T12 | R04, R09 | Réservation ayant déjà une tentative, seconde tentative demandée | Aucune seconde tentative créée | Classes |
| T13 | R09 | Un client crée deux réservations | Chacune a un seul client et un seul logement ; le client en possède deux | Classes |
| T14 | R10 | Parcours complet, échanges observés | Le navigateur ne communique qu’avec le client et l’API | Séquence |

T10 vérifie la protection contre une transition interdite. La gestion métier d’une réponse tardive reste hors périmètre.



## Traçabilité

| Règle | Emplacement et couverture | Scénario |
| --- | --- | --- |
| R01 | Parcours et séquence : contrôle des dates et correction | T01, T02 |
| R02 | Parcours et séquence : branche indisponible | T03 |
| R03 | Parcours, séquence (`creerSiDisponible`), états (création). L’atomicité est expliquée, pas prouvée. | T04 |
| R04 | Parcours, séquence, états ; « une seule tentative » dans les classes | T05, T12 |
| R05 | Parcours, séquence, états. La nouvelle réservation est expliquée dans les états. | T06 |
| R06 | États (abandon) ; préconditions dans les classes | T07, T11 |
| R07 | États ; précondition de `expirer()` dans les classes | T08 |
| R08 | États ; précondition de `terminer()` dans les classes | T09, T10 |
| R09 | Classes : associations et multiplicités | T12, T13 |
| R10 | Séquence : participants et sens des messages | T14 |


## Revue

Auto-revue (si aucun binôme). Aide de l’IA (Claude par exemple) pour identifier l’ambiguïté.

- **Emplacement :** `docs/03-etats.md`, transition « 15 minutes sans issue ».
- **Observation :** R07 ne dit pas clairement ce qui se passe si la réponse de paiement arrive exactement à 15 minutes.
- **Raison :** un testeur ne saurait pas s’il doit attendre `CONFIRMEE` ou `EXPIREE`.
- **Proposition :** considérer la réservation comme expirée dès que 15 minutes sont écoulées.
- **Décision :** retenue, comme hypothèse, car elle donne un résultat unique et testable.
- **Nouvelle vérification :** transitions relues ; depuis `EXPIREE`, aucune transition ne mène à `CONFIRMEE`.

## Aides utilisées

IA (Claude, Anthropic) : rédaction des diagrammes, des explications, des corrections, des scénarios et de la matrice à partir du sujet et des fichiers de départ.

