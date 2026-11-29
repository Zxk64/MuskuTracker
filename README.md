# MuskuTracker

Petite application Java pour noter mes séances de musculation.

Je l'ai commencée pour arrêter de noter mes entraînements dans mes notes de téléphone, et aussi pour pratiquer Java et SQL en dehors de l'école. Pour l'instant ça marche dans la console.

## Ce que ça fait

- Commencer une séance (on peut ajouter une petite note)
- Ajouter des séries : l'exercice, le nombre de reps et le poids
- Terminer la séance
- Voir la liste des séances passées
- Voir le détail d'une séance
- Supprimer une séance

## Exemple

```
1. Démarrer une séance
2. Ajouter une série à la séance en cours
3. Terminer la séance en cours
4. Voir l'historique
5. Voir le détail d'une séance
6. Supprimer une séance
7. Quitter
Choisir une option : 1
Ajouter une note a la seance : Push day
```

## Technologies

- Java 21
- SQLite (avec JDBC)
- Maven

## Organisation du code

```
model/    les classes Exercice, Seance et Serie
dao/      tout ce qui touche à la base de données
service/  les vérifications (reps, poids, date...)
ui/       le menu dans la console
```

## Lancer le projet

Il faut avoir Java 21 et Maven (ou juste IntelliJ).

```
git clone https://github.com/Zxk64/MuskuTracker.git
```

Ouvrir le projet dans IntelliJ, puis lancer `Main`. La base de données `muskutracker.db` se crée toute seule au premier lancement.

## Prochaines étapes

- Récupérer la liste des exercices avec l'API wger
- Faire une vraie interface avec JavaFX
- Ajouter des stats pour voir la progression
- Écrire des tests

## Auteur

Zakaria Benmerabet, étudiant en informatique au Collège de Bois-de-Boulogne (Montréal).
