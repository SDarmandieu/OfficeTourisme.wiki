# Techniques
- mobx pour les states ?
- sync de Dexie ?

# Orga & autres

query
$tree = City::with('games','games.files','games.files.imagetype','games.points','games.points.questions','games.points.questions.file','games.points.questions.file.imagetype','games.points.questions.answers','games.points.questions.answers.file','games.points.questions.answers.file.imagetype')->first()->toJson();
