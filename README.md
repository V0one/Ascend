# Ascend – le code de la salle

Application mobile de musculation pour débutants.

## Stack
React Native + Expo (Expo Router) · Supabase (Auth, PostgreSQL + RLS) · react-native-gifted-charts · AsyncStorage

## Démarrer
```bash
npm install
cp .env.example .env.local   # puis remplir les valeurs Supabase
npx expo start               # scanner le QR code avec l'app Expo Go
```

## Secrets
Les clés vont dans `.env.local` (ignoré par git). Seule la clé publique (anon / publishable) a sa place dans l'app, jamais la clé `service_role`.
