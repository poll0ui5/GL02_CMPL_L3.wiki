# Guide Developpeur - Maintenance et Evolution

Ce document est destine aux developpeurs qui auront a maintenir et faire evoluer le code de l'Outil de Suivi d'Occupation des Salles.

---

## Table des matieres

1. [Architecture globale](#architecture-globale)
2. [Description des modules](#description-des-modules)
3. [Flux de donnees](#flux-de-donnees)
4. [Conventions de code](#conventions-de-code)
5. [Ajouter une nouvelle fonctionnalite](#ajouter-une-nouvelle-fonctionnalite)
6. [Tests](#tests)
7. [Pistes d'evolution a moyen terme](#pistes-devolution-a-moyen-terme)
8. [Points d'attention](#points-dattention)

---

## Architecture globale

Le projet suit une architecture en couches separant clairement les responsabilites :

```
+------------------+
|    index.js      |  <-- Interface CLI (Caporal.js + Inquirer)
+------------------+
         |
         v
+------------------+
| ScheduleService  |  <-- Logique metier (F1-F10)
+------------------+
         |
         v
+------------------+
|   CruParser      |  <-- Parsing des fichiers CRU + export iCalendar
+------------------+
         |
         v
+------------------+
|  Slot / SlotSet  |  <-- Modeles de donnees (Type Creneau)
+------------------+
         |
         v
+------------------+
|    data/*.cru    |  <-- Fichiers sources (emplois du temps)
+------------------+
```

### Principes appliques

- **Separation des responsabilites** : chaque module a un role unique
- **Injection de dependances** : ScheduleService recoit le chemin des donnees
- **Immutabilite partielle** : SlotSet retourne de nouvelles instances lors des filtres

---

## Description des modules

### Slot.js - Modele de creneau

Represente un creneau horaire unique avec les proprietes :

| Propriete | Type | Description |
|-----------|------|-------------|
| `courseCode` | string | Code du cours (ex: ME01, GL02) |
| `lessonType` | string | Type de seance : CM, TD, TP |
| `capacity` | number | Capacite de la salle |
| `day` | string | Jour : L, MA, ME, J, V |
| `startTime` | string | Heure debut (HH:MM) |
| `endTime` | string | Heure fin (HH:MM) |
| `room` | string | Code salle (4 caracteres) |
| `subgroup` | string | Sous-groupe (ex: F1) |
| `groupIndex` | number | Index du groupe |

**Methodes cles :**

```javascript
equalsSlot(anotherSlot)   // Egalite stricte de tous les champs
overlapsSlot(anotherSlot) // Chevauchement (meme jour + salle + temps)
compareSlot(anotherSlot)  // Tri chronologique (jour puis heure)
getStartMinutes()         // Conversion heure -> minutes
getEndMinutes()           // Conversion heure -> minutes
```

### SlotSet.js - Ensemble de creneaux

Collection de `Slot` avec garantie d'unicite.

**Methodes :**

```javascript
SlotSet.empty()           // Factory : nouvel ensemble vide
add(slot)                 // Ajoute si non present
remove(slot)              // Retire un creneau
contains(slot)            // Test de presence
filter(predicate)         // Filtre avec predicat
sort()                    // Tri chronologique
toArray()                 // Conversion en tableau
```

### CruParser.js - Parseur de fichiers CRU

Parse les fichiers `.cru` et genere des exports iCalendar.

**Fonctionnement du parsing :**

1. Lit ligne par ligne
2. Detecte les en-tetes de cours (`+CODE`)
3. Parse les lignes de creneaux avec regex
4. Ignore les lignes invalides (header, footer, exemples)

**Format d'une ligne CRU :**
```
1,D1,P=24,H=ME 16:00-18:00,F1,S=S104//
```

**Mapping des types :**
- `C*` -> CM (Cours Magistral)
- `D*` -> TD (Travaux Diriges)
- `T*` -> TP (Travaux Pratiques)

**Export iCalendar :**
- Conforme RFC 5545
- Genere VEVENT pour chaque occurrence
- Gere la repetition sur une periode donnee

### ScheduleService.js - Service metier

Implemente toutes les fonctionnalites F1 a F10.

| Methode | Fonction | Retour |
|---------|----------|--------|
| `getAllSlots()` | Charge tous les fichiers CRU | SlotSet |
| `searchRoomsByCourse(code)` | F1 - Salles par cours | [{room, capacity}] |
| `getRoomCapacity(room)` | F2 - Capacite d'une salle | number |
| `getFreeSlotsForRoom(room)` | F3 - Creneaux libres | {jour: [{start, end}]} |
| `getAvailableRooms(start, end, day)` | F4 - Salles libres | string[] |
| `generateICalendar(options)` | F5 - Export iCal | string |
| `checkConflicts()` | F6 - Verification conflits | [{room, day, slot1, slot2}] |
| `getRoomUsageStats()` | F7 - Statistiques | {perRoom, average} |
| `rankRoomsByCapacity()` | F8 - Classement | [{capacity, roomsCount}] |
| `generateCSV()` | Export CSV | string |
| `findCommonFreeSlots(courses)` | F9 - Creneaux communs | string[] |
| `findBackupRoom(room)` | F10 - Salle alternative | {original, candidates, context} |

### index.js - Interface CLI

Utilise **Caporal.js** pour les commandes et **Inquirer** pour le mode interactif.

**Structure :**
- Definition des commandes CLI
- Mode interactif avec menu
- Gestion des erreurs et affichage colore

---

## Flux de donnees

```
Fichiers CRU (data/**/edt.cru)
        |
        v
[CruParser.parse()]
        |
        v
     SlotSet
        |
        v
[ScheduleService.*()]
        |
        v
   Resultat JSON
        |
        v
[index.js - affichage]
        |
        v
    Terminal
```

---

## Conventions de code

### Nommage

- **Classes** : PascalCase (`ScheduleService`, `SlotSet`)
- **Methodes** : camelCase (`getRoomCapacity`, `overlapsSlot`)
- **Constantes** : UPPER_SNAKE_CASE (`DAY_CODES`, `OPEN_MINUTES`)
- **Fichiers** : PascalCase pour les classes, lowercase pour les utilitaires

### Format des donnees

- **Heures** : toujours `HH:MM` (ex: `08:00`, `14:30`)
- **Jours** : codes courts `L`, `MA`, `ME`, `J`, `V`
- **Dates** : format ISO `AAAA-MM-JJ`

### Gestion des erreurs

- Lancer des `Error` avec messages explicites en francais
- Valider les entrees dans les methodes publiques
- Logger les erreurs de parsing en mode debug

---



## Pistes d'evolution a moyen terme

### 1. Base de donnees

**Probleme actuel** : Les donnees sont relues a chaque requete depuis les fichiers CRU.

**Solution proposee** :
- Integrer SQLite ou une base NoSQL (ex: NeDB)
- Indexer par salle, cours, jour pour des requetes rapides
- Ajouter une commande `sync` pour recharger les fichiers

**Fichiers impactes** : `ScheduleService.js`, nouveau `Database.js`

### 2. API REST

**Objectif** : Permettre l'integration avec d'autres applications.

**Technologies suggerees** :
- Express.js ou Fastify
- Endpoints RESTful pour chaque fonction F1-F10

**Structure proposee** :
```
GET /api/rooms/:course          # F1
GET /api/rooms/:room/capacity   # F2
GET /api/rooms/:room/free       # F3
GET /api/rooms/available        # F4
POST /api/export/icalendar      # F5
GET /api/conflicts              # F6
GET /api/stats                  # F7
GET /api/rooms/ranked           # F8
```

### 3. Interface Web

**Objectif** : Dashboard visuel pour les utilisateurs non-techniques.

**Stack suggere** :
- Frontend : React ou Vue.js
- Visualisation : Chart.js ou D3.js pour les graphiques d'occupation
- Calendrier : FullCalendar pour afficher les creneaux

### 4. Notifications et alertes

**Cas d'usage** :
- Alerte quand une salle devient surchargee
- Notification de conflit detecte
- Rappel avant un cours

**Implementation** :
- Cron job pour verification periodique
- Integration email ou Slack

### 5. Import multi-format

**Formats a supporter** :
- CSV personnalise
- Excel (.xlsx)
- Google Calendar API
- Microsoft Graph API (Outlook)

**Approche** :
- Creer une interface `DataImporter`
- Implementer un adaptateur par format

### 6. Gestion des reservations

**Objectif** : Permettre la reservation de salles en temps reel.

**Fonctionnalites** :
- Authentification utilisateur
- Reservation avec validation
- Historique des reservations
- Annulation et modification

### 7. Optimisation des performances

**Ameliorations possibles** :
- Cache en memoire pour les requetes frequentes
- Lazy loading des fichiers CRU
- Pagination des resultats volumineux

### 8. Internationalisation (i18n)

**Objectif** : Support multilingue (francais, anglais).

**Implementation** :
- Fichiers de traduction JSON
- Bibliotheque i18n-js ou similaire

---

## Points d'attention

### Regex du parseur

La regex de parsing dans `CruParser.js` est stricte :

```javascript
/^(\d+)\s*,\s*([A-Za-z]+\d+)\s*,\s*P=\s*(\d{1,3})\s*,\s*H=\s*(L|MA|ME|J|V)\s+(\d{1,2}:\d{2})-(\d{1,2}:\d{2})\s*,\s*([A-Za-z]\d)\s*,\s*S=\s*([A-Za-z0-9]{4})\/\/\s*$/
```

Si le format CRU evolue, cette regex devra etre adaptee.

### Constantes temporelles

```javascript
const OPEN_MINUTES = 8 * 60;   // 08:00
const CLOSE_MINUTES = 20 * 60; // 20:00
const TOTAL_AVAILABLE_HOURS = 60; // 12h x 5 jours
```

Ces valeurs sont codees en dur. Envisager de les rendre configurables.

### Gestion des erreurs

Les erreurs sont lancees avec des messages en francais. Pour l'i18n future, centraliser les messages dans un fichier dedie.

### Dependances critiques

| Package | Usage | Attention |
|---------|-------|-----------|
| `@caporal/core` | CLI | Version 3.x requise |
| `inquirer` | Menu interactif | API asynchrone |
| `colors` | Affichage colore | Modifie String.prototype |
| `vega` / `vega-lite` | Graphiques | Poids important |

---

## Contact

Pour toute question technique, ouvrir une issue sur le repository :
https://github.com/poll0ui5/GL02_CMPL_L3/issues
