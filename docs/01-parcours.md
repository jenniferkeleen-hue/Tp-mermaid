# Parcours de réservation

## Question traitée et périmètre

Par quelles décisions passe un client entre sa demande et le résultat ? Cette vue couvre uniquement le parcours interactif avec résultat de paiement immédiat. L’abandon et l’expiration sont traités dans le [diagramme d’états](03-etats.md).

## Diagramme

```mermaid
flowchart TD
    A["Choisir un logement et des dates"] --> B{"Depart > arrivee ?"}
    B -->|Non| C["Afficher message de correction"]
    C --> A
    B -->|Oui| D["Verifier la disponibilite"]
    D --> E{"Logement disponible ?"}
    E -->|Non| F["Refuser la demande sans paiement"]
    E -->|Oui| G["Creer reservation EN_ATTENTE et bloquer dates"]
    G --> H["Tenter le paiement"]
    H --> I{"Paiement accepte ?"}
    I -->|Oui| J["Passer en CONFIRMEE et afficher confirmation"]
    I -->|Non| K["Passer en REFUSEE et liberer les dates"]
```
## Lecture et justification

La confirmation n’est accessible que par la sortie « Oui » de la décision de paiement.
Avant cette réponse, la réservation reste `EN_ATTENTE` : les dates sont bloquées, sans être confirmées.
La disponibilité et la création sont dessinées en deux étapes pour la lecture, mais forment une seule opération métier, `creerSiDisponible` (R03).
Des dates invalides ou un logement indisponible ne créent ni réservation ni paiement (R01, R02).
Un refus libère les dates, et un nouvel essai exige une nouvelle réservation (R05).
Règles couvertes : R01 à R05, R04 pour le cas d’acceptation.


## Vérification

Règles couvertes, chemins relus et environnement de rendu : dates invalides, dates indisponibles, paiement accepté, paiement refusé. Aucun chemin ne mène du refus à la confirmation.
