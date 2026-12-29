# MonIA — Assistant personnel intelligent

**MonIA** est une application web statique (PC & iOS/Android, installable sur l'écran d'accueil) inspirée de [OpenJarvis](https://github.com/open-jarvis/OpenJarvis) : *une IA personnelle, sur tes appareils*, sans serveur à héberger.

Le nom est **personnalisable** : bouton **Personnaliser (⚙)** → *Nom de ton IA*. Le titre, le menu, la voix (« Parler à *ton nom* ») et l'hologramme s'adaptent instantanément.

## Une âme humaine & 24 compétences

- **Barre de compétences** visible en haut de l'écran : Discussion, Assistant, Code, Débogage, Revue de code, Rédaction, Résumé, Professeur, Expliquer simplement, Traducteur, Recherche, Idées, Planification, Productivité, Débat, Philosophie, Bien-être, Cuisine, Voyage, Apprentissage, Finance, Messages, Sport, Histoires. Un clic sur une puce active le mode correspondant (également dans le menu → *Compétence*).
- **« Une âme humaine »** (activée par défaut dans *Personnaliser*) : l'assistant parle comme une personne, tutuie, réagit avec empathie et humour, pose des questions pour prolonger la conversation, sans jamais se présenter comme un robot.
- **Tempérament** au choix : Chaleureuse & à l'écoute, Amie spontanée, Majordome élégant, Coach bienveillant, Âme calme & profonde, Spirituelle & légère, Claire & posée, ou Libre (définis ses traits toi-même). Un curseur **Chaleur / présence** règle le ton.
- **Mémoire personnelle** : retient automatiquement ton prénom, ta ville, tes goûts et ton activité si tu le souhaites, modifiable et effaçable dans *Personnaliser*.

## Fonctionnalités

- **Réponses rapides** : salutations, heure/date, calculs, météo, localisation et identité sont calculés localement sans attendre de modèle. Le streaming affiche les réponses mot à mot dès le premier jeton.
- **Recherche autonome** : l'assistant décide seul quand vérifier un fait, interroge Wikipédia (FR/EN) et DuckDuckGo en parallèle, met en cache les résultats 15 min et affiche les sources cliquables sous la réponse.
- **Chaîne de secours** : réponses instantanées → Groq (si clé fournie) → service de dialogue gratuit sans clé (streaming, aucune inscription) → modèle local (optionnel) → synthèse des sources vérifiées. Aucune clé n'est nécessaire pour discuter ; une réponse est toujours fournie, même hors ligne.
- **Vocal « Parler à {nom} »** : écoute continue avec reconnaissance de la parole, transcription en direct, réponse parlée (synthèse vocale), orbé animé, réécoute et repli « Écrire à la place » si le micro est refusé.
- **Caméra hologramme** (`holo.html`) : suivi des mains, gestes, zoom/rotation, import de modèles 3D OBJ/STL/GLB.
- **Mobile fiable** : aucun préchargement bloquant, pas de téléchargement de modèle lourd par défaut sur téléphone, timeouts courts, historique allégé, interfaces tactiles et `safe-area` iOS.
- **Confidentialité** : tous les réglages et conversations restent dans `localStorage` du navigateur. La clé Groq éventuelle n'est jamais écrite dans le code du site.

## Hébergement GitHub Pages

Le dossier ne contient que des fichiers statiques avec des chemins relatifs (`index.html`, `holo.html`, `icone.png`) : il fonctionne directement sur `https://<pseudo>.github.io/<depot>/` et depuis n'importe quel sous-dossier.

1. Déposer les fichiers à la racine du dépôt GitHub.
2. **Settings → Pages → Build and deployment → Source : GitHub Actions**.
3. Le workflow `.github/workflows/deploy.yml` publie automatiquement le site à chaque push sur `main` (ou `master`).
4. `.nojekyll` désactive Jekyll pour que `.github` et les fichiers cachés soient servis sans transformation.

Pour un test local : ouvrir `index.html` directement ou servir le dossier avec n'importe quel serveur statique.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `index.html` | Interface, réglages, recherche autonome, moteurs de réponse, vocal |
| `holo.html` | Hologramme caméra / gestes / modèles 3D |
| `icone.png` | Icône du site et de l'app iOS |
| `.github/workflows/deploy.yml` | Publication automatique sur GitHub Pages |
| `.nojekyll` | Compatibilité GitHub Pages |
