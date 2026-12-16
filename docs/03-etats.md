# Cycle de vie d’une réservation

## Objet suivi et périmètre

Le diagramme suit **une seule réservation**, à partir de sa création. Les six états sont `EN_ATTENTE`, `CONFIRMEE`, `REFUSEE`, `ANNULEE`, `EXPIREE` et `TERMINEE`.

## Diagramme

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE: réservation créée
    EN_ATTENTE --> CONFIRMEE: paiement accepté
    EN_ATTENTE --> REFUSEE: paiement refusé
    EN_ATTENTE --> ANNULEE: abandon du client
    EN_ATTENTE --> EXPIREE: 15 minutes sans issue
    CONFIRMEE --> TERMINEE: fin du séjour
    REFUSEE --> [*]
    ANNULEE --> [*]
    EXPIREE --> [*]
    TERMINEE --> [*]
```

## Blocage et libération des dates

| État | Dates du logement | Moment du changement |
| --- | --- | --- |
| `EN_ATTENTE` | Bloquées provisoirement | À la création |
| `CONFIRMEE` | Toujours bloquées | Au paiement accepté |
| `REFUSEE` | Libérées | Au refus |
| `ANNULEE` | Libérées | À l’abandon |
| `EXPIREE` | Libérées | Au bout de 15 minutes sans issue |
| `TERMINEE` | Séjour passé, blocage sans objet | À la fin du séjour |

Le contrat ne dit rien du blocage après le séjour : « sans objet » est une interprétation. Un état final ne signifie pas que les données sont effacées.


## Réponses aux questions

**Pourquoi « Vérifier les dates » n’est-il pas un état ?** C’est une activité réalisée avant que la réservation existe. Un état décrit la situation d’une réservation déjà créée.

**Peut-on représenter une demande invalide par une réservation `REFUSEE` ?** Non. R01 interdit de créer une réservation dans ce cas, et `REFUSEE` signifie que le paiement a été refusé (R05).

**Que se passe-t-il si le client réessaie après un refus ?** Une nouvelle réservation est créée, après un nouveau contrôle des dates et de la disponibilité. L’ancienne reste `REFUSEE`.

## Vérification

Règles couvertes et environnement de rendu : R03 à R08. Aucune transition ne sort de `REFUSEE`, `ANNULEE`, `EXPIREE` ou `TERMINEE` vers un autre état.
