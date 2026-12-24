# Conception de l'espace famille Motamii

Statut : proposition de conception, non déployée
Date : 22 décembre 2026

## 1. Objectif

Permettre à un foyer de gérer les liens familiaux et les autorisations de compte depuis Motamii Account, tout en conservant une identité unique dans Supabase Auth.

L'espace famille ne doit pas donner automatiquement accès aux messages, fichiers, projets, îles ou autres contenus privés des membres.

## 2. Rôles proposés

Les rôles sont attribués côté serveur et ne sont jamais modifiables directement par un membre.

- `guardian` : responsable familial autorisé à gérer les paramètres familiaux et les demandes de consentement dans le périmètre prévu.
- `child` : membre mineur dont certaines autorisations peuvent être soumises à un consentement parental.
- `adult_member` : membre adulte sans pouvoir de responsable.
- `pending` : statut d'adhésion en attente ; ce n'est pas un rôle d'autorisation.

Le créateur d'une famille ne devient pas automatiquement responsable parental vérifié. La création d'un foyer et la preuve de l'autorité parentale sont deux étapes distinctes. Un futur responsable est invité, accepte avec son propre compte authentifié, puis passe une vérification supplémentaire avant de recevoir le rôle `guardian` et les autorisations parentales. L'invitation et la connexion au compte ne suffisent donc pas, à elles seules, à prouver l'autorité parentale. La méthode exacte de vérification reste à définir avant la mise en service.

## 3. Scénarios

### Création d'une famille

1. Un compte authentifié demande la création d'un espace familial.
2. Le serveur crée le foyer et une adhésion en attente de qualification.
3. Le compte ne reçoit pas de pouvoirs parentaux tant que le parcours de validation approprié n'est pas terminé.
4. Un compte Motamii peut appartenir à plusieurs familles distinctes. Chaque adhésion est indépendante et identifiée par le couple `(family_id, user_id)`.
5. Les règles de validation et les limites de familles par compte restent à décider. Un même foyer peut avoir plusieurs responsables (`guardian`) actifs ; chaque responsable doit être validé séparément.

### Invitation d'un membre

1. Un responsable autorisé crée une invitation depuis une fonction serveur.
2. Le serveur génère un jeton aléatoire à usage unique ; seule son empreinte est conservée en base.
3. L'invitation contient une date d'expiration, un rôle demandé et un état.
4. Le destinataire doit s'authentifier avec son propre compte et accepter explicitement.
5. Le serveur vérifie l'expiration, l'usage, le rôle autorisé et les permissions de l'émetteur avant de créer l'adhésion.
6. Une invitation révoquée ou consommée ne peut pas être réutilisée.

Ne pas révéler si une adresse e-mail correspond déjà à un compte Motamii. Lorsqu'une invitation vise le rôle `guardian`, l'acceptation crée uniquement une demande de validation : les pouvoirs de responsable restent désactivés jusqu'à la vérification supplémentaire.

### Consentement parental

1. Une plateforme déclare une finalité précise et les fonctions concernées.
2. Une demande est liée à un enfant, à un responsable admissible et à cette finalité, dans une famille déterminée. Plusieurs responsables peuvent exister dans ce foyer ; l'identité du responsable ayant pris chaque décision est conservée.
3. Le responsable reçoit une demande via un canal fiable et s'authentifie sur son propre compte.
4. La décision est enregistrée côté serveur avec son horodatage, sa portée et son état.
5. Un refus ou un retrait doit être pris en compte par les plateformes concernées. Après validation du retrait côté serveur, les fonctions dépendant de ce consentement sont bloquées sans délai ; le retrait ne déclenche pas à lui seul la suppression des données de l'utilisateur.
6. Un compte enfant ne peut ni s'accorder lui-même un consentement, ni transformer une demande en approbation.

La table actuelle `motamii_safety_profiles` de World reste distincte jusqu'à ce qu'une migration de compatibilité soit conçue et testée. Ne pas déplacer ni recopier ses données dans cette étape.

## 4. Modèle de données proposé

