# ⚽ Projet : Football Manager Mobile

> Application mobile de gestion d'équipe de football — Ionic Vue + TypeScript + Firebase
> Objectif : s'exercer et maîtriser le développement mobile (navigation, formulaires, caméra, base de données temps réel, authentification, état global).

---

## 1. Explication du sujet

Tu es **l'entraîneur-manager** d'un club. Tu disposes d'un **budget** et d'un **effectif** de joueurs. Chaque joueur possède une **fiche façon FIFA** : photo, nom, poste, prix, et des capacités notées de 0 à 100.

Tu peux :
- créer des joueurs (comme si tu les recrutais ou les scoutais) ;
- les acheter / les vendre pour faire évoluer ton budget ;
- composer ton équipe type sur un terrain, selon une formation ;
- voir la force de ton équipe par ligne (défense, milieu, attaque) et globalement.

**Intérêt pédagogique** : le projet couvre presque tout ce qu'une app mobile réelle doit savoir faire — CRUD, upload d'image, authentification, règles métier, calculs dérivés, écrans riches (terrain, cartes), gestion d'état, mode hors-ligne.

---

## 2. Vocabulaire et modèle de données (conceptuel)

| Entité | Rôle | Champs principaux |
|---|---|---|
| **Utilisateur / Manager** | Le propriétaire du club | nom, email, nom du club, budget, date de création |
| **Joueur** | Une fiche de joueur | nom, prénom, âge, nationalité, photo, poste principal, postes secondaires, pied fort, prix, statut, capacités |
| **Capacités** | Les notes du joueur | rythme, tir, passe, dribble, défense, physique (0–100) + note globale calculée |
| **Poste** | Position sur le terrain | code (GB, DC, DG, DD, MDC, MC, MOC, AG, AD, AC…), ligne (gardien / défense / milieu / attaque) |
| **Composition** | Équipe type enregistrée | nom, formation, joueurs placés par emplacement, remplaçants |
| **Transaction** | Historique achat / vente | joueur, type (achat/vente/création), montant, date |
| **Marché** | Joueurs disponibles à l'achat | joueur, prix demandé, vendeur (ou « système ») |

---

## 3. Les postes (référence)

| Ligne | Postes |
|---|---|
| Gardien | **GB** |
| Défense | **DG** (latéral gauche), **DC** (central), **DD** (latéral droit) |
| Milieu | **MDC** (défensif), **MC** (central), **MOC** (offensif), **MG**, **MD** |
| Attaque | **AG** (ailier gauche), **AD** (ailier droit), **BU** / **AC** (avant-centre) |

---

## 4. Liste des fonctionnalités (du début à la fin)

