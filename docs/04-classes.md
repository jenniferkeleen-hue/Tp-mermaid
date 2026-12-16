# Modèle métier

## Question traitée et périmètre

Quels sont les objets métier et leurs liens ? L’API, le navigateur et la base de données sont volontairement absents. Ce n’est pas un schéma relationnel.

## Diagramme

```mermaid
classDiagram
    class Client {
        +String identifiant
        +String nom
        +String email
    }
    class Logement {
        +String identifiant
        +String nom
        +String commune
    }
    class Reservation {
        +String identifiant
        +Date dateArrivee
        +Date dateDepart
        +StatutReservation statut
        +int montantCentimes
        +confirmer()
        +refuser()
        +annuler()
        +expirer()
        +terminer()
    }
    class Paiement {
        +String identifiant
        +int montantCentimes
        +ResultatPaiement resultat
    }

    Client "1" --> "0..*" Reservation : effectue
    Logement "1" <-- "0..*" Reservation : concerne
    Reservation "1" --> "0..1" Paiement : possède
```

`StatutReservation` prend les six valeurs du [diagramme d’états](03-etats.md). `ResultatPaiement` vaut accepté ou refusé, et n’est pas encore connu tant que le prestataire n’a pas répondu.

## Lecture des multiplicités

| Association | Dans un sens | Dans l’autre |
| --- | --- | --- |
| Client – Reservation | Un client a zéro à plusieurs réservations. | Une réservation appartient à exactement un client. |
| Logement – Reservation | Un logement a zéro à plusieurs réservations. | Une réservation concerne exactement un logement. |
| Reservation – Paiement | Une réservation a zéro ou une tentative de paiement. | Une tentative appartient à exactement une réservation. |

## Préconditions des méthodes

 Méthode | Précondition | Effet |
| --- | --- | --- |
| `confirmer()` | Statut `EN_ATTENTE` et paiement accepté | `CONFIRMEE` |
| `refuser()` | Statut `EN_ATTENTE` et paiement refusé | `REFUSEE`, dates libérées |
| `annuler()` | Statut `EN_ATTENTE` et abandon par le client | `ANNULEE`, dates libérées |
| `expirer()` | Statut `EN_ATTENTE` et 15 minutes écoulées sans issue | `EXPIREE`, dates libérées |
| `terminer()` | Statut `CONFIRMEE` et séjour fini | `TERMINEE` |


## Justifications et limites

Statut de réservation, résultat de paiement, association et composition : à compléter.
