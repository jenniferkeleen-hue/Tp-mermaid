# Échanges entre composants

## Question traitée et périmètre

Qui fait quoi, et dans quel ordre ? La réponse de paiement est supposée immédiate. L’abandon et l’expiration ne sont pas représentés ici.


## Diagramme

```mermaid
sequenceDiagram
    actor Client
    participant Navigateur
    participant API as API réservation
    participant Stockage
    participant Paiement

    Client->>Navigateur: choisit logement et dates
    Navigateur->>API: demande de réservation
    API->>API: contrôle départ après arrivée

    alt dates invalides
        API-->>Navigateur: correction demandée
        Navigateur-->>Client: affiche le message de correction
    else dates valides
        API->>Stockage: creerSiDisponible(logement, dates)
        alt logement indisponible
            Stockage-->>API: indisponible, rien créé
            API-->>Navigateur: demande refusée
            Navigateur-->>Client: affiche l’indisponibilité
        else logement disponible
            Stockage-->>API: réservation EN_ATTENTE, dates bloquées
            API->>Paiement: demande de paiement (montantCentimes)
            alt paiement accepté
                Paiement-->>API: accepté
                API->>Stockage: enregistre paiement accepté et CONFIRMEE
                Stockage-->>API: état enregistré
                API-->>Navigateur: réservation confirmée
                Navigateur-->>Client: affiche la confirmation
            else paiement refusé
                Paiement-->>API: refusé
                API->>Stockage: enregistre REFUSEE et libère les dates
                Stockage-->>API: état enregistré, dates libérées
                API-->>Navigateur: paiement refusé
                Navigateur-->>Client: affiche le refus
            end
        end
    end
```


## Responsabilités et justification

Expliquer les cinq participants, les alternatives et l’ordre de persistance.

## Vérification

Règles couvertes, messages relus et environnement de rendu : à compléter.