### Module A — Démarrage et authentification
1. **Écran d'accueil / onboarding** : 2-3 slides qui présentent l'app (première ouverture uniquement).
2. **Inscription** : email + mot de passe + nom du club.
3. **Connexion / déconnexion**.
4. **Mot de passe oublié** (envoi d'un email de réinitialisation).
5. **Connexion persistante** : l'utilisateur reste connecté à la réouverture de l'app.
6. **Création automatique du club** à l'inscription avec un budget de départ.

### Module B — Gestion des joueurs (cœur du projet)
7. **Créer un joueur** : formulaire complet (identité, poste, capacités, prix, photo).
8. **Ajouter une photo** : depuis la caméra ou la galerie, avec aperçu avant validation.
9. **Calcul automatique de la note globale** selon le poste (voir règles métier).
10. **Liste des joueurs** : affichage en cartes style FIFA ou en liste compacte (bascule possible).
11. **Fiche détaillée d'un joueur** : photo, note, capacités, graphique radar, poste, prix, valeur.
12. **Modifier un joueur** (capacités, photo, poste, prix).
13. **Supprimer / libérer un joueur** (avec confirmation).
14. **Recherche** par nom.
15. **Filtres** : par poste, par ligne, par fourchette de note, par fourchette de prix, par statut.
16. **Tri** : par note, prix, nom, âge, date d'ajout.
17. **Favoris** : marquer des joueurs à suivre.

### Module C — Marché des transferts
18. **Mettre un joueur en vente** (fixer un prix de vente).
19. **Vendre un joueur** : le prix est crédité au budget, le joueur quitte l'effectif.
20. **Marché** : liste des joueurs disponibles à l'achat.
21. **Acheter un joueur** : le prix est débité du budget, le joueur rejoint l'effectif.
22. **Historique des transactions** (achats, ventes, créations) avec date et montant.
23. **Estimation de valeur** : prix conseillé calculé selon la note, l'âge et le poste.
24. **Négociation simple** (optionnel) : proposer un prix inférieur, accepté ou refusé selon une règle.

### Module D — Composition d'équipe
25. **Choisir une formation** : 4-4-2, 4-3-3, 3-5-2, 4-2-3-1, 5-3-2…
26. **Vue terrain** : visualisation graphique des 11 emplacements.
27. **Placer un joueur sur un emplacement** (sélection depuis l'effectif, ou glisser-déposer).
28. **Retirer / remplacer un joueur** dans la composition.
29. **Banc de touche** : jusqu'à 7 remplaçants.
30. **Indicateur de poste adapté** : couleur verte (bon poste), orange (poste secondaire), rouge (hors poste).
31. **Sauvegarder plusieurs compositions** (ex. « Match domicile », « Défensive »).
32. **Composition automatique** (« Meilleur 11 ») : l'app propose la meilleure équipe possible.
33. **Validation de composition** : message d'erreur si l'équipe est incomplète ou invalide.

### Module E — Statistiques de l'équipe
34. **Moyenne par ligne** : défense, milieu, attaque (et gardien).
35. **Moyenne générale de l'équipe** (note globale du 11 titulaire).
36. **Tableau de bord** : budget, nombre de joueurs, valeur totale de l'effectif, meilleure note, âge moyen.
37. **Graphiques** : radar de l'équipe (défense / milieu / attaque), répartition des postes, évolution du budget.
38. **Meilleur joueur par ligne** mis en avant.
39. **Alertes de déséquilibre** : « Ton attaque est faible comparée à ta défense ».

### Module F — Profil et paramètres
40. **Profil du club** : nom, logo, couleurs.
41. **Budget** : consultation et historique.
42. **Thème clair / sombre**.
43. **Langue** (français / anglais, optionnel).
44. **Supprimer son compte et ses données**.

### Module G — Fonctionnalités avancées (bonus pour progresser)
45. **Mode hors-ligne** : consultation de l'effectif sans connexion, synchronisation au retour du réseau.
46. **Synchronisation temps réel** entre plusieurs appareils.
47. **Notifications** : « Ton joueur a été vendu », « Nouveau joueur sur le marché ».
48. **Comparateur de joueurs** : deux joueurs côte à côte avec leurs capacités.
49. **Évolution des joueurs** : entraînement qui augmente légèrement une capacité (coût en budget).
50. **Blessures / fatigue** (optionnel) : un joueur blessé ne peut pas être titulaire.
51. **Match simulé** (optionnel) : l'app compare deux équipes et donne un résultat selon les moyennes.
52. **Classement entre managers** (optionnel) : comparer sa note d'équipe avec les autres utilisateurs.
53. **Partage de composition** en image ou en lien.
54. **Export** de l'effectif (PDF ou image).

---

## 5. Règles de gestion métier (simples)

### 5.1 Joueur
- **RG-01** : Le nom et le prénom sont obligatoires.
- **RG-02** : Chaque capacité est un entier entre **0 et 100**.
- **RG-03** : L'âge doit être compris entre **16 et 45 ans**.
- **RG-04** : Un joueur a **un poste principal** obligatoire et jusqu'à **2 postes secondaires**.
- **RG-05** : La photo est **obligatoire** à la création (ou une image par défaut est utilisée). Taille limitée (ex. 2 Mo) et formats acceptés : JPG, PNG.
- **RG-06** : Le prix est un nombre **strictement positif**.
- **RG-07** : Un joueur a un statut : **Disponible**, **En vente**, **Blessé** (optionnel), **Vendu**.

### 5.2 Note globale
- **RG-08** : La note globale est **calculée automatiquement**, jamais saisie à la main.
- **RG-09** : Le calcul dépend du poste : un attaquant donne plus de poids au tir et au dribble, un défenseur à la défense et au physique, un milieu à la passe et au dribble, un gardien à ses capacités propres.
- **RG-10** : La note globale est arrondie à l'entier le plus proche (0–100).
- **RG-11** : Le prix suggéré augmente avec la note globale (croissance forte au-delà de 80) et diminue avec l'âge (au-delà de 30 ans).

### 5.3 Achat / vente
- **RG-12** : On ne peut **acheter** un joueur que si le **budget est suffisant**.
- **RG-13** : À l'achat, le budget diminue du prix ; à la vente, il augmente du prix.
- **RG-14** : Un joueur **vendu** est retiré de l'effectif **et de toute composition** qui le contient.
- **RG-15** : Un joueur **ne peut pas être vendu** s'il est impliqué dans une transaction en cours.
- **RG-16** : On ne peut pas vendre si l'effectif descendrait **en dessous de 11 joueurs** (minimum pour aligner une équipe) — règle ajustable.
- **RG-17** : L'effectif est limité à **un maximum de joueurs** (ex. 30).
- **RG-18** : Chaque achat/vente génère une **transaction historisée**, non modifiable.
- **RG-19** : Une **confirmation** est demandée avant toute vente ou suppression.
- **RG-20** : Le budget ne peut **jamais être négatif**.

### 5.4 Composition
- **RG-21** : Une composition contient **exactement 11 titulaires** pour être valide.
- **RG-22** : Il faut **exactement 1 gardien** parmi les titulaires.
- **RG-23** : Un joueur ne peut occuper **qu'un seul emplacement** dans une composition (pas de doublon).
- **RG-24** : Un joueur placé **hors de son poste** subit une **pénalité** sur sa note effective (ex. −10 sur un poste proche, −25 sur un poste éloigné ; un joueur de champ au poste de gardien est fortement pénalisé).
- **RG-25** : Le banc contient **au maximum 7 remplaçants**.
- **RG-26** : Un joueur **blessé** ne peut pas être titulaire (si cette fonction est activée).
- **RG-27** : L'utilisateur peut avoir **plusieurs compositions**, dont **une seule active** à la fois.
- **RG-28** : Changer de formation réinitialise les emplacements incompatibles, avec confirmation.

### 5.5 Moyennes de l'équipe
- **RG-29** : La moyenne d'une ligne (défense, milieu, attaque) est la **moyenne des notes effectives** des titulaires de cette ligne (pénalités de poste incluses).
- **RG-30** : La moyenne générale est la **moyenne des 11 titulaires** (ou une moyenne pondérée des lignes, au choix).
- **RG-31** : Si une ligne n'a aucun joueur, sa moyenne est **0** et un avertissement s'affiche.
- **RG-32** : Les moyennes sont **recalculées automatiquement** à chaque modification de la composition.

### 5.6 Compte et données
- **RG-33** : Chaque utilisateur ne voit et ne modifie **que ses propres données** (règles de sécurité côté base).
- **RG-34** : Un nouvel utilisateur démarre avec un **budget initial fixe** (ex. 50 M) et éventuellement un **effectif de départ**.
- **RG-35** : L'email doit être unique et le mot de passe d'au moins 6 caractères.
- **RG-36** : La suppression du compte supprime aussi **toutes ses données** (joueurs, compositions, transactions, photos).

---

## 6. Parcours utilisateur type

1. L'utilisateur s'inscrit et nomme son club → reçoit son budget de départ.
2. Il crée ses premiers joueurs avec photo, poste et capacités.
3. Il consulte son effectif, filtre et trie.
4. Il choisit une formation et place ses 11 titulaires sur le terrain.
5. Il lit les moyennes défense / milieu / attaque et repère le point faible.
6. Il va sur le marché, achète un joueur pour renforcer la ligne faible.
7. Il vend un joueur surnuméraire pour récupérer du budget.
8. Il sauvegarde sa composition et consulte son tableau de bord.

---

## 7. Ordre de développement conseillé (par étapes)

| Étape | Contenu | Compétence travaillée |
|---|---|---|
| **1** | Authentification + navigation par onglets | Routage, auth Firebase |
| **2** | CRUD joueurs sans photo | Formulaires, validation, base de données |
| **3** | Photo (caméra / galerie + stockage) | Plugins natifs, stockage de fichiers |
| **4** | Calcul de la note globale + fiche détaillée | Logique métier, composants |
| **5** | Recherche, filtres, tri | Manipulation de listes |
| **6** | Budget, vente, achat, historique | Règles métier, cohérence des données |
| **7** | Composition + vue terrain | UI complexe, interactions |
| **8** | Moyennes et tableau de bord | Calculs dérivés, graphiques |
| **9** | Règles de sécurité de la base | Sécurité, droits d'accès |
| **10** | Bonus : hors-ligne, notifications, match simulé | Fonctions avancées |

---

## 8. Idées complémentaires (au cas où)

- **Rareté des cartes** : bronze / argent / or / légende selon la note, avec un design différent.
- **Générateur de joueur aléatoire** pour remplir rapidement le marché.
- **Contrats** : durée limitée, salaire à payer chaque « saison ».
- **Saisons** : progression du club, objectifs et récompenses.
- **Scouting** : dépenser du budget pour découvrir des jeunes talents.

---

## 9. Autre projet possible (si tu veux comparer)

Ton idée est **déjà très bonne** pour s'exercer : elle réunit formulaires, images, base de données, règles métier et écrans riches. Je ne vois pas d'alternative *largement* meilleure. Deux variantes proches, selon ce que tu veux travailler :

- **Application de suivi sportif / coaching** (séances, présences, progression des joueurs d'un vrai club) : plus réaliste et utile, mais moins ludique.
- **Gestionnaire de cartes à collectionner** (même structure : fiches, notes, échanges, collection) : très proche techniquement, avec un thème au choix.

Mon avis : **reste sur le projet football**, il est motivant et complet.

---

## 10. Points à décider avant de commencer

1. Le **marché** est-il alimenté par le système (joueurs générés) ou par **d'autres utilisateurs** (multijoueur) ?
2. Veux-tu des **pénalités de poste** ou un placement libre ?
3. Le **budget** est-il fixe ou évolue-t-il (revenus de matchs, sponsors) ?
4. Souhaites-tu un **mode solo** uniquement, ou un **classement** entre managers ?