### `motamii_families`

- `id` uuid, clé primaire
- `name` text, nom facultatif du foyer
- `created_by` uuid, référence à `auth.users`
- `created_at`, `updated_at`

Aucune donnée d'adresse physique n'est nécessaire pour le fonctionnement de base.

### `motamii_family_memberships`

- `id` uuid, clé primaire
- `family_id` uuid, référence à `motamii_families`
- `user_id` uuid, référence à `auth.users`
- `role` text : `guardian`, `child`, `adult_member`
- `status` text : `pending`, `active`, `suspended`, `left`
- `created_at`, `updated_at`

Contrainte d'unicité sur `(family_id, user_id)`, et non sur `user_id` seul : un compte peut donc avoir une adhésion dans plusieurs familles, sans doublon dans un même foyer. Les transitions de rôle et de statut passent par des fonctions serveur contrôlées et journalisées.

### `motamii_family_invitations`

- `id` uuid, clé primaire
- `family_id` uuid, référence au foyer
- `created_by` uuid, compte émetteur
- `token_hash` text unique
- `intended_role` text, rôle proposé et validé côté serveur
- `expires_at`, `consumed_at`, `revoked_at`
- `created_at`

Ne pas stocker le jeton brut, ni l'exposer dans les journaux.

### `motamii_parental_consents`

- `id` uuid, clé primaire
- `family_id` uuid
- `child_user_id` uuid
- `guardian_user_id` uuid
- `platform_id` text
- `purpose_code` text
- `status` text : `pending`, `granted`, `denied`, `withdrawn`, `expired`
- `requested_at`, `decided_at`, `expires_at`
- `policy_version` text

Conserver uniquement les éléments nécessaires à la preuve de décision. Éviter les documents d'identité ou informations sensibles non indispensables. Les références à l'enfant et au responsable doivent être vérifiées comme appartenant à la famille concernée et être cohérentes avec leurs rôles actifs. La présence de plusieurs responsables ne signifie pas qu'un responsable peut agir au nom d'un autre ; chaque décision est attribuée au compte qui l'a effectivement prise.

### `motamii_family_platform_permissions`

À envisager seulement si les autorisations par plateforme ne sont pas correctement représentées par les consentements. Cette table ne doit pas devenir un mécanisme général d'accès aux données privées.

Champs possibles : `family_id`, `user_id`, `platform_id`, `permission_code`, `status`, `updated_at`.

## 5. Règles RLS et serveur

- RLS activé sur chaque table.
- Les membres actifs peuvent uniquement lire les informations familiales strictement nécessaires à leur participation.
- Un membre ne peut pas s'ajouter à une famille, modifier son rôle, ni activer son propre consentement par une requête directe.
- Seules des fonctions serveur à privilèges limités peuvent accepter une invitation, changer un rôle ou enregistrer une décision parentale.
- Chaque fonction vérifie l'identité appelante, l'appartenance active à la famille concernée, le rôle, la portée et l'état courant.
- Les fonctions sensibles empêchent les appels croisés entre familles et les changements de rôle par auto-attribution.
- Les données d'un enfant ne sont visibles par un responsable que dans le périmètre familial autorisé ; aucun accès automatique aux contenus privés des applications.
- Les politiques et fonctions doivent être testées avec des comptes de rôles différents, y compris les tentatives d'accès non autorisées et les comptes appartenant à plusieurs familles.

## 6. Décisions à prendre avant migration

1. Un compte peut-il appartenir à plusieurs familles ? **Oui, décision prise.**
2. Un foyer peut-il avoir plusieurs responsables ? **Oui, décision prise.**
3. **Principe décidé :** invitation, acceptation avec le compte personnel authentifié, puis vérification supplémentaire avant activation des pouvoirs parentaux. La méthode concrète de vérification reste à définir.
4. **Plateformes retenues pour le premier périmètre :** Motamii World, Motamii Studio et Motamii Files. Les finalités et fonctions précises nécessitant un consentement devront être définies séparément pour chaque plateforme.
5. **Retrait du consentement :** dès qu'un retrait est validé côté serveur, les plateformes concernées doivent bloquer sans délai les fonctions qui exigent ce consentement. Les données de l'utilisateur ne sont pas supprimées du seul fait du retrait ; leur conservation et les autres droits restent soumis aux règles propres à la plateforme et aux obligations applicables. Comment gérer un désaccord, une séparation ou la révocation d'un responsable reste à définir. Le départ d'un membre est désormais défini.
6. Quelle durée de conservation appliquer aux invitations et preuves de consentement ? (Distincte de la validité de 7 jours.)

