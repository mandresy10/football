# BD-2 : Structure Firebase

> Base : Cloud Firestore · Authentification : Firebase Auth · Photos : Firebase Storage
> Les noms de champs sont en anglais (comme dans les types TypeScript), les explications en français.

---

## 1. Vue d'ensemble

```
users/{userId}
clubs/{clubId}
   ├── lineups/{lineupId}          (sous-collection)
   └── transactions/{transactionId} (sous-collection)
players/{playerId}
listings/{listingId}
```

Les **postes** et les **formations** ne sont pas des collections : ce sont des listes fixes dans le code (`constants/positions.ts` et `constants/formations.ts`). Cela évite des lectures inutiles et des données à maintenir.

### Pourquoi cette organisation
- **players et listings sont à la racine** : le marché doit pouvoir chercher des joueurs de tous les clubs et du système. Une sous-collection d'un club les rendrait inaccessibles d'un coup.
- **lineups et transactions sont des sous-collections du club** : on ne les lit que pour un seul club, et les règles de sécurité deviennent très simples.
- **Les capacités sont intégrées au joueur** (voir plus bas) : elles se lisent toujours avec lui.

---

## 2. Collection `users`

Identifiant du document : **l'identifiant Firebase Auth de l'utilisateur** (uid).

| Champ | Type | Obligatoire | Description |
|---|---|---|---|
| email | string | oui | Copie de l'email du compte |
| managerName | string | oui | Nom du manager |
| clubId | string | oui | Identifiant de son club |
| createdAt | timestamp | oui | Date de création du compte |

---

## 3. Collection `clubs`

Identifiant : généré automatiquement.

| Champ | Type | Obligatoire | Description |
|---|---|---|---|
| ownerId | string | oui | uid du propriétaire (lien vers `users`) |
| name | string | oui | Nom du club |
| logoUrl | string | non | Adresse du logo dans Storage |
| budget | number | oui | Budget actuel, **entier** (jamais négatif, RG-20) |
| activeLineupId | string | non | Composition active (une seule, RG-27) |
| createdAt | timestamp | oui | Date de création |

### Sous-collection `clubs/{clubId}/lineups` (compositions)

| Champ | Type | Obligatoire | Description |
|---|---|---|---|
| name | string | oui | Nom (ex. « Match domicile ») |
| formationCode | string | oui | Code de la formation (ex. « 4-3-3 ») |
| starters | array de maps | oui | Titulaires : chaque élément contient `slot` (number, 1 à 11) et `playerId` (string ou vide) |
| bench | array de string | oui | Identifiants des remplaçants (7 au maximum, RG-25) |
| playerIds | array de string | oui | Liste à plat de tous les joueurs placés (titulaires + banc) |
| createdAt | timestamp | oui | Date de création |

### Sous-collection `clubs/{clubId}/transactions` (historique)

