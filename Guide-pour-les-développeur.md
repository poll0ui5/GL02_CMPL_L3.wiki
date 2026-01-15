# Guide Developpeur - Maintenance et Evolution

Guide pour les developpeurs qui maintiendront le code de l'Outil de Suivi d'Occupation des Salles.

---

## Table des matieres

1. [Architecture globale](#architecture-globale)
2. [Description des modules](#description-des-modules)
3. [Conventions de code](#conventions-de-code)
4. [Tests](#tests)
5. [Pistes d'evolution](#pistes-devolution)
6. [Points d'attention](#points-dattention)

---

## Architecture globale

Architecture en couches :

```
index.js           --> Interface CLI (Caporal.js + Inquirer)
     |
ScheduleService    --> Logique metier (F1-F10)
     |
CruParser          --> Parsing fichiers CRU + export iCalendar
     |
Slot / SlotSet     --> Modeles de donnees
     |
data/*.cru         --> Fichiers sources
```

**Principes :** Separation des responsabilites, injection de dependances, immutabilite partielle.

---

## Description des modules

### Slot.js

Represente un creneau horaire :

| Propriete | Description |
|-----------|-------------|
| `courseCode` | Code du cours (ME01, GL02) |
| `lessonType` | CM, TD, TP |
| `capacity` | Capacite de la salle |
| `day` | L, MA, ME, J, V |
| `startTime` / `endTime` | Heures (HH:MM) |
| `room` | Code salle |

**Methodes :** `equalsSlot()`, `overlapsSlot()`, `compareSlot()`

### SlotSet.js

Collection de Slot avec unicite. Methodes : `add()`, `remove()`, `filter()`, `toArray()`

### CruParser.js

Parse les fichiers `.cru` et exporte en iCalendar (RFC 5545).

**Format CRU :** `1,D1,P=24,H=ME 16:00-18:00,F1,S=S104//`

**Mapping :** C* -> CM, D* -> TD, T* -> TP

### ScheduleService.js

| Methode | Fonction |
|---------|----------|
| `searchRoomsByCourse()` | F1 - Salles par cours |
| `getRoomCapacity()` | F2 - Capacite salle |
| `getFreeSlotsForRoom()` | F3 - Creneaux libres |
| `getAvailableRooms()` | F4 - Salles libres |
| `generateICalendar()` | F5 - Export iCal |
| `checkConflicts()` | F6 - Conflits |
| `getRoomUsageStats()` | F7 - Statistiques |
| `rankRoomsByCapacity()` | F8 - Classement |
| `generateCSV` | CSV - Export CSV|

### index.js

Interface CLI avec Caporal.js et menu interactif Inquirer.

---

## Conventions de code

- **Classes** : PascalCase (`ScheduleService`)
- **Methodes** : camelCase (`getRoomCapacity`)
- **Constantes** : UPPER_SNAKE_CASE (`DAY_CODES`)
- **Heures** : `HH:MM` / **Jours** : `L`, `MA`, `ME`, `J`, `V` / **Dates** : `AAAA-MM-JJ`

---

## Tests

Lancer : `npm test`

Fichiers dans `spec/` : `parser_syntactic_spec.js`, `parser_semantic_spec.js`

---

## Pistes d'evolution

### 1. Base de donnees
Integrer SQLite pour eviter de relire les fichiers a chaque requete.

### 2. API REST
Exposer les fonctions via Express.js :
```
GET /api/rooms/:course
GET /api/rooms/:room/capacity
GET /api/conflicts
```

### 3. Interface Web
Dashboard avec React/Vue.js + FullCalendar.

### 4. Import multi-format
Supporter CSV, Excel, Google Calendar.

### 5. Gestion des reservations
Reservation de salles avec authentification.

---

## Points d'attention

### Regex du parseur

Si le format CRU evolue, adapter la regex dans `CruParser.js`.

### Constantes en dur

```javascript
const OPEN_MINUTES = 8 * 60;   // 08:00
const CLOSE_MINUTES = 20 * 60; // 20:00
```

### Dependances principales

| Package | Usage |
|---------|-------|
| `@caporal/core` | CLI |
| `inquirer` | Menu interactif |
| `colors` | Affichage colore |

---

## Contact

Issues : https://github.com/poll0ui5/GL02_CMPL_L3/issues
