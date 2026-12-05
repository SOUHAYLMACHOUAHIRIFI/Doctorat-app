# Diagrammes d’activité — GCD USMBA

Ce dossier regroupe quatre diagrammes d’activité visuels au format **SVG**, conçus à partir de l’interface React, des contrôleurs/services backend, des règles RBAC et des types du projet Doctorat-app.

Les fichiers SVG sont autonomes, zoomables et affichables directement par GitHub. Ils représentent les parcours fonctionnels de quatre espaces d’interface, et non une simple liste de cas d’utilisation.

## 1. Candidat / Doctorant

![Diagramme d’activité Candidat et Doctorant](./01-candidat-doctorant.svg)

[Ouvrir le diagramme Candidat / Doctorant](./01-candidat-doctorant.svg)

Parcours couvert : profil et dépôt des quatre pièces obligatoires, consultation des sujets, candidature, suivi des avis et décision CED. Le profil Doctorant utilise le même espace visuel et dispose en plus du dépôt du rapport d’activité pour la réinscription annuelle.

## 2. Directeur de thèse

![Diagramme d’activité Directeur de thèse](./02-directeur-these.svg)

[Ouvrir le diagramme Directeur de thèse](./02-directeur-these.svg)

Parcours couvert : proposition et mise à jour des sujets, consultation des candidatures associées à ses sujets, examen des pièces, avis pédagogique (favorable, à corriger ou défavorable), puis avis sur les rapports de réinscription.

## 3. Directeur de structure / CED

![Diagramme d’activité Directeur de structure](./03-directeur-structure.svg)

[Ouvrir le diagramme Directeur de structure / CED](./03-directeur-structure.svg)

Parcours couvert : examen des sujets, approbation/rejet et visa, examen des candidatures du périmètre, validation au niveau structure, décision finale (admis, liste d’attente ou refusé) et validation CED des réinscriptions.

## 4. Administrateur système

![Diagramme d’activité Administrateur](./04-administrateur-systeme.svg)

[Ouvrir le diagramme Administrateur système](./04-administrateur-systeme.svg)

Parcours couvert : gestion des comptes, attribution des rôles, activation/désactivation, réinitialisation des mots de passe, consultation des indicateurs, paramétrage de la plateforme et audit.

## Références de code consultées

- `src/App.tsx` — routage des quatre espaces selon le rôle.
- `src/components/CandidateView.tsx` — profil candidat/doctorant, pièces, catalogue, candidatures et réinscriptions.
- `src/components/SupervisorView.tsx` — sujets, candidatures et demandes de réinscription côté encadrant.
- `src/components/StructureDirectorView.tsx` — visa des sujets, suivi des dossiers, résultats, liste d’attente et statistiques.
- `src/components/AdminDashboard.tsx` — utilisateurs, RBAC, données, paramètres et audit.
- `backend/src/controllers/` et `backend/src/services/` — règles métier des candidatures, documents, sujets, réinscriptions et administration.
- `backend/src/middlewares/rbacMiddleware.ts` et `backend/src/config/constants.ts` — contrôle d’accès et rôles.

## Précisions de modélisation

- L’interface regroupe **CANDIDATE et DOCTORANT** dans le même espace Candidat ; les démarches de candidature initiale et de réinscription sont toutefois distinctes.
- Les rôles techniques `CED`, `CED_ADMIN` et `STRUCTURE_DIRECTOR` sont orientés vers l’espace Structure/CED selon les conditions de routage de `src/App.tsx`.
- `ADMIN` et `SYSTEM_ADMIN` partagent le tableau de bord d’administration.
- Le système contient des contrôles de périmètre et des rôles RBAC côté serveur ; les diagrammes synthétisent les parcours visibles et les principales transitions métier.
- Les diagrammes ne représentent pas chaque écran secondaire ni chaque endpoint technique : ils privilégient la compréhension des processus métier.

---
**Projet :** GCD USMBA — Plateforme de Gestion du Cycle Doctoral  
**Dépôt :** [Doctorat-app](https://github.com/SOUHAYLMACHOUAHIRIFI/Doctorat-app)