## 7. Premier périmètre de plateformes

Le système central de consentement de Motamii Account commencera avec trois plateformes :

- **Motamii World** : définir les fonctions nécessitant une autorisation parentale, sans modifier les règles propres au jeu dans cette étape.
- **Motamii Studio** : définir les fonctions nécessitant une autorisation parentale, notamment celles qui impliquent des capacités ou usages sensibles.
- **Motamii Files** : définir les fonctions nécessitant une autorisation parentale, notamment les fonctions de partage et de gestion familiale sensibles.

Chaque plateforme conserve ses propres règles métier. Motamii Account centralise les décisions et leur statut, mais un consentement pour une plateforme ou une finalité ne vaut pas consentement général pour les autres. Aucune intégration ni modification de production n'est effectuée par cette décision.

## 8. Hors périmètre de cette proposition

- Aucun changement des tables Supabase de production.
- Aucun changement du système Auth existant.
- Aucun déplacement des comptes ou fichiers Motamii Files.
- Aucun accès transversal aux contenus privés des plateformes.
- Aucune approbation parentale fondée uniquement sur une case cochée par l'enfant.

## 9. Décisions complémentaires validées

- Une invitation est valable 7 jours, à usage unique et révocable par le responsable qui l'a émise. L'adhésion n'est activée qu'après acceptation explicite par le destinataire, sous réserve de la vérification supplémentaire requise pour un rôle parental.
- Le départ d'une famille révoque immédiatement les accès familiaux à ce foyer. Le compte Motamii, les autres adhésions familiales et les créations et données personnelles restent intacts. Les consentements dépendant de cette adhésion doivent être réévalués avant de permettre les fonctions concernées.

## 10. Désaccord entre responsables : décision validée

Si un responsable parental retire son consentement pour un enfant et une finalité, la fonctionnalité concernée est bloquée même si un autre responsable l'avait autorisée. Le blocage reste en vigueur jusqu'à résolution du désaccord et validation des autorisations nécessaires. Les données et créations de l'enfant ne sont pas supprimées du seul fait de ce blocage. Les autres fonctionnalités et plateformes ne sont pas automatiquement affectées.

## 11. Tableau de bord familial unique : décision validée

Motamii Account regroupera dans un tableau de bord familial unique les paramètres et autorisations de Motamii World, Motamii Studio et Motamii Files. Chaque plateforme conserve ses règles et ses autorisations propres. Les responsables validés peuvent consulter les membres, gérer les invitations et les autorisations dans leur périmètre et consulter l'historique des décisions. L'enfant peut consulter ses propres autorisations et les explications adaptées à son âge, sans accès automatique aux données privées des autres membres.

## 12. Deux vues du tableau de bord : décision validée

- Vue responsable : gestion des membres, invitations, autorisations par plateforme, notifications et historique des décisions dans le périmètre autorisé.
- Vue enfant : consultation de ses propres autorisations, explications adaptées à son âge et possibilité de demander une nouvelle autorisation, sans pouvoir l'approuver soi-même.
- Les deux vues appartiennent au même tableau de bord Motamii Account ; les droits sont vérifiés côté serveur, indépendamment de l'affichage.

## 13. Vérification de l'autorité parentale : principe validé

Le responsable crée son propre compte, demande le rattachement à l'enfant, puis une invitation et une confirmation sont effectuées. Une vérification supplémentaire de l'autorité parentale est requise avant activation des permissions. La méthode concrète reste à définir. Ne pas conserver inutilement de documents d'identité ; limiter la collecte et la conservation au strict nécessaire.

