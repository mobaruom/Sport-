# Mon Coach Sport

Application sportive mobile-first, installable comme une PWA.

## Fonctionnalités
- Création d'un programme sur 8 semaines selon l'objectif, le niveau, le lieu, la fréquence et la durée des séances.
- Séances guidées avec échauffement, séries, temps de repos et minuteur avec pause/reprise.
- Compteur de pompes avec mode caméra (MediaPipe, connexion internet nécessaire au premier chargement) ou comptage tactile.
- Historique des séances exportable en CSV, effaçable sans supprimer le total ni le record de pompes.
- Sauvegarde locale dans le navigateur : les données restent sur l'appareil.

## Lancer l'application
Ouvre le site GitHub Pages du dépôt dans Safari ou Chrome. Pour l'installer sur iPhone, utilise **Partager → Sur l'écran d'accueil**.

## Hors connexion
Le service worker met en cache l'application et ses icônes après le premier chargement. Le compteur caméra dépend de ressources externes et peut nécessiter internet.

## Confidentialité
Les réglages, records et séances sont enregistrés dans le stockage local du navigateur. La caméra est utilisée uniquement après action explicite et le flux vidéo n'est pas envoyé par le code de l'application.

## Développement
Application statique en HTML, CSS et JavaScript, sans étape de compilation.
