# Health360 Flutter Frontend

Application Flutter pour Health360.

## Configuration

### URL de l'API

Modifiez `lib/config/api_config.dart` pour pointer vers votre Gateway :

```dart
static const String baseUrl = 'http://10.0.2.2:8080'; // Émulateur Android
// ou
static const String baseUrl = 'http://<votre-ip>:8080'; // Appareil physique
```

### Dépendances

Les dépendances principales :
- `http` - Requêtes HTTP
- `shared_preferences` - Stockage local (JWT)
- `intl` - Formatage des dates

## Structure

```
lib/
 ├── config/
 │   └── api_config.dart       # Configuration API
 ├── models/                   # Modèles de données
 │   ├── user.dart
 │   ├── auth_response.dart
 │   ├── workout_session.dart
 │   └── food_entry.dart
 ├── services/                 # Services API
 │   ├── auth_service.dart
 │   ├── api_service.dart
 │   ├── training_service.dart
 │   └── nutrition_service.dart
 ├── pages/                    # Pages de l'application
 │   ├── login_page.dart
 │   ├── dashboard_page.dart
 │   ├── training_page.dart
 │   ├── nutrition_page.dart
 │   └── profile_page.dart
 └── main.dart                 # Point d'entrée
```

## Fonctionnalités

- ✅ Authentification (Login/Register)
- ✅ Dashboard avec statistiques
- ✅ Gestion des séances d'entraînement
- ✅ Journal alimentaire
- ✅ Profil utilisateur
- ✅ Stockage JWT sécurisé

## Démarrage

```bash
flutter pub get
flutter run
```
