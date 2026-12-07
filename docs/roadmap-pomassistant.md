# Roadmap - PoMAssistant : CI/CD, sécurité et exploitation

Dernière mise à jour : 7 décembre 2026.

Objectif : héberger l'application **PoMAssistant** (Vue 3 / Vite / Supabase, écrite par un ami) sur le homelab, avec une chaîne CI/CD de bout en bout, sécurisée et supervisée. Mon rôle est d'héberger et d'industrialiser son cycle de vie, pas de la développer. Projet démarré le 19 octobre 2026, sur 6 mois dont 3 de travail effectif.

La roadmap de l'infrastructure (Proxmox, Kubernetes, DNS, etc.) est dans [ROADMAP.md](../ROADMAP.md).

Légende : `[x]` fait, `[~]` en cours ou partiel, `[ ]` prévu.

## Chaîne actuelle

```
Pull request vers main ou dev
   → job `changes` : n'exécute que les contrôles utiles selon les fichiers modifiés
   → scan du code (Trivy), tests (Vitest), construction de l'image sans publication, scan de l'image
   → analyse de sécurité du code (CodeQL)
   → vers dev uniquement : analyse SonarQube, Quality Gate bloquant

Push sur main ou dev
   → construction de l'image (sans publication), scan Trivy de l'image
   → publication sur GHCR seulement si le scan est vert (tag immuable AAAAMMJJ-HHMM-<sha court>)
   → commit GitOps dans homelab-devops (nouveau tag)
   → ArgoCD : mise à jour progressive, 2 réplicas, sans coupure
```

Le déploiement automatique ne concerne que l'environnement `dev` pour l'instant. La protection complète (`tests`, `image`, `analyze (javascript-typescript)`, `sonarqube`) est en place sur `dev` et sur `main`. SonarQube s'exécute sur les PR vers `dev` et vers `main`.

## État initial et cible

| Domaine | Avant | Cible | Outils |
|---|---|---|---|
| Hébergement | Plateforme Netlify | Cluster Kubernetes du homelab, application sur 2 réplicas | Kubernetes, Docker |
| Déploiement | Via Netlify, sans contrôle | CI/CD continue et automatique, chaque version reliée à son commit | GitHub Actions, ArgoCD (GitOps) |
| Environnements | Chez un hébergeur externe | Environnements de test (`dev`) et de production séparés | Environnements GitHub, Kubernetes |
| Tests | Aucun test automatisé | Tests unitaires lancés à chaque modification | Vitest dans le pipeline |
| Sécurité | Aucune analyse automatique (mesuré : 7 vulnérabilités de production, 0 secret) | Analyses de sécurité avant la mise en ligne | Détection de secrets, scan des dépendances et des images (Trivy), analyse statique du code (SonarQube, CodeQL), mise à jour automatique des dépendances (Renovate), Vault |
| Supervision | Pas de supervision propre | Métriques, logs, tableaux de bord | Prometheus, Grafana, Loki |
| Authentification | Utilisateurs créés à la main dans la base | Création d'utilisateurs, sessions sécurisées | Supabase Auth |
| Base de données | Supabase | Supabase, une base pour le test et une autre pour la production | Supabase, PostgreSQL |
| Haute disponibilité | Non | Application répliquée en production | PodDisruptionBudget |

L'état initial mesuré est détaillé dans `etat-initial-pomassistant.md`.

## Mois 1 - tests, analyses de sécurité, déploiement automatique

