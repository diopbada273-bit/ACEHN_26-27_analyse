# ACEHN_26-27_analyse

Projets pour le cours de Méthode et outils d'analyse

## Exercices CSV

1. Page Web : [Ex2a.html](https://diopbada273-bit.github.io/ACEHN_26-27_analyse/Ex2a.html)
2. Google Form pour l'enquête Artificial Inquiries : Ex2a – All the Things You Do
3. Formulaire intégré dans la page avec la fonction « Intégrer le code HTML »
4. GitHub Pages activé (Settings / Pages / branche main / root)
5. 3 réponses enregistrées (tâches T14, T11 et T07 de mon journal de bord)
6. CSV des réponses : [data/Ex2a.csv](data/Ex2a.csv)

## Exercices modélisation d'un objet

Diagramme des réponses au formulaire Ex2a – All the Things You Do.
Une réponse au formulaire correspond à une tâche. Un répondant peut décrire plusieurs tâches.

```mermaid
classDiagram
    class Repondant["Répondant"] {
        +String pseudo
    }
    class Tache["Tâche (une réponse)"] {
        +DateTime horodateur
        +String code
        +String description
        +Appreciation appreciation
        +Frequence frequence
        +Boolean repoussee
        +Statut statut
        +List~Caracteristique~ caracteristiques
        +Integer temps
        +Integer cout
    }
    class Appreciation {
        <<enumeration>>
        J’aime
        Neutre
        Je n’aime pas
    }
    class Frequence["Fréquence"] {
        <<enumeration>>
        Régulièrement
        Parfois
        Rarement
    }
    class Statut {
        <<enumeration>>
        Obligatoire
        Optionnelle
    }
    class Caracteristique["Caractéristique"] {
        <<enumeration>>
        Fondamentale dans mon domaine
        Nécessaire mais fastidieuse
        Signe d’expertise
    }
    Repondant "1" --> "*" Tache : réalise
    Tache --> Appreciation
    Tache --> Frequence
    Tache --> Statut
    Tache "1" --> "0..3" Caracteristique : a pour caractéristiques
```

Notes de modélisation :
- `temps` et `cout` sont des échelles de 1 à 5.
- `caracteristiques` vient des cases à cocher : plusieurs valeurs possibles dans une même cellule du CSV.
- `horodateur` est ajouté automatiquement par Google Forms.