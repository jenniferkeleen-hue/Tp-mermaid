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

- Le **client** choisit le logement et les dates, et reçoit le résultat.
- Le **navigateur** transmet la demande et affiche la réponse. Il n’accède ni au stockage ni au prestataire.
- L’**API** contrôle les dates et orchestre les opérations.
- Le **stockage** conserve les données et exécute `creerSiDisponible` de façon atomique (service abstrait).
- Le **paiement** accepte ou refuse, sans modifier lui-même la réservation.

L’état est enregistré avant d’être communiqué, pour ne pas annoncer une confirmation qui n’existe pas. Le flowchart montre les décisions du parcours ; la séquence montre les messages entre composants et leur ordre.

## Vérification

Règles couvertes, messages relus et environnement de rendu : R01 à R05 et R10. Aucune flèche entre le navigateur et le stockage ou le paiement. Aucune demande de paiement sur les branches « dates invalides » et « indisponible ».

