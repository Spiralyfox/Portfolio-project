# 📋 Tableau de Bord d'Acquisition des Savoirs (Bloc 1 — Épreuve E4)

Ce document assure la traçabilité de votre montée en compétences sur le **Bloc 1 : Support et mise à disposition de services informatiques** (Unité U4).

> **Consignes pour l'étudiant :**
> 1. À votre arrivée en BTS, tous les savoirs ci-dessous sont au format barré (`~~...~~`).
> 2. Lorsqu'un savoir a été mis en œuvre, compris et validé lors d'un TP, d'un projet en Atelier de Professionnalisation (AP) ou d'un stage :
>    * Retirez les tildes `~~` pour repasser le code et son intitulé en texte clair / gras.
>    * Cochez la case `[x]`.
>    * Renseignez le contexte ou collez le lien vers votre fiche de situation / commit Git.
> 3. Commitez régulièrement votre fichier (`git commit -m "docs: acquisition du savoir S4 suite TP PRA"`).

---

### Activité 1.1 : Gérer le patrimoine informatique

- [x] **S1 — Patrimoine informatique et système informatique :** définition, outils de gestion et de recensement des actifs (CMDB), composants matériels et logiciels.  
  *Preuve / Contexte de validation :* Recensement du parc, plan de nommage et inventaire automatique par l'agent GLPI. [GLPI](Realisations/GestionDeParcGLPI/Trame_Fiche_Situation_GestionDeParcGLPI.md)

- [x] **S2 — Systèmes d'exploitation et gestion des habilitations :** gestion des comptes utilisateurs, droits d'accès, privilèges, groupes et politiques d'authentification.  
  *Preuve / Contexte de validation :* Profils et droits dans GLPI (technicien, observateur, self-service). Droits d'accès par périmètre hiérarchique des cadres en stage. [GLPI](Realisations/GestionDeParcGLPI/Trame_Fiche_Situation_GestionDeParcGLPI.md), [Stage 2026](Realisations/Stage_2026/Trame_Fiche_Situation_Stage_2026.md)

- [ ] ~~**S3 — Disponibilité et continuité d'activité :** enjeux techniques, économiques et juridiques de la disponibilité ; plans de continuité (PCA) et plans de reprise d'activité (PRA).~~  
  *Preuve / Contexte de validation :* 

- [ ] ~~**S4 — Sauvegardes et restaurations :** typologies (totale, incrémentale, différentielle), supports physiques et logiques, stratégies de sauvegarde et protocoles de test de restauration.~~  
  *Preuve / Contexte de validation :* 

- [x] **S5 — Cadre juridique et contractuel du patrimoine :** typologie des licences logicielles, tarification, contrats de prestation, obligations légales d'archivage des données, valeur juridique de la charte informatique et responsabilité du salarié utilisateur.  
  *Preuve / Contexte de validation :* Déclaration et suivi des licences logicielles et de leurs expirations dans GLPI. [GLPI](Realisations/GestionDeParcGLPI/Trame_Fiche_Situation_GestionDeParcGLPI.md)

---

### Activité 1.2 : Répondre aux incidents et aux demandes d'assistance et d'évolution

- [x] **S6 — Gestion des incidents et assistance (Helpdesk) :** outils de ticketing, cycle de traitement des demandes, normes et référentiels (ITIL), bases de connaissances, procédures de télé-assistance.  
  *Preuve / Contexte de validation :* Helpdesk GLPI : tickets d'incident, priorisation, portail self-service. [GLPI](Realisations/GestionDeParcGLPI/Trame_Fiche_Situation_GestionDeParcGLPI.md)

- [x] **S7 — Diagnostic et résolution :** méthodologie d'analyse causale de panne, recherche de causes racines, outils de diagnostic technique et de test dégressif.  
  *Preuve / Contexte de validation :* Mise à jour en échec sur la copie de production : cause trouvée (tables de développement orphelines), nettoyage, migrations ramenées de 14 à 10. [Stage 2026](Realisations/Stage_2026/Trame_Fiche_Situation_Stage_2026.md)

- [ ] ~~**S8 — Fondamentaux des réseaux et des équipements :** modèles de référence (OSI, TCP/IP), médias d'interconnexion, protocoles de base, plan d'adressage IP, sous-réseaux, routage, services de nommage (DNS) et composants matériels clients/serveurs.~~  
  *Preuve / Contexte de validation :* 

- [x] **S9 — Systèmes et virtualisation :** fonctionnalités des systèmes d'exploitation clients et serveurs (Linux, Windows), rôles et principes fondamentaux de la virtualisation.  
  *Preuve / Contexte de validation :* Serveurs Deltacube auto-hébergés sous Proxmox (Linux, machines virtuelles et conteneurs). [Deltacube](Realisations/Deltacube/Trame_Fiche_Situation_Deltacube.md)

- [x] **S10 — Développement et automatisation système :** algorithmique de base, structures de données, langages de commande et scripts d'administration/automatisation (Bash, PowerShell).  
  *Preuve / Contexte de validation :* Algorithmique et structures de données en C# et en Java, algorithme de calcul des statistiques avec mise en cache en stage. [Application C#](Realisations/App_Projet_Csharp/Trame_Fiche_Situation_App_Projet_Csharp.md), [Stage 2026](Realisations/Stage_2026/Trame_Fiche_Situation_Stage_2026.md)

- [ ] ~~**S11 — Niveaux de service (SLA) :** ententes de niveau de service, contrats d'assistance, indicateurs GTR/GTI, obligations de moyens et de résultats, pénalités associées.~~  
  *Preuve / Contexte de validation :* 

---

### Activité 1.3 : Développer la présence en ligne de l'organisation

