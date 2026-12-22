# Motamii Account

Portail central de gestion des comptes Motamii et de l'espace famille.

## Mission

Motamii Account est l'endroit où chaque utilisateur consulte et gère son compte Motamii, ses paramètres de confidentialité et de sécurité, ainsi que les membres et autorisations de son espace famille.

Le dépôt doit s'appuyer sur le socle d'identité partagé existant dans Motamii Studio et le projet Supabase central. Il ne doit pas créer un second système d'authentification.

## Principes d'architecture

1. **Identité unique** : l'identifiant canonique est `auth.users.id` dans le projet Supabase central.
2. **Profil commun** : réutiliser `public.motamii_profiles` (profil, pseudonyme, avatar, langue et code de partage).
3. **Séparation des données** : chaque plateforme conserve ses données métier dans son propre espace. Motamii Account centralise les paramètres de compte et les relations familiales.
4. **Sécurité côté serveur** : les droits familiaux et les autorisations sont vérifiés par RLS et/ou fonctions SQL sécurisées. Ne jamais faire confiance aux rôles envoyés par le navigateur.
5. **Compatibilité progressive** : ne pas supprimer ni migrer automatiquement les comptes ou fichiers existants de Motamii Files, Studio ou World.
6. **Protection des mineurs** : les paramètres et consentements parentaux doivent être explicites, vérifiables et adaptés à l'âge. Ne pas exposer les données d'un enfant à un autre membre sans autorisation appropriée.

## Sections du portail

### Mon compte
- Informations du profil : pseudonyme, avatar et langue.
- Adresse e-mail et méthodes de connexion (via Supabase Auth).
- Changement et récupération du mot de passe.
- Sessions et déconnexion.
- Confidentialité, demandes d'export et de suppression, avec confirmation adaptée.
- Préférences communes Motamii.

### Espace famille
- Créer ou rejoindre un espace familial par invitation sécurisée.
- Gérer les responsables parentaux et les membres.
- Associer les comptes des enfants avec un processus de vérification approprié.
- Consulter et gérer les autorisations parentales.
- Définir les permissions par membre et par plateforme.
- Quitter un espace ou transférer sa responsabilité selon des règles contrôlées.

### Mes plateformes
- Afficher les plateformes Motamii associées au compte.
- Expliquer quelles données restent propres à chaque plateforme.
- Gérer les autorisations partagées sans centraliser les données métier.

## Socle existant à réutiliser

Le dépôt Motamii Studio contient déjà :
- `src/lib/account.js` : inscription, connexion, récupération du compte, lecture/mise à jour du profil et déconnexion.
- `supabase/migrations/20261217104500_motamii_shared_accounts.sql` : table `motamii_profiles`, création automatique et politiques RLS.

Motamii World contient notamment `motamii_safety_profiles` et des champs de consentement parental. Ces éléments doivent être audités avant de définir le schéma familial définitif : ne pas les dupliquer aveuglément.

## Structure cible (à mettre en place progressivement)

```text
src/
  app/
    account/
    family/
    platforms/
    security/
  components/
    navigation/
    account/
    family/
  lib/
    supabase/
    motamii-account/
supabase/
  migrations/
docs/
  architecture.md
  data-model.md
  security.md
```

Cette arborescence est une cible, pas une affirmation sur une technologie déjà installée. Le choix du framework et la configuration de déploiement seront établis après vérification des besoins et de l'environnement.

## Ordre de réalisation

1. Auditer le socle Supabase et les intégrations existantes, sans modifier les autres dépôts.
2. Définir les rôles familiaux, le cycle d'invitation et les règles de consentement.
3. Définir et faire relire le modèle de données et les politiques RLS.
4. Créer le portail Mon compte.
5. Créer l'Espace famille.
6. Connecter progressivement les plateformes Motamii.
7. Ajouter les tests de sécurité et les scénarios de récupération.

## Hors périmètre initial

- Aucun mot de passe stocké dans une table applicative.
- Aucune clé Supabase service-role dans le navigateur.
- Aucune suppression ou fusion automatique de comptes existants.
- Aucune modification de la météo, du gameplay ou des données métier de Motamii World.
