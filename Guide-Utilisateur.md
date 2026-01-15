# Guide de Démarrage Utilisateur

Bienvenue dans l'**Outil de Suivi d'Occupation des Salles** ! Ce guide vous accompagnera pas à pas pour utiliser les principales fonctionnalités du logiciel.

---

## Prérequis

Avant de commencer, assurez-vous d'avoir :
- **Node.js** installé sur votre machine
- Les dépendances du projet installées

### Installation des dépendances

```bash
npm install
```

---

## Deux modes d'utilisation

Le logiciel offre **deux façons** d'interagir :

### 1. Mode Interactif (Menu)

Lancez simplement :

```bash
node index.js
```

Un menu interactif s'affiche, vous guidant à travers les options disponibles :

```
MENU PRINCIPAL - Que souhaitez-vous faire ?
  (F1) Rechercher des salles par cours
  (F2) Vérifier la capacité d'une salle
  (F3) Voir les créneaux libres d'une salle
  (F4) Trouver des salles libres (créneau)
  (F5) Exporter en iCalendar (.ics)
  (F6) Vérifier les conflits
  (F7) Statistiques d'occupation
  (F8) Classement des salles par capacité
  (CSV) Exporter les données en CSV
  ──────────────
  Quitter
```

Utilisez les flèches ↑↓ pour naviguer et Entrée pour sélectionner.

### 2. Mode Ligne de Commande

Pour un usage plus direct, utilisez les commandes CLI :

```bash
node index.js --help
```

---

## Fonctionnalités Principales

### F1 – Rechercher des salles par cours

**Objectif** : Trouver dans quelle(s) salle(s) se déroule un cours donné.

**Commande** :
```bash
node index.js search-rooms ME01
```

**Exemple de résultat** :
```
Salles pour le cours "ME01":
P104 - 30 lieux
B201 - 45 lieux
```

---

### F2 – Vérifier la capacité d'une salle

**Objectif** : Connaître le nombre de places disponibles dans une salle.

**Commande** :
```bash
node index.js room-capacity S101
```

**Exemple de résultat** :
```
Salle S101 a une capacité de 35 places
```

---

### F3 – Voir les créneaux libres d'une salle

**Objectif** : Visualiser la disponibilité d'une salle sur la semaine.

**Commande** :
```bash
node index.js free-slots S101
```

**Exemple de résultat** :
```
Légende : [====] Occupé / [....] Libre

L  : 08h [====....====....========....] 20h  10:00-12:00, 14:00-16:00
MA : 08h [........========............] 20h  08:00-10:00, 14:00-20:00
ME : 08h [........................====] 20h  08:00-18:00
J  : 08h [====....================....] 20h  10:00-12:00, 18:00-20:00
V  : 08h [............................] 20h  08:00-20:00
```

La frise visuelle permet de voir rapidement les plages occupées (rouge) et libres (vert).

---

### F4 – Trouver des salles libres pour un créneau

**Objectif** : Trouver toutes les salles disponibles à un moment précis.

**Commande** :
```bash
node index.js available-rooms 14:00 16:00 ME
```

**Paramètres** :
- `14:00` : Heure de début
- `16:00` : Heure de fin
- `ME` : Jour (L=Lundi, MA=Mardi, ME=Mercredi, J=Jeudi, V=Vendredi)

**Exemple de résultat** :
```
Toutes les salles disponibles de 14:00 à 16:00 le jour : ME
Salle P104
Salle B201
Salle C302
```

---

### F5 – Exporter un emploi du temps en iCalendar

**Objectif** : Générer un fichier `.ics` importable dans Google Calendar, Outlook, etc.

**Commande** :
```bash
node index.js generate-icalendar --courses ME01,GL02 --start 2025-01-06 --end 2025-02-01 --output mon_agenda.ics
```

**Options** :
| Option | Description | Exemple |
|--------|-------------|---------|
| `--courses` | Codes des cours (virgule) | `ME01,GL02,SY02` |
| `--start` | Date de début | `2025-01-06` |
| `--end` | Date de fin | `2025-02-01` |
| `--output` | Fichier de sortie | `agenda.ics` |

**Résultat** : Un fichier `mon_agenda.ics` prêt à être importé.

---

### F6 – Vérifier les conflits de planning

**Objectif** : Détecter les chevauchements de créneaux dans une même salle.

**Commande** :
```bash
node index.js check-conflicts
```

**Exemple de résultat** :
```
Données valides, aucune collision détectée
```

Ou en cas de conflit :
```
Salle P104, ME 10:00-12:00 chevauche 11:00-13:00
```

---

### F7 – Statistiques d'occupation des salles

**Objectif** : Obtenir le taux d'occupation de chaque salle.

**Commande** :
```bash
node index.js room-usage-stats
```

**Exemple de résultat** :
```
Statistiques sur l'occupation des salles
P104: 45.00% occupé
B201: 32.50% occupé
C302: 67.80% occupé

Taux d'occupation moyen: 48.43%
```

---

### F8 – Classement des salles par capacité

**Objectif** : Voir la répartition des salles selon leur capacité.

**Commande** :
```bash
node index.js rank-rooms
```

**Exemple de résultat** :
```
Classement des salles par capacité...
50 places: 3 salle(s)
40 places: 5 salle(s)
30 places: 8 salle(s)
25 places: 2 salle(s)
```

---

## Fonctionnalités Avancées

### Export CSV

**Objectif** : Exporter toutes les données en format tableur.

**Commande** :
```bash
node index.js export-csv --output export_edt.csv
```

---

### Trouver un créneau commun (Find Meeting)

**Objectif** : Trouver des créneaux où plusieurs groupes de cours sont libres.

**Commande** :
```bash
node index.js find-meeting GL02,SY02
```

---

### Salle de remplacement (Backup Room)

**Objectif** : Trouver rapidement une salle alternative si une salle devient indisponible.

**Commande** :
```bash
node index.js backup-room P104
```

**Exemple de résultat** :
```
Contexte : ME 10:00-12:00
3 alternatives trouvées :
Salle B201 (45 places)
Salle C302 (40 places)
Salle D101 (35 places)
```

---

## Conseils d'utilisation

1. **Utilisez le mode interactif** si vous débutez – il vous guide étape par étape
2. **Les jours s'écrivent** : `L` (Lundi), `MA` (Mardi), `ME` (Mercredi), `J` (Jeudi), `V` (Vendredi)
3. **Format des heures** : Toujours `HH:MM` (ex: `08:00`, `14:30`)
4. **Format des dates** : Toujours `AAAA-MM-JJ` (ex: `2025-01-15`)
5. **Codes cours** : Une liste de cours est proposée - il vous suffit d'en sélectionner un dans la liste
6. **Codes salles** : Une liste de salles est proposée - il vous suffit d'en sélectionner une dans la liste

---

## Aide rapide

```bash
# Afficher toutes les commandes disponibles
node index.js --help

# Afficher l'aide d'une commande spécifique
node index.js search-rooms --help
```

---

## Vérifier l'installation

Pour s'assurer que tout fonctionne :

```bash
npm test
```

Résultat attendu :
```
12 specs, 0 failures
```

---

**Bon travail avec l'Outil de Suivi d'Occupation des Salles !**
