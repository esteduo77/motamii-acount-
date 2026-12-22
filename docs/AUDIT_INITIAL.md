# Audit initial du socle Motamii

Date de l'audit : 22 décembre 2026

## Périmètre

Lecture des dépôts Motamii Studio, Motamii World et Motamii Files, puis inspection en lecture seule des projets Supabase accessibles. Aucun schéma de production ni aucune donnée utilisateur n'a été modifié.

## Résultats confirmés

### Identité commune

- Le projet Supabase central `cpfwenqcdpectkidqykd` (projet `motamii`, eu-west-1) est actif.
- La migration `motamii_shared_accounts` est bien présente dans l'historique réel du projet central.
- La table `public.motamii_profiles` existe, RLS est activé, et elle contient actuellement 3 profils (nombre de lignes uniquement, aucune donnée personnelle lue).
- Les règles observées limitent la lecture et la mise à jour du profil à son propriétaire. Les droits de mise à jour sont limités aux champs de présentation prévus par la migration.
- Studio utilise le projet central et son module `src/lib/account.js` expose inscription, connexion, récupération de compte, profil, réinitialisation du mot de passe et déconnexion locale.
- World utilise également le projet central. Ses tables métier sont déjà présentes dans ce projet et restent distinctes du profil commun.

### Protection des mineurs et fonctions sociales

- World possède déjà `motamii_safety_profiles`, avec tranche d'âge et état de consentement parental.
- Les règles RLS observées permettent au compte de consulter son propre profil de sécurité et de soumettre/modifier une demande dans les états autorisés. La validation parentale doit rester une opération contrôlée et ne doit jamais être accordée par une simple modification faite par l'enfant.
- Cette table est une base de sécurité propre à World, pas encore un véritable espace famille partagé entre toutes les plateformes. Il ne faut pas la remplacer ni en recopier les données à l'aveugle.

### Motamii Files : raccordement bloqué à clarifier

- Le fichier de configuration suivi dans le dépôt Files pointe vers le projet Supabase `okevhmzimpnwbxlcmeve`.
- Ce projet n'apparaît pas dans la liste des projets Supabase accessibles à cette connexion.
- Le projet Files visible dans l'espace Supabase accessible, `ekgdcdpflxqdezlbdmkc`, ne contient actuellement aucune table publique.
- Conclusion : on ne peut pas affirmer où se trouvent les données réelles de Files ni basculer son Auth vers le projet central sans confirmation du propriétaire et vérification du stockage. Ne pas modifier sa configuration, ses clés ou ses données à cette étape.

## Point de vigilance sécurité

L'analyse de sécurité du projet central signale que la protection contre les mots de passe compromis est désactivée. C'est une recommandation à traiter dans les paramètres Auth par le responsable du projet. Aucun réglage Auth n'a été modifié pendant cet audit.

## Architecture recommandée pour l'espace famille

Conserver une seule identité technique : `auth.users.id` dans le projet central.

Ajouter ensuite, après conception et revue de sécurité, un modèle familial distinct du profil individuel :

- `motamii_families` : foyer/groupe familial et métadonnées minimales.
- `motamii_family_memberships` : relation entre un compte et une famille, avec statut et rôle contrôlés.
- `motamii_family_invitations` : invitations à usage limité, expirables et révocables.
- `motamii_parental_consents` : preuve et état des consentements, liée à l'enfant, au responsable et au périmètre autorisé.
- `motamii_family_platform_permissions` : autorisations par membre et par plateforme, si les besoins le justifient.

Règles de conception :

1. Un rôle de responsable parental ne peut pas être choisi librement par un compte enfant.
2. Les invitations doivent être validées par un flux serveur sécurisé, avec expiration, usage unique et protection contre l'énumération.
3. Les consentements doivent être explicites, datés, révocables et limités à une finalité précise.
4. Les politiques RLS doivent vérifier l'appartenance familiale et le rôle à partir de relations fiables, jamais à partir de `user_metadata`.
5. Les données privées de chaque plateforme restent dans leur domaine ; le portail Account ne devient pas un accès universel aux contenus.
6. Aucun mot de passe n'est stocké dans les tables applicatives et aucune clé secrète n'est exposée au navigateur.

## Prochaine étape

Définir précisément les rôles familiaux, les scénarios d'invitation et de consentement, puis écrire un modèle de données et ses politiques RLS sur papier/revue avant toute migration. Ne pas appliquer de migration en production à ce stade.