| Champ | Type | Obligatoire | Description |
|---|---|---|---|
| type | string | oui | `purchase`, `sale` ou `creation` |
| playerId | string | oui | Joueur concerné |
| playerName | string | oui | Nom du joueur au moment de la transaction (pour l'affichage) |
| amount | number | oui | Montant, entier |
| createdAt | timestamp | oui | Date |

Les transactions ne sont jamais modifiées ni supprimées (RG-18).

---

## 4. Collection `players`

Identifiant : généré automatiquement.

| Champ | Type | Obligatoire | Description |
|---|---|---|---|
| clubId | string ou null | oui | Club propriétaire ; **null** pour un joueur du système (marché) |
| firstName | string | oui | Prénom |
| lastName | string | oui | Nom |
| age | number | oui | Entre 16 et 45 (RG-03) |
| nationality | string | non | Nationalité |
| preferredFoot | string | non | `left`, `right` ou `both` |
| photoUrl | string | non | Adresse de la photo dans Storage (image par défaut si vide) |
| price | number | oui | Prix, entier strictement positif (RG-06) |
| status | string | oui | `available`, `for_sale` ou `sold` |
| mainPosition | string | oui | Code du poste principal (ex. « DC ») |
| secondaryPositions | array de string | oui | 0 à 2 codes de poste, différents du principal |
| stats | map | oui | Les six capacités (voir ci-dessous) |
| overall | number | oui | Note globale calculée (voir remarque) |
| createdAt | timestamp | oui | Date de création |

### Le champ `stats` (entité CAPACITÉS)
Les capacités sont un **objet imbriqué** dans le joueur, avec six champs numériques entre 0 et 100 (RG-02) :
`pace`, `shooting`, `passing`, `dribbling`, `defending`, `physical`.

### Remarque sur `overall`
Le modèle conceptuel dit que la note est calculée, jamais saisie : c'est toujours vrai. Mais Firestore ne sait pas trier ni filtrer sur une valeur calculée à la volée. On **stocke donc une copie** de la note, recalculée par `logic/rating.ts` à chaque création ou modification de capacités ou de poste. C'est une donnée dérivée, jamais éditée à la main.

---

## 5. Collection `listings` (marché)

Identifiant : généré automatiquement.

| Champ | Type | Obligatoire | Description |
|---|---|---|---|
| playerId | string | oui | Joueur proposé |
| sellerClubId | string ou null | oui | Club vendeur ; **null** pour une annonce du système |
| askingPrice | number | oui | Prix demandé, entier |
| status | string | oui | `open`, `completed` ou `cancelled` |
| playerSummary | map | oui | Copie de l'essentiel du joueur : `name`, `photoUrl`, `overall`, `mainPosition`, `age` |
| listedAt | timestamp | oui | Date de mise en vente |

`playerSummary` permet d'afficher le marché **sans lire chaque joueur** un par un (moins de lectures, écran plus rapide).

---

## 6. Comment chaque association est représentée

| Association du MCD | Représentation Firebase |
|---|---|
| GÈRE (utilisateur - club) | `clubs.ownerId` = uid, et `users.clubId` pour le chemin inverse |
| POSSÈDE (club - joueur) | `players.clubId` |
| A (joueur - capacités) | objet `stats` dans le joueur |
| OCCUPE (joueur - poste) | `mainPosition` et `secondaryPositions` (codes de la liste fixe) |
| CRÉE (club - composition) | sous-collection `clubs/{clubId}/lineups` |
| UTILISE (composition - formation) | `lineups.formationCode` |
| PLACER (composition - joueur) | `starters` (avec numéro d'emplacement), `bench` et `playerIds` dans la composition |
| EFFECTUE (club - transaction) | sous-collection `clubs/{clubId}/transactions` |
| CONCERNE (transaction - joueur) | `transactions.playerId` |
| VEND (club - annonce) | `listings.sellerClubId` |
| PORTE SUR (annonce - joueur) | `listings.playerId` |

---

## 7. Fichiers dans Firebase Storage

| Contenu | Chemin |
|---|---|
| Photo d'un joueur | `players/{clubId}/{playerId}.jpg` |
| Logo d'un club | `clubs/{clubId}/logo.jpg` |

La base ne garde que l'**adresse** de l'image (`photoUrl`, `logoUrl`), jamais l'image elle-même. Taille maximale conseillée : 2 Mo, formats JPG et PNG (RG-05).

---

## 8. Opérations à faire en une seule fois (atomiques)

Ces opérations modifient plusieurs documents. Elles doivent **réussir toutes ensemble ou échouer toutes ensemble**, avec une transaction ou un batch Firestore :

- **Acheter** : vérifier le budget, débiter le club, passer `players.clubId` au nouveau club, fermer l'annonce, ajouter la transaction (RG-12, RG-13, RG-20).
- **Vendre** : créditer le club, passer le joueur en `sold` (ou retirer son `clubId`), retirer le joueur des compositions, ajouter la transaction (RG-13, RG-14).
- **Créer un club** à l'inscription : créer `users` et `clubs` ensemble avec le budget de départ (RG-34).

Le champ `playerIds` dans les compositions sert à retrouver rapidement toutes les compositions qui contiennent un joueur vendu, pour l'en retirer (RG-14).

---

## 9. Index et requêtes prévues

| Besoin | Requête | Index |
|---|---|---|
| Effectif d'un club trié par note | `players` où `clubId` = X, tri par `overall` | composite |
| Filtre par poste | `players` où `clubId` = X et `mainPosition` = Y | composite |
| Marché | `listings` où `status` = `open`, tri par `listedAt` | composite |
| Compositions contenant un joueur | `lineups` où `playerIds` contient X | simple |

Firebase propose de créer les index composites avec un lien dans l'erreur lors du premier essai.

---

## 10. Pour la suite (BD-3 : règles de sécurité)

- Un utilisateur ne lit et n'écrit que le club où `ownerId` est son uid (RG-33).
- Les joueurs et annonces sont lisibles par tous les connectés (marché), mais modifiables seulement par le club propriétaire.
- La suppression du compte doit effacer **aussi les sous-collections** (Firestore ne le fait pas automatiquement, RG-36).

---

## 11. Points ouverts

1. **Un seul club par utilisateur** : `users.clubId` suffit. Si un jour plusieurs clubs, il faudra une liste.
2. **Montants en entier** : on garde l'unité entière (par exemple en euros). Si vous voulez afficher en millions, c'est un choix d'affichage, pas de stockage.
3. **Marché du système** : si les annonces du système sont créées par un script, il faudra un moyen d'ajouter ces joueurs au départ (c'est le rôle du jeu de données de test, BD-4).