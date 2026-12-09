# FICHE DE SITUATION PROFESSIONNELLE (ÉPREUVE E4)

## 1. IDENTIFICATION GÉNÉRALE
- **Titre de la réalisation :** Fondamentaux : suivi des formations et des compétences des agents (stage de 1re année)
- **Cadre de réalisation :** [x] Stage 1  [ ] Stage 2  [ ] Atelier de professionnalisation  [ ] Projet de cours
- **Période de réalisation :** du 26 mai au 26 juin 2026 (5 semaines)
- **Modalité :** [ ] Individuel  [x] En équipe (développement intégré à l'équipe du service, encadré par le maître de stage)
- **Localisation / Organisation cliente :** CHU de Toulouse, Pôle Régional d'Enseignement et de Formation aux Métiers de la Santé (centre de formation multimédia). Maître de stage : Raphaël Plancade.

## 2. CONTEXTE ET OBJECTIFS
- **Contexte organisationnel :** Le CHU doit suivre les formations obligatoires de ses agents. L'application interne Fondamentaux affichait déjà la complétion des formations de chaque utilisateur. L'équipe voulait l'étendre pour les cadres.
- **Problématique / Besoin exprimé :** Comment permettre à un cadre de suivre la progression de son équipe compétence par compétence, d'organiser des sessions et de savoir quelles formations doivent être renouvelées, avec un outil générique valable pour tous les métiers (soignants comme administratifs) ?
- **Objectifs fixés :** Concevoir la partie statistiques et suivi : tableau de bord, filtres, durées de validité, synchronisation automatique des données, puis tester, migrer et documenter la mise à jour.

## 3. DÉMARCHE ET ENVIRONNEMENT TECHNIQUE
- **Environnement technologique mobilisé :**
  - Langage et framework : PHP, Laravel (MVC, vues Blade, migrations)
  - Base de données : MySQL
  - Échanges de données : API de la plateforme de formation Elffe, fichiers XML existants
  - Outils : Git, Markdown (documentation et schémas), Canva (support de présentation), IA (Claude) en appui pour les tests de mise à jour et l'inventaire des changements
- **Démarche suivie :**
  1. Installation du projet en local, cartographie de l'existant et état des lieux écrit avec pistes d'amélioration.
  2. Rendez-vous avec le client pour préciser le besoin (expiration des formations, récupération des états de complétion).
  3. Conception de l'interface : cartes par formation avec taux de complétion, vue par agent (non validées, à valider, en cours).
  4. Développement : filtres dynamiques en trois onglets, durées de validité par formation puis exceptions par métier, unité et agent, passage automatique à « À refaire ».
  5. Données : nouvelles tables, synchronisation nocturne API + XML, refonte du module de synchronisation, mise en cache des calculs lourds.
  6. Droits d'accès : périmètre de chaque cadre selon la hiérarchie Pôle → Centre de responsabilité → Service → UA.
  7. Recette : tests de bout en bout, mise à jour rejouée sur une copie de la production, documentation utilisateur, administrateur et synchronisation.
- **Gestion des imprévus / Incidents rencontrés :**
  - Installation locale difficile : procédure rédigée et partagée à l'équipe.
  - Première mise à jour sur la copie de production en échec : d'anciennes tables de développement étaient encore référencées. Après nettoyage, les migrations sont passées de 14 à 10 et la mise à jour s'est déroulée sans erreur.
  - Contrainte de ne pas casser les exports Excel existants : interface refaite, mais branchée sur le code d'origine.

## 4. RÔLE ET CONTRIBUTION PERSONNELLE
- **Responsabilité précise :** Développeur de la partie statistiques et suivi de Fondamentaux, de l'analyse à la documentation.
- **Actions menées individuellement :** État des lieux, conception des écrans, développement des filtres, des durées de validité et des droits par périmètre, refonte de la synchronisation, optimisation et cache, tests, migration et documentations. Intervention lors de la réunion d'équipe sur l'IA (présentation de Claude).

## 5. LIVRABLES ET PREUVES ASSOCIÉES
*(Éléments vérifiables intégrés sur le portfolio)*
- Page de présentation du stage : [spiralyfox.fr/stage-2026](https://spiralyfox.fr/stage-2026)
- Synthèse des preuves : `Preuves/Stage_2026.md`
- Rapports hebdomadaires de stage (5 semaines), présentables à l'oral
- Documentations produites pour le CHU (utilisateur, administrateur, `syncro.md`) : internes, non publiées

## 6. COMPÉTENCES SLAM MOBILISÉES

### Bloc 1 : Support et mise à disposition de services informatiques
- [ ] **B1.1 Gérer le patrimoine informatique :** 
- [x] **B1.2 Répondre aux incidents et demandes d'assistance :** Demandes d'évolution du maître de stage traitées au fil de l'eau (exceptions par UA et par agent, ajustements d'interface), corrections après tests.
- [ ] **B1.3 Développer la présence en ligne :** 
- [x] **B1.4 Travailler en mode projet :** Recueil du besoin avec le client, état des lieux de l'existant, suivi avec le maître de stage, documentation de chaque évolution.
- [x] **B1.5 Mettre à disposition des utilisateurs un service informatique :** Recette complète, mise à jour validée sur une copie de la production, documentations utilisateur et administrateur.
- [x] **B1.6 Organiser son développement professionnel :** Découverte du fonctionnement global de Laravel en autonomie, intervention sur l'IA devant l'équipe, lien avec ma veille technologique.

### Bloc 2 : Conception et développement d'applications (SLAM)
- [x] **B2.1 Concevoir et développer une solution applicative :** Tableau de bord, filtres dynamiques et administration des durées de validité en Laravel (MVC).
- [x] **B2.2 Assurer la maintenance corrective ou évolutive d'une solution applicative :** Évolution d'une application en service, nettoyage du code (logique sortie des vues), refonte de la synchronisation sans régression, exports Excel conservés.
- [x] **B2.3 Gérer les données :** Nouvelles tables et migrations, synchronisation nocturne API + XML, optimisation des requêtes et mise en cache.

### Bloc 3 : Cybersécurité des services informatiques
- [x] **B3.1 Protéger les données à caractère personnel :** Données de formation du personnel visibles uniquement par les cadres concernés.
- [ ] **B3.2 Préserver l'identité numérique de l'organisation :** 
- [x] **B3.3 Sécuriser les équipements et les usages des utilisateurs :** Droits d'accès par périmètre hiérarchique, élargissement volontaire et limité au pôle (moindre privilège).
- [x] **B3.4 Garantir la disponibilité, l'intégrité et la confidentialité :** Mise à jour testée sur une copie avant la production, synchronisation fiabilisée pour la cohérence des données.

## 7. BILAN RÉFLEXIF ET AUTO-ÉVALUATION
- **Points forts :** Prise en main rapide d'un code existant, solutions pensées pour être paramétrables plutôt que figées, documentation soignée pour les futurs développeurs.
- **Axes d'amélioration :** Écrire des tests automatisés dès le début plutôt que des tests manuels en fin de stage. Mieux répartir la documentation tout au long du projet.
- **Compétences professionnelles consolidées :** Fonctionnement global de Laravel et du modèle MVC, modélisation de données évolutive, synchronisation de données entre systèmes, gestion des droits, communication avec un client et une équipe.
