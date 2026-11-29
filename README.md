# MuskuTracker

*[Version française plus bas](#version-française)*

A small Java app to log my gym sessions.

I started it because I was tired of writing my workouts in my phone notes, and also to practice Java and SQL outside of school. For now it runs in the console.

## What it does

- Start a session (you can add a short note)
- Add sets: the exercise, the number of reps and the weight
- End the session
- See the list of past sessions
- See the details of a session
- Delete a session

## Example

The app is in French for now.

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

## Tech

- Java 21
- SQLite (with JDBC)
- Maven

## How the code is organized

```
model/    the Exercice, Seance and Serie classes
dao/      everything that talks to the database
service/  the checks (reps, weight, date...)
ui/       the console menu
```

## Running the project

You need Java 21 and Maven (or just IntelliJ).

```
git clone https://github.com/Zxk64/MuskuTracker.git
```

Open the project in IntelliJ and run `Main`. The `muskutracker.db` database is created on the first run.

## Next steps

- Get the exercise list from the wger API
- Build a real interface with JavaFX
- Add stats to see my progress
- Write tests

## Author

Zakaria Benmerabet, computer science student at Collège de Bois-de-Boulogne (Montreal).

---

## Version française

Petite application Java pour noter mes séances de musculation.

Je l'ai commencée pour arrêter de noter mes entraînements dans mes notes de téléphone, et aussi pour pratiquer Java et SQL en dehors de l'école. Pour l'instant ça marche dans la console.

### Ce que ça fait

- Commencer une séance (on peut ajouter une petite note)
- Ajouter des séries : l'exercice, le nombre de reps et le poids
- Terminer la séance
- Voir la liste des séances passées
- Voir le détail d'une séance
- Supprimer une séance

### Technologies

- Java 21
- SQLite (avec JDBC)
- Maven

### Organisation du code

```
model/    les classes Exercice, Seance et Serie
dao/      tout ce qui touche à la base de données
service/  les vérifications (reps, poids, date...)
ui/       le menu dans la console
```

### Lancer le projet

Il faut avoir Java 21 et Maven (ou juste IntelliJ).

```
git clone https://github.com/Zxk64/MuskuTracker.git
```

Ouvrir le projet dans IntelliJ, puis lancer `Main`. La base de données `muskutracker.db` se crée toute seule au premier lancement.

### Prochaines étapes

- Récupérer la liste des exercices avec l'API wger
- Faire une vraie interface avec JavaFX
- Ajouter des stats pour voir la progression
- Écrire des tests

### Auteur

Zakaria Benmerabet, étudiant en informatique au Collège de Bois-de-Boulogne (Montréal).
