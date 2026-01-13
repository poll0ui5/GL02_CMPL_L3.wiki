## 📖 Guide Utilisateur - Suivi d’Occupation des Salles

Ce guide détaille l'installation, la configuration et l'utilisation de l'outil de gestion des emplois du temps (GL02).

## 📑 Sommaire
- [1. Installation et Configuration](#1-installation-et-configuration)
- [2. Mode d'emploi](#2-mode-demploi)
- [3. Référence des Commandes](#3-référence-des-commandes)
  - [Consultation (F1-F4)](#consultation-f1-f4)
  - [Export et Planification (F5, F9, F10)](#export-et-planification-f5-f9-f10)
  - [Administration et Analyse (F6-F8)](#administration-et-analyse-f6-f8)
- [4. FAQ et Dépannage](#4-faq-et-dépannage)

---

## 1. Installation et Configuration

### Prérequis
* **Node.js** (v14+ recommandé)
* **npm** (généralement inclus avec Node.js)

### Initialisation
1. Clonez le dépôt sur votre machine.
2. Installez les dépendances via le terminal :
   ```bash
   npm install
   ```

## 2. Mode d'emploi

Il existe deux manières d'interagir avec l'application : via un menu visuel (recommandé pour les débutants) ou via des commandes directes dans le terminal (pour une utilisation rapide).

### Interface Interactive
Pour lancer le menu interactif, exécutez simplement la commande suivante sans arguments :

```bash
node index.js
```

## 3. Référence des Commandes

Cette section détaille l'ensemble des commandes disponibles dans l'interface CLI.

### Consultation (F1-F4)

Ces commandes permettent d'interroger la base de données pour obtenir des informations ponctuelles sur les cours et les salles.

| Fonction | Commande | Description | Exemple |
| :--- | :--- | :--- | :--- |
| **F1** | `search-rooms` | Recherche les salles où se déroule un cours spécifique. | `node index.js search-rooms ME01` |
| **F2** | `room-capacity` | Affiche la capacité maximale d'une salle (nombre de places). | `node index.js room-capacity S101` |
| **F3** | `free-slots` | Affiche une frise chronologique (ASCII) des créneaux libres d'une salle pour la semaine. | `node index.js free-slots P104` |
| **F4** | `available-rooms` | Liste toutes les salles disponibles pour un créneau horaire et un jour donnés. | `node index.js available-rooms 14:00 16:00 L` |

> **Format des jours (F4)** : Utilisez les abréviations `L` (Lundi), `MA` (Mardi), `ME` (Mercredi), `J` (Jeudi), `V` (Vendredi).

---

### Export et Planification (F5, F9, F10)

Ces outils avancés aident à l'organisation personnelle et à la gestion des imprévus.

#### 📅 Export iCalendar (F5)
Génère un fichier `.ics` contenant l'emploi du temps des cours sélectionnés. Ce fichier est compatible avec la majorité des agendas numériques (Outlook, Google, Apple).

**Commande :**
```bash
node index.js generate-icalendar --courses <LISTE> --start <AAAA-MM-JJ> --end <AAAA-MM-JJ> --output <FICHIER>
```
