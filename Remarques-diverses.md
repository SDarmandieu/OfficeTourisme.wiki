# Techniques
- mobx pour les states ?
- sync de Dexie ?

# Misc

query
$tree = City::with('games','games.files','games.files.imagetype','games.points','games.points.questions','games.points.questions.file','games.points.questions.file.imagetype','games.points.questions.answers','games.points.questions.answers.file','games.points.questions.answers.file.imagetype')->first()->toJson();

# Liste possible des pages (pour React Router)
- accueil
- page d'une ville (accueil des jeux)
- map
- mon compte
- tutoriel
- données personnelles
- contacts

# Liste possible des composants
- navbar
- footer
- card d'une ville
- card d'un jeu
- map
- modals
- card d'un jeu pour la page contact (ou réutiliser et adapter la card existante)