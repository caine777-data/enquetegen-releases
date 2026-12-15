# EnquêteGen

Application de bureau qui génère, à partir du questionnaire type, les enquêtes LimeSurvey d'évaluation des formations. Elle produit un fichier `.lss` prêt à importer dans LimeSurvey, sans ressaisir les questions.

Ce dépôt sert uniquement à diffuser l'application. Le code source n'y est pas.

## Télécharger

| Système | Fichier |
|---|---|
| Windows | [EnqueteGen-Setup.exe](https://github.com/caine777-data/enquetegen-releases/releases/latest/download/EnqueteGen-Setup.exe) |
| macOS | [EnqueteGen.dmg](https://github.com/caine777-data/enquetegen-releases/releases/latest/download/EnqueteGen.dmg) |

Les versions précédentes et leurs notes sont dans l'onglet [Releases](https://github.com/caine777-data/enquetegen-releases/releases).

## Installer

L'application n'est pas signée par un certificat payant : l'avertissement du premier lancement est attendu.

- **Windows** : double-cliquez sur le fichier téléchargé. Si Windows affiche « Windows a protégé votre ordinateur », cliquez sur *Informations complémentaires*, puis sur *Exécuter quand même*.
- **macOS** : ouvrez le fichier `.dmg` et glissez EnquêteGen dans *Applications*. Au premier lancement, faites un clic droit sur l'application, puis choisissez *Ouvrir*.

## Mises à jour

Pour passer à une nouvelle version, téléchargez-la ici et installez-la par-dessus l'ancienne.

## Contenu du dépôt

- `etat.json` : état du service, lu par l'application au démarrage.
