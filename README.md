# Warsha (ورشة)

Prototype d'une application mobile qui met en relation des clients et des artisans en Algérie. Projet d'équipe.

*Prototype of a mobile app connecting clients with craftspeople in Algeria. A team project built with Flutter and Firebase, with an Arabic interface.*

![Présentation de Warsha : l'écran d'accueil et le choix du compte](docs/apercu.png)

## L'idée

Un client cherche un artisan près de chez lui. Un artisan montre son travail et trouve des missions. Warsha veut les réunir dans une seule application, en arabe.

La branche `main` contient la première étape : la découverte de l'application et l'inscription. Deux autres branches, pas encore fusionnées, vont plus loin.

## Les écrans

- **Découverte** : écran d'accueil, puis quatre pages de présentation que l'on peut passer.
- **Choix du compte** : client ou artisan.
- **Inscription d'un client** : informations personnelles, lieu de résidence, mot de passe, code reçu par SMS.
- **Inscription d'un artisan** : informations personnelles, lieu de travail, mot de passe, métier.
- **Connexion** et mot de passe oublié.

Une barre de progression indique l'étape en cours.

## Où en est le projet

| Partie | Branche `main` | Autres branches |
|---|---|---|
| Écrans et navigation | Présents | Réorganisés dans `test` |
| Inscription | Compte client créé avec Firebase, mot de passe pas encore relié ; écrans seulement pour l'artisan | Envoyée à un serveur, dans `test` |
| Connexion | Écran seulement | Reliée au serveur, dans `test` |
| Messagerie | Absente | Conversations avec Socket.IO, dans `test` |
| Profil | Absent | Écrans, dans `profileScreens` |
| Mot de passe oublié, code SMS | Écrans seulement | Écran du mot de passe seulement, dans `test` |
| Recherche d'artisans et demandes | À construire | À construire |

Le code du serveur utilisé par la branche `test` n'est pas dans ce dépôt.

Le test automatique du dossier `test/` est celui du modèle Flutter : il reste à remplacer.

## Outils

Flutter, Dart, Firebase, GetX, `smooth_page_indicator` et `percent_indicator`. La branche `test` ajoute Socket.IO. Polices Lalezar et Poppins.

## Lancer le projet

Il faut [Flutter](https://docs.flutter.dev/get-started/install) avec Dart 3, et un émulateur ou un téléphone Android (5.0 ou plus récent).

```bash
git clone https://github.com/achraf799/warsha-Application.git
cd warsha-Application
flutter pub get
flutter run
```

Pour utiliser votre propre projet Firebase, remplacez `android/app/google-services.json`. Sur iOS, il faut d'abord ajouter un fichier `GoogleService-Info.plist`.

## Où trouver quoi

```text
lib/main.dart                      démarrage et Firebase
lib/screens/WarshaIntro/           pages de présentation
lib/screens/Page02.dart            choix du compte
lib/screens/Authentification/      inscription client et artisan, connexion
```

## Équipe

Les branches `test` et `profileScreens` ont été écrites par deux coéquipiers, visibles dans l'[historique du projet](https://github.com/achraf799/warsha-Application/branches).

Achraf Boudiaf, cofondateur de Warsha · [Portfolio](https://portfolio-ach-prod.vercel.app/fr) · [LinkedIn](https://www.linkedin.com/in/boudiaf-achraf-002352229/) · [Site de Warsha](https://warsha-dz.netlify.app/)
