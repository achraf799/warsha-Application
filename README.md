# Warsha (ورشة)

Prototype d'une application mobile qui met en relation des clients et des artisans en Algérie.

*Prototype of a mobile app connecting clients with craftspeople in Algeria. Built with Flutter and Firebase, with an Arabic interface.*

![Présentation de Warsha : l'écran d'accueil et le choix du compte](docs/apercu.png)

## L'idée

Un client cherche un artisan près de chez lui. Un artisan montre son travail et trouve des missions. Warsha veut les réunir dans une seule application, en arabe.

Ce dépôt contient la première étape : la découverte de l'application et l'inscription.

## Les écrans

- **Découverte** : écran d'accueil, puis quatre pages de présentation que l'on peut passer.
- **Choix du compte** : client ou artisan.
- **Inscription d'un client** : informations personnelles, lieu de résidence, mot de passe, code reçu par SMS.
- **Inscription d'un artisan** : informations personnelles, lieu de travail, mot de passe, métier.
- **Connexion** et mot de passe oublié.

Une barre de progression indique l'étape en cours.

## Où en est le projet

| Partie | État |
|---|---|
| Écrans et navigation | Présents |
| Création du compte client (Firebase Authentication) | Reliée, à finaliser : l'écran du mot de passe ne l'est pas encore |
| Compte artisan, connexion, mot de passe oublié, code SMS | Écrans seulement |
| Enregistrement des profils (Cloud Firestore) | Prévu, pas encore utilisé |
| Recherche d'artisans et demandes | À construire |

Le test fourni dans `test/` est celui du modèle Flutter : il reste à remplacer.

## Outils

Flutter, Dart, Firebase, GetX, `smooth_page_indicator` et `percent_indicator`. Polices Lalezar et Poppins.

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

## Auteur

Achraf Boudiaf, cofondateur de Warsha · [Portfolio](https://portfolio-ach-prod.vercel.app/fr) · [LinkedIn](https://www.linkedin.com/in/boudiaf-achraf-002352229/) · [Site de Warsha](https://warsha-dz.netlify.app/)
