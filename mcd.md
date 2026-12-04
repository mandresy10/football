# BD-1 : Modèle conceptuel de données

> Projet : Football Manager Mobile (Ionic Vue + TypeScript + Firebase)
> Périmètre : parties essentielles uniquement (bonus exclus)

---

## 1. Vue d'ensemble

```
 UTILISATEUR ──GÈRE (1,1)──(1,1)── CLUB
                                    │
        ┌───────────────┬───────────┼───────────────┬───────────────┐
     POSSÈDE          CRÉE      EFFECTUE          VEND
        │               │           │               │
        ▼               ▼           ▼               ▼
     JOUEUR ◄──PLACER── COMPOSITION  TRANSACTION   ANNONCE
      │  │                  │           │               │
      │  │                UTILISE       └─ CONCERNE ──► JOUEUR
      │  │                  ▼                           ▲
      │  │              FORMATION        ANNONCE ─ PORTE SUR ─┘
      │  │
      │  └── A ──► CAPACITÉS (1 pour 1)
      │
      └── OCCUPE ──► POSTE (principal : 1, secondaires : 0 à 2)
```

---

## 2. Entités et attributs

### UTILISATEUR (le compte de connexion)
- id
- email
- nom du manager
- date de création

### CLUB (ce que gère l'utilisateur)
- id
- id du propriétaire (lien vers l'utilisateur)
- nom du club
- logo
- budget
- date de création

### JOUEUR
- id
- nom, prénom
- âge
- nationalité
- pied fort
- photo
- prix
- statut : Disponible / En vente / Vendu
- date de création
- note globale : **calculée**, jamais saisie (RG-08)

### CAPACITÉS (une fiche par joueur)
- id
- rythme, tir, passe, dribble, défense, physique (chacune de 0 à 100)

### POSTE (liste fixe)
- code : GB, DG, DC, DD, MDC, MC, MOC, MG, MD, AG, AD, AC
- libellé
- ligne : Gardien / Défense / Milieu / Attaque

### FORMATION (liste fixe)
- code : 4-4-2, 4-3-3, 3-5-2…
- nombre de défenseurs, de milieux, d'attaquants

### COMPOSITION (équipe type enregistrée)
- id
- nom
- active (oui / non)
- date de création

### TRANSACTION (historique, non modifiable)
- id
- type : Achat / Vente / Création
- montant
- date

### ANNONCE (joueur proposé sur le marché)
- id
- prix demandé
- date de mise en vente
- statut : Ouverte / Conclue / Annulée

---

## 3. Associations et cardinalités

| Association | Entité 1 | Entité 2 | Lecture |
|---|---|---|---|
| **GÈRE** | UTILISATEUR (1,1) | CLUB (1,1) | Un utilisateur gère exactement un club ; un club a un seul propriétaire |
| **POSSÈDE** | CLUB (0,N) | JOUEUR (0,1) | Un club possède plusieurs joueurs ; un joueur appartient à au plus un club (0 pour un joueur du système) |
| **A** | JOUEUR (1,1) | CAPACITÉS (1,1) | Un joueur a exactement une fiche de capacités |
| **OCCUPE (principal)** | JOUEUR (1,1) | POSTE (0,N) | Un joueur a un poste principal obligatoire |
| **OCCUPE (secondaire)** | JOUEUR (0,2) | POSTE (0,N) | Un joueur a jusqu'à 2 postes secondaires (RG-04) |
| **CRÉE** | CLUB (0,N) | COMPOSITION (1,1) | Une composition appartient à un seul club |
| **UTILISE** | COMPOSITION (1,1) | FORMATION (0,N) | Une composition suit une formation |
| **PLACER** | COMPOSITION (0,N) | JOUEUR (0,N) | Un joueur peut figurer dans plusieurs compositions, une seule fois dans chacune (RG-23) |
| **EFFECTUE** | CLUB (0,N) | TRANSACTION (1,1) | Une transaction est faite par un club |
| **CONCERNE** | TRANSACTION (1,1) | JOUEUR (0,N) | Une transaction porte sur un joueur ; un joueur peut en avoir plusieurs |
| **VEND** | CLUB (0,N) | ANNONCE (0,1) | Une annonce a un club vendeur, ou aucun si elle vient du système |
| **PORTE SUR** | ANNONCE (1,1) | JOUEUR (0,N) | Une annonce propose un joueur ; un joueur peut être remis en vente plus tard |

### Attributs portés par l'association PLACER
- numéro d'emplacement sur le terrain (1 à 11 pour les titulaires)
- rôle : titulaire ou remplaçant
- ordre sur le banc (1 à 7)

---

## 4. Contraintes à respecter

- Un joueur « En vente » a exactement une annonce ouverte.
- Un joueur « Vendu » n'apparaît plus dans l'effectif ni dans les compositions (RG-14).
- Il n'y a qu'une seule composition **active** par club (RG-27).
- Le budget d'un club ne peut jamais être négatif (RG-20).
- Le budget de départ est attribué à la **création du club** (RG-34).
- Le poste secondaire d'un joueur ne peut pas être son poste principal.
- Une composition valide a 11 titulaires dont 1 gardien (RG-21, RG-22) et 7 remplaçants au maximum (RG-25).
- Les attributs calculés (note globale, moyennes de ligne et générale) ne sont pas stockés : ils se calculent dans le code.

---

## 5. Choix retenus

1. **CLUB séparé de UTILISATEUR** : le club garde l'identifiant de son propriétaire.
2. **CAPACITÉS** : entité séparée, liée en 1 pour 1 au joueur.
3. **Marché** : un joueur peut venir du système (sans club) ou d'un club.
4. **FORMATION** : entité du modèle, mais pourra rester une simple liste dans le code (`constants/formations.ts`) sans collection en base.

## 6. Points encore ouverts

- Capacités propres au gardien (plongeon, arrêts, jeu au pied) : à ajouter ou non.
- Marché alimenté par le système seulement, ou aussi par d'autres clubs.