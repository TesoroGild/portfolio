---
title: MyUA Academia
publishDate: 2026-03-25 00:00:00
img: /portfolio/assets/myua/logo.png
img_alt: Logo de MyUA Academia
description: |
  Plateforme de gestion universitaire multi-rôles, de l'admission aux notes, déployée en continu sur AWS (Terraform) et sur une offre gratuite
tags:
  - Dev
  - DevOps
  - Cloud
  - Design
link: https://my-ua-academia.vercel.app
---

![React](https://img.shields.io/badge/React%2018-gray?logo=react)
![Tailwind](https://img.shields.io/badge/Tailwind-gray?logo=tailwindcss)
![.NET](https://img.shields.io/badge/.NET%209-gray?logo=dotnet)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-gray?logo=postgresql)
![Docker](https://img.shields.io/badge/Docker-gray?logo=docker)
![Terraform](https://img.shields.io/badge/Terraform-gray?logo=terraform)
![AWS](https://img.shields.io/badge/AWS-gray?logo=amazonwebservices)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-gray?logo=githubactions)
![Playwright](https://img.shields.io/badge/Playwright-gray?logo=playwright)

### En bref
MyUA Academia reproduit le fonctionnement d'une université québécoise : candidature, admission, inscription aux cours par session, facturation, notes, gestion des employés et de leurs contrats. Trois rôles (étudiant, professeur, directeur/secrétaire/administrateur) ont chacun leur espace.

Au-delà de l'application, c'est un projet **DevOps de bout en bout** : chaque push est testé, chaque pull request passe des tests E2E, et chaque fusion sur `main` déploie automatiquement sur deux cibles, une infrastructure **AWS décrite en Terraform** et une version gratuite **Vercel + Render + Neon**.

- **Mon rôle** : Conception, front React, back ASP.NET Core, infrastructure, CI/CD et bases de données.
- **Volume** : plus de 700 tests automatisés (front, API, E2E), une vingtaine d'écrans, plus de 600 commits.
- **Démo** : connexion en un clic avec un compte de démonstration par rôle, en lecture seule, sans identifiant à recopier.

### Architecture et DevOps
##### Infrastructure AWS
<image src="/portfolio/assets/myua/archi-aws.png" width=700 center>

- **Une seule distribution CloudFront** sert le front (S3 privé) et l'API (Elastic Beanstalk) : même origine, donc un cookie de session HttpOnly sans contournement CORS.
- **Base privée** : RDS n'est pas exposée sur Internet, seul le security group de l'API peut la joindre. L'accès d'administration passe par un tunnel SSM.
- **Secrets** dans AWS Secrets Manager, lus par l'API grâce au rôle IAM de l'instance, jamais dans le dépôt.
- **Tout est en Terraform** (VPC, IAM, CloudFront, S3, Elastic Beanstalk, RDS, ECR), avec un état distant verrouillé. L'environnement se recrée avec `terraform apply` et se détruit à la fin de l'offre gratuite.
- **Prochaine étape** : remplacer Elastic Beanstalk par EKS (Kubernetes).

##### Pipeline CI/CD
<image src="/portfolio/assets/myua/cicd.png" width=700 center>

- **Tests par niveau** : lint et tests unitaires à chaque push, tests d'API et E2E Playwright sur chaque pull request, déploiement uniquement depuis `main`.
- **Fusion bloquée** si un check échoue.
- **Traçabilité** : chaque image Docker porte le SHA de son commit.
- **Conventional Commits**, un sujet par commit, et une spec écrite avant chaque changement de contrat entre le front et l'API.

### Fonctionnalités clés
##### Admission
<image src="/portfolio/assets/myua/home.png" width=400 center>
<image src="/portfolio/assets/myua/admissionprograms.png" width=400 center>

- Formulaire public en plusieurs étapes : 0 à 3 programmes, documents joints, téléphone international, 120 $ de frais par programme (paiement simulé).
- Chaque candidature a son propre statut, géré par une **machine à états** côté API :

<image src="/portfolio/assets/myua/admission.png" width=550 center>

- Page « Mes candidatures » : l'étudiant suit chaque programme et accepte ou décline chaque admission. L'espace étudiant s'ouvre dès qu'un programme est accepté.

##### Espace étudiant
<image src="/portfolio/assets/myua/studentspacedash.png" width=400 center><image src="/portfolio/assets/myua/studentspaceprofile.png" width=400 center>

- **Inscription aux cours par session**, sur le modèle québécois (Hiver, Été, Automne) : période d'inscription, abandon sans échec, verrouillage. Chaque refus a un message clair (conflit d'horaire, 5 cours maximum, inscriptions fermées…).
- Facturation par session, bulletin, cheminement, emploi du temps.
- Profil : l'étudiant gère ses coordonnées. L'état civil n'est corrigé que par le registrariat, comme dans une vraie université.

##### Espace professeur
<image src="/portfolio/assets/myua/professorspacedash.png" width=500 center>
<image src="/portfolio/assets/myua/professorspacestudentlist.png" width=500 center>

- Cours de la session, étudiants inscrits, saisie des notes (import CSV), emploi du temps de la session en cours, disponibilités des salles.

##### Espace administration
<image src="/portfolio/assets/myua/aspace1.png" width=500 center>
<image src="/portfolio/assets/myua/adminspacestudentslist.png" width=500 center>
<image src="/portfolio/assets/myua/adminspacesetcontracts.png" width=500 center>

- **Dossiers étudiants** : liste filtrée par état de dossier, faculté et département ; décision par candidature, avec motif en cas de refus ; aperçu sécurisé des documents.
- **Employés et contrats** : l'accès et le rôle d'un employé découlent de son contrat (voir plus bas). Écran d'attribution des contrats, suspension, titulaires de chaque poste.
- **Sessions et planning** : planning de l'établissement et de chaque salle, une session à la fois ; inscription hors délai par le personnel ; copie des séances d'une session à l'autre.
- Recherche sans accents, tri naturel (« INF2 » avant « INF10 ») et pagination sur toutes les listes longues.

### Points forts techniques
- **Le rôle vient du contrat, pas de la personne.** Chaque poste accorde un rôle. À la connexion, l'API vérifie la suspension, puis le contrat en cours (avec 30 jours de grâce après la fin) et en déduit le rôle. Un contrat terminé coupe l'accès sans intervention manuelle.

<image src="/portfolio/assets/myua/employee-access.png" width=700 center>

- **Sécurité** : session JWT dans un cookie HttpOnly, revalidée au chargement et synchronisée entre onglets ; vérification du propriétaire des données (un étudiant ne lit que les siennes) ; comptes démo en lecture seule ; limitation du nombre de requêtes par IP sur la connexion et l'inscription ; fichiers servis par une route authentifiée.
- **Erreurs prévisibles** : l'API renvoie un code métier (`SCHEDULE_CONFLICT`, `NO_ACTIVE_CONTRACT`…), le front le traduit en message clair. Les services front ne lèvent jamais d'exception, et un intercepteur unique gère l'expiration et la fin de session.
- **Configuration plutôt que code** : les dates de session viennent de la configuration (fuseau de Toronto) ; aucune année n'est codée en dur.

### Défis et apprentissages
- **Deux sources de vérité.** Au départ, le rôle d'un employé était stocké sur son compte, avec un drapeau « validé ». Rien ne le reliait à ses contrats. J'ai remplacé ces champs par un rôle **calculé** à partir du contrat en cours, et la validation par une **suspension**. Leçon : quand une valeur peut se déduire de données existantes, la déduire supprime toute une classe d'incohérences.
- **Un front et une API qui ne se parlaient pas sur AWS.** Deux distributions CloudFront, c'était deux domaines : erreurs CORS, contenu mixte HTTP/HTTPS, cookie bloqué. La solution, une seule distribution avec un routage par chemin, a réglé les trois problèmes d'un coup.
- **Des tests qui échouaient seulement en CI.** Deux cas : une pagination remise à zéro dans un `useEffect`, et un calendrier qui reprenait le focus via un `setTimeout`. Sur une machine rapide, tout passait ; sur un runner GitHub, l'action suivante était écrasée. Leçon : un test instable est souvent un vrai bug, qui ne se montre que sous charge.
- **Une CI cassée sans toucher à la config.** Une mise à jour silencieuse de Vite (autorisée par le `^` du `package.json`) est passée dans un commit de tests. La nouvelle version refusait un port mal lu qui était ignoré jusque-là. Leçon : relire le diff du lockfile et isoler les mises à jour de dépendances dans leur propre commit.

### Notes
<div style="color: #e53e3e; font-weight: 500; font-size: 0.9em; line-height: 1.5; border-left: 2px solid #e53e3e; padding-left: 15px; margin: 20px 0;">
  🔴 <strong>Premier chargement</strong><br/>
  La démo publique est hébergée sur des offres gratuites (Vercel, Render, Neon) qui se mettent en veille après inactivité. Le premier accès peut prendre environ 60 secondes, le temps de réveiller l'API et la base. Ensuite, l'application répond normalement.
</div>

<div style="color: #3b82f6; font-weight: 500; font-size: 0.9em; line-height: 1.5; border-left: 2px solid #3b82f6; padding-left: 15px; margin: 20px 0;">
  🔵 <strong>Démo en un clic</strong><br/>
  Sur les pages de connexion, choisissez un rôle (administrateur, directeur, secrétaire, professeur ou étudiant) : vous êtes connecté avec un compte de démonstration en lecture seule. Aucun identifiant à recopier. L'interface est en français.
</div>

<div style="font-size: 0.9em; line-height: 1.5; border-left: 2px solid #64748b; padding-left: 15px; margin: 20px 0;">
  📂 <strong>Code source et documentation</strong><br/>
  <a href="https://github.com/TesoroGild/MyUAAcademia">github.com/TesoroGild/MyUAAcademia</a> : architecture, pipeline, décisions techniques et configuration sont documentées dans le dossier <code>docs/</code>.
</div>