- [x] **S12 — Technologies et programmation Web :** normes HTML/CSS, langages clients/serveurs, requêtage et manipulation de données, déploiement et paramétrage d'un CMS, conventions d'écriture et référencement (SEO).  
  *Preuve / Contexte de validation :* Site vitrine HTML, CSS, JavaScript, PHP, Bootstrap et SEO. Portfolio spiralyfox.fr. [Site Bar à Chats](Realisations/Site_Bar_a_Chats/Trame_Fiche_Situation_Site_Bar_a_Chats.md)

- [ ] ~~**S13 — Cadre économique et juridique du Web :** e-réputation d'une organisation, responsabilités respectives de l'éditeur et de l'hébergeur, mentions légales, conditions générales d'utilisation (CGU), conformité RGPD appliquée au web, droits sur les contenus et gestion des noms de domaine.~~  
  *Preuve / Contexte de validation :* 

---

### Activité 1.4 : Travailler en mode projet

- [x] **S14 — Gestion de projet :** principes de planification prédictive et séquentielle (cycle en V, diagramme de Gantt) vs démarches agiles (Scrum, Kanban, sprints, itérations).  
  *Preuve / Contexte de validation :* Planification et découpage du suivi du portfolio (Planing.md, ToDoList.md). Projet Deltacube découpé en versions. [Suivi Portfolio GitHub](Realisations/Suivi_Portfolio_Github/Trame_Fiche_Situation_Suivi_Portfolio_Github.md), [Deltacube](Realisations/Deltacube/Trame_Fiche_Situation_Deltacube.md)

- [x] **S15 — Outils de suivi de projet :** environnements collaboratifs de gestion de tickets, tableaux de bord de projet, calcul des charges, indicateurs d'avancement et analyse des écarts.  
  *Preuve / Contexte de validation :* Suivi des tâches et de l'avancement sous Git et GitHub, tableau de synthèse E4. [Suivi Portfolio GitHub](Realisations/Suivi_Portfolio_Github/Trame_Fiche_Situation_Suivi_Portfolio_Github.md)

---

### Activité 1.5 : Mettre à disposition des utilisateurs un service informatique

- [x] **S16 — Architecture et déploiement de services :** composants structurels d'un service applicatif ou d'infrastructure, protocoles réseaux associés, techniques de paquetage logiciel et outils de distribution/déploiement.  
  *Preuve / Contexte de validation :* Launcher Deltacube qui installe et met à jour le jeu et les mods. Mise à jour de l'application de stage déployée par migrations. [Deltacube](Realisations/Deltacube/Trame_Fiche_Situation_Deltacube.md), [Stage 2026](Realisations/Stage_2026/Trame_Fiche_Situation_Stage_2026.md)

- [x] **S17 — Validation et recette :** élaboration et réalisation de jeux d'essais, tests d'intégration et d'acceptation utilisateur, rédaction du procès-verbal de recette et support d'accompagnement au changement.  
  *Preuve / Contexte de validation :* Tests de bout en bout et mise à jour validée sur une copie de la production, documentations utilisateur et administrateur. [Stage 2026](Realisations/Stage_2026/Trame_Fiche_Situation_Stage_2026.md)

---

### Activité 1.6 : Organiser son développement professionnel

- [x] **S18 — Veille et développement de carrière :** méthodologies de veille informationnelle et technologique, outils de curation et flux, gestion de son e-réputation et de son identité numérique professionnelle, techniques de valorisation de profil (CV, réseaux pro) et cartographie des métiers du numérique.  
  *Preuve / Contexte de validation :* Deux veilles technologiques publiées sur le portfolio, profil GitHub et LinkedIn tenus à jour. [Veille Crypto](Realisations/Veille_Crypto_BTS1/Trame_Fiche_Situation_Veille_Crypto_BTS1.md), [Veille IA](Realisations/Veille_IA_BTS1/Trame_Fiche_Situation_Veille_IA_BTS1.md)


---

# Dashboard - Compétences BTS SIO (Spécialité SLAM)

## Technologies Maîtrisées (Issues du Portfolio)
- **Développement Web** : HTML5, CSS3, JavaScript, PHP
- **Développement Logiciel** : Python, Java, C#
- **Bases de données** : MySQL
- **Outils & Systèmes** : WordPress, Linux, Android Studio

## Compétences du Référentiel BTS SIO SLAM
*(À cocher au fur et à mesure que les projets couvrent ces compétences)*

### Bloc 1 : Support et mise à disposition de services informatiques
- [x] B1.1 : Gérer le patrimoine informatique (ex: *GLPI*)
- [x] B1.2 : Répondre aux incidents et aux demandes d'assistance
- [x] B1.3 : Développer la présence en ligne (ex: *Site Bar à Chats*, *Deltacube*)
- [x] B1.4 : Travailler en mode projet
- [x] B1.5 : Mettre à disposition des utilisateurs un service informatique
- [x] B1.6 : Organiser son développement professionnel (ex: *Veille technologique*)

### Bloc 2 : Conception et développement d'applications (SLAM)
- [x] B2.1 : Concevoir et développer une solution applicative (ex: *Projet C#*, *Stage*)
- [x] B2.2 : Assurer la maintenance corrective ou évolutive d'une solution applicative
- [x] B2.3 : Gérer les données (ex: *MySQL*)

### Bloc 3 : Cybersécurité des services informatiques
- [x] B3.1 : Protéger les données à caractère personnel
- [ ] B3.2 : Préserver l'identité numérique de l'organisation
- [x] B3.3 : Sécuriser les équipements et les usages des utilisateurs
- [x] B3.4 : Garantir la disponibilité, l'intégrité et la confidentialité (ex: *Veille IA*)


