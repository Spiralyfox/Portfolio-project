# Preuves - Stage 2026 (CHU de Toulouse)

L'application Fondamentaux est un outil interne du CHU : son code, ses écrans et ses données concernent le personnel et ne peuvent pas être publiés. Les preuves ci-dessous décrivent le travail réalisé ; les rapports hebdomadaires et le maître de stage peuvent en attester.

## 1. Analyse de l'existant
- Installation du projet en local et procédure d'installation rédigée pour l'équipe.
- État des lieux du module de statistiques en Markdown, avec schémas et pistes d'amélioration, remis au maître de stage.
- Rendez-vous client : expiration des formations et récupération des états de complétion identifiés comme besoins prioritaires.

## 2. Fonctionnalités développées
| Fonctionnalité | Ce qu'elle apporte |
| --- | --- |
| Tableau de bord | Une carte par formation avec le taux de complétion de l'équipe ; une vue par agent classée en non validées, à valider, en cours. |
| Filtres dynamiques | Trois onglets (Fondamentaux, formations en libre accès, compétences) qui n'affichent que les filtres utiles et se masquent quand ils sont vides. |
| Durées de validité | Par formation, puis exceptions par métier, unité d'affectation et agent ; passage automatique à « À refaire » à l'échéance. |
| Droits par périmètre | Hiérarchie Pôle → Centre de responsabilité → Service → UA ; un cadre peut élargir volontairement à son pôle. |
| Exports Excel | Les 4 exports existants (global et par métier) conservés à l'identique, avec une interface mise au nouveau design. |

## 3. Données et synchronisation
Chaque nuit, un traitement automatique met la base à jour :

```
API Elffe  →  classification / fichiers XML  →  synchronisation des formations et des validations  →  expirations
```

- Nouvelles tables pour les durées de validité et leurs exceptions, tables existantes adaptées.
- Refonte interne du module de synchronisation, sans changement visible pour les utilisateurs.
- Requêtes optimisées et calculs lourds mis en cache pour un affichage quasi instantané des statistiques.

## 4. Recette et mise en production
- Tests de bout en bout : création de formations, affichages, synchronisation, graphiques, exports, expirations, filtres.
- Mise à jour rejouée sur une copie de la production : premier essai en échec à cause de tables de développement orphelines, puis nettoyage. Migrations ramenées de **14 à 10**, mise à jour réussie, données compatibles.

## 5. Documentation livrée
- Documentation de la mise à jour, restructurée par évolution.
- `syncro.md` : fonctionnement de la synchronisation, avec schémas des échanges de données.
- Documentation utilisateur et documentation administrateur.

## 6. Lien de publication
Présentation du stage sur mon portfolio : [https://spiralyfox.fr/stage-2026](https://spiralyfox.fr/stage-2026)
