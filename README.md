# Encyclopedie

*Support du cursus « Concepteur Développeur d'Applications, spécialité iOS ». Code écrit par moi.*

App iOS de découverte culturelle. Elle réunit deux sources : une sélection des 7 merveilles du monde et une recherche d'articles sur Wikipédia.

## Fonctionnalités

- Liste des 7 merveilles du monde avec photo et fiche détaillée
- Recherche d'articles sur l'API de Wikipédia en français
- Lecture du détail d'un article trouvé

## Stack

- SwiftUI
- Architecture MVVM : `Model`, `ViewModel`, `View`
- `URLSession` avec `async/await`
- `JSONDecoder` avec la clé `convertFromSnakeCase`
- Deux appels API : recherche (`generator=search`) et détail (`prop=extracts`)

## Lancer le projet

1. Ouvre `Encyclopedie.xcodeproj` dans Xcode.
2. Choisis le schéma `Encyclopedie`.
3. Lance sur un simulateur iPhone.

La recherche demande une connexion Internet. L'API Wikipédia est publique, il n'y a pas de clé à configurer.

## Auteure

Julie Collazos