- [x] Déploiement automatique par tag immuable (la CI modifie le dépôt d'infrastructure, ArgoCD déploie)
- [x] État initial figé et mesuré (scan Trivy du dépôt non modifié)
- [x] Correction des dépendances (`npm audit fix`) ; 8 alertes MODERATE restantes acceptées et documentées
- [x] Scan du code et scan de l'image, bloquants sur CRITICAL
- [x] Action tierce épinglée sur le hash de son commit
- [x] Image durcie : utilisateur non root, capacités retirées, seccomp, limites de ressources, sondes
- [x] Contrôles sur pull request (scans, tests, construction sans publication)
- [x] Premiers tests unitaires (Vitest), job `tests` aux droits minimaux, exécuté avant la construction de l'image
- [x] Protection de branche sur `dev` : PR obligatoire, contrôles `tests`, `image`, `sonarqube` et `analyze (javascript-typescript)` obligatoires, sans contournement (blocage du bouton de fusion vérifié sur une vraie PR)
- [x] Protection de `main` : PR obligatoire, contrôles `tests`, `image`, `analyze (javascript-typescript)` et `sonarqube`, branche à jour avant fusion, sans contournement ; blocage du bouton de fusion vérifié sur une PR `dev` vers `main` (18 novembre)
- [x] Condition du job `sonarqube` corrigée : il était sauté sur les PR vers `main` (un contrôle sauté compte comme réussi, l'obligation ne vérifiait donc rien) ; correction fusionnée sur `dev`, puis vérifiée sur la PR `dev` vers `main`
- [x] Tests des composables `useSyncPairFilters`, `useSyncPairOrder`, `useMonthlyOrder` et `useMonthly`
- [~] Étendre les tests : compte à rebours (`useCountdown`) après extraction du calcul dans une fonction pure
- [x] SonarQube (Community Build) installé sur `gummi-workshop` (Docker Compose, PostgreSQL) ; premier scan manuel : 5 remarques d'accessibilité, aucune vulnérabilité
- [x] SonarQube dans la CI : job `sonarqube` sur les pull requests vers `dev`, Quality Gate bloquant ; accès au serveur privé par Tailscale (identité fédérée OIDC, nœud éphémère, accès limité au seul port de SonarQube)
- [x] CodeQL (analyse de sécurité du code JS/TS) en complément de SonarQube : workflow versionné `.github/workflows/codeql.yml`, sur push et PR vers `main` et `dev` plus une analyse hebdomadaire, contrôle obligatoire sur `dev` ; aucune alerte à ce jour
- [x] Sauvegarde de SonarQube planifiée chaque nuit (`cron`) et restauration testée (16 novembre)
- [x] Étape `curl` de diagnostic retirée du job `sonarqube`
- [x] Nettoyage de l'intégration SonarQube : ancienne identité Tailscale supprimée (18 novembre)
- [x] Contrôles adaptés à la nature de la modification : un job `changes` compare la PR à sa branche cible et publie trois indicateurs (`src`, `tests`, `image`) lus par des `if` sur les jobs et les étapes, jamais par un `paths:` au niveau du workflow (un job sauté compte comme réussi, un workflow qui ne démarre pas bloquerait la PR). Tout push sur `dev` ou `main` lance tout ; le scan de secrets et CodeQL ne sont jamais filtrés. Vérifié : une PR Renovate qui ne modifie que `package-lock.json` saute `sonarqube` et reste fusionnable
- [x] `changes` en contrôle obligatoire sur `dev` et `main` (s'il échouait, les jobs qui en dépendent seraient sautés et compteraient comme réussis)
- [~] Hook Git `pre-commit` (`.githooks/pre-commit`) : `vitest related` sur les fichiers de code du commit ; contournable (`--no-verify`), la CI reste la barrière
- Choix assumé : pas de `CODEOWNERS`, le dépôt n'a qu'un contributeur et GitHub n'autorise pas à approuver sa propre PR ; avec « sans contournement », la règle me bloquerait moi-même
- [ ] Corriger avec l'auteur les 5 remarques d'accessibilité relevées (champs de formulaire sans étiquette)
- [x] Scan de l'image **avant** sa publication : le job `image` construit sans publier (`load: true`), scanne avec Trivy, puis ne publie qu'ensuite (push uniquement) ; une image vulnérable n'atteint plus GHCR, vérifié de bout en bout sur `dev`
- [x] Mises à jour automatiques : Renovate (en remplacement de Dependabot), configuré sur la branche `dev` ; première PR fusionnée (épinglage des dépendances, #18) ; choix expliqué dans [renovate.md](notes/phase%208%20-%20pomassistant/renovate.md)
- [x] Renovate, moins de bruit : mises à jour `minor`, `patch`, `digest` et `pin` regroupées dans une seule PR ouverte le lundi avant 6 h (Europe/Paris), versions majeures en une PR par paquet, limite de 5 PR simultanées, notification e-mail des reviewers retirée ; les actions restent épinglées sur un hash de commit (`helpers:pinGitHubActionDigests`)
- [~] Première remise à niveau des dépendances en bloc : `npm update` (sans version majeure), `npm test` et `npm run build` en local, puis PR ; les majeures une par une
- [ ] Tester les mises à jour de Renovate sur les actions GitHub (`checkout@v4`, Node 20 en fin de support)
- [ ] Rapport de scan initial et documentation dans `docs/`

## Mois 2 - supervision, alertes, production en haute disponibilité

- [~] Stockage persistant pour la supervision (Prometheus, Loki)
- [ ] Alertes (Alertmanager) et tableaux de bord applicatifs : disponibilité, erreurs, temps de réponse
- [ ] Environnement `prod` : second projet Supabase, variables dédiées, mise à jour depuis `main`
- [ ] Application répliquée avec budget d'interruption (PodDisruptionBudget)
- [ ] Webhook pour une synchronisation immédiate (au lieu du polling toutes les 3 minutes)

## Mois 3 - évolutions, test de bout en bout, documentation

- [ ] Évolutions proposées à l'auteur par pull request (corrections repérées, ancien système de mots de passe à retirer)
- [ ] Test de bout en bout de la chaîne, du commit au pod
- [ ] Documentation finale et démonstration

## Suivi et points de vigilance

- Jetons `GITOPS_TOKEN` (limité au dépôt d'infrastructure) et `SONAR_TOKEN` (jeton d'analyse de projet), tous deux valables 90 jours : noter leur date de création et les renouveler à temps, sinon la CI ne pourra plus déployer ni analyser.
- GitHub rapproche les contrôles obligatoires par nom et par commit, pas par événement : un contrôle sauté compte comme réussi. Vérifier qu'un contrôle obligatoire s'exécute vraiment sur chaque type de PR.
- Les PR du même dépôt ne lancent pas toujours leurs workflows à l'ouverture : fermer puis rouvrir la PR les relance.
- `npm ci` exige un `package-lock.json` synchronisé avec `package.json` : relancer `npm install`, puis `npm ci` en local avant de pousser.
- Relire `git diff` avant chaque commit, surtout après un copier-coller, et vérifier la branche (`git branch --show-current`) : `dev` et `main` sont protégées, un commit fait dessus par erreur est rejeté au push.
- Vérifier régulièrement que les pods tournent avec le dernier tag et que les runs sur `dev` sont verts.

## Pistes plus lointaines

- Bot Discord dans un dépôt séparé, avec son propre déploiement, ses secrets dans Vault et sa supervision