## 14. Vérification manuelle initiale : décision validée

La première version étudiera et mettra en place un parcours de vérification manuelle réservé aux personnes habilitées, avant toute automatisation. Une demande reste en attente jusqu'à son examen et sa validation ou son refus. Le demandeur est informé du résultat. Aucun pouvoir parental n'est activé avant validation de l'autorité parentale. Définir les critères, les personnes habilitées, les justificatifs strictement nécessaires et leur durée de conservation avant mise en service. Ne pas conserver inutilement de documents d'identité.

## 15. Chat familial : nouvelle fonctionnalité demandée

Prévoir un chat privé distinct pour chaque famille dans Motamii Account. Les membres actifs peuvent participer ; un compte membre de plusieurs familles dispose de conversations séparées. Le départ d'une famille révoque immédiatement l'accès à son chat, sans affecter les autres familles. Aucun accès automatique aux messages privés ou contenus des autres applications.

Proposition à préciser : notifications de nouveaux messages, signalement, règles de modération, visibilité de l'historique pour les nouveaux membres, durée de conservation et règles adaptées aux mineurs. Définir les droits d'accès côté serveur avant toute mise en service. Aucun déploiement ni changement de base de production dans cette étape.

## 16. Historique du chat familial : décision validée

Les nouveaux membres actifs peuvent consulter les messages antérieurs à leur arrivée dans le chat de leur famille. Aucun accès aux autres familles. L'accès est révoqué au départ.

## 17. Modification et suppression des messages : décision validée

Chaque membre actif peut modifier ou supprimer ses propres messages dans le chat familial. Les modalités d'affichage et de conservation éventuelle des traces restent à définir avant mise en service. Les droits doivent être vérifiés côté serveur.

## 18. Affichage des messages supprimés : décision validée

Lorsqu'un membre supprime son propre message, afficher « Message supprimé » à sa place dans le chat familial. La politique de conservation technique éventuelle reste à définir avant mise en service.

## 19. Affichage des messages modifiés : décision validée

Après modification par son auteur, le message affiche son nouveau contenu sans mention « Modifié ». La mention « Message supprimé » reste affichée en cas de suppression.

## 20. Photos dans le chat : décision validée

L'envoi de photos dans le chat familial n'est pas prévu. La première version du chat repose sur des messages texte.

## 21. Réponses aux messages : décision validée

Les membres peuvent répondre à un message précis avec une courte citation du message d'origine. Les messages ordinaires restent possibles. Si le message d'origine est supprimé, la citation affiche « Message supprimé ». Les références restent limitées au chat de la même famille.

## 22. Réactions emoji : décision validée

Les membres actifs peuvent ajouter et retirer leurs propres réactions emoji aux messages du chat familial. Afficher les réactions et leur nombre sous le message. Les droits sont vérifiés côté serveur dans le périmètre de la famille active.

## 23. Visibilité des réactions : décision validée

Les membres actifs de la famille peuvent voir quels membres ont ajouté chaque réaction emoji à un message, ainsi que le nombre de réactions. Chaque membre peut retirer uniquement sa propre réaction.

## 24. Accusés de lecture : décision validée

Afficher « Lu par… » sous les messages du chat familial pour indiquer quels membres les ont lus. Les informations sont accessibles uniquement aux membres actifs de la famille concernée. Définir les modalités de lecture et de conservation avant mise en service.

## 25. Messages épinglés : décision validée

Le chat familial ne proposera pas de fonction d'épinglage des messages en haut de la conversation.

## 26. Notifications en sourdine : décision validée

Chaque membre peut mettre en sourdine les notifications de nouveaux messages du chat familial, individuellement et sans perdre l'accès aux messages. Les notifications importantes liées aux autorisations parentales restent actives et distinctes du réglage du chat.

## 27. Recherche dans le chat : décision validée

Aucune fonction de recherche des anciens messages n'est prévue dans le chat familial. La consultation de l'historique accessible reste possible.
