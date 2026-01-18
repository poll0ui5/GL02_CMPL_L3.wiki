# Cahier de Recette – Outil CLI de Gestion des Salles (SRU)

## 1. Objet du document
Ce cahier de recette définit l’ensemble des tests permettant de valider la conformité du logiciel aux exigences fonctionnelles (**F1 à F8**) et non-fonctionnelles (**N1 à N6**) décrites dans le cahier des charges GL02.

Il comporte pour chaque exigence : les prérequis, les cas de tests, les procédures détaillées, les données utilisées et les résultats attendus.

## 2. Pré-requis généraux

### 2.1 Environnement
* **Node.js** installé (version recommandée ≥ 18).
* **Terminal** fonctionnel (Windows, macOS, Linux).
* Fichier **CRU valide** fourni comme jeu de tests.
* Accès au code source et à la commande d’exécution (ex : `node index.js`).

### 2.2 Jeux de données
Deux fichiers CRU seront utilisés :

1.  **Fichier CRU A (valide)**
    * Aucun conflit.
    * Plusieurs cours, plusieurs salles, capacités variées.
    * Horaires cohérents.
2.  **Fichier CRU B (conflits intentionnels)**
    * Quelques chevauchements dans certaines salles.
    * Utilisé pour tester **F6** et la robustesse.

### 2.3 Conditions de réussite globale
* 100 % des tests critiques validés.
* Aucun crash du programme.
* Messages d’erreur explicites.

---

## 3. Plan de recette

### F1 – Recherche de salles par cours
**Objectif :** Vérifier qu’à partir d’un code de cours, l’outil liste toutes les salles associées, avec leur capacité.
* **Préconditions :** Fichier CRU A chargé.

#### Test F1.1 – Cours existant
* **Entrée :** `MC01`
* **Procédure :** Lancer `node index.js search-rooms MC01` et observer la liste des salles.
* **Résultat attendu :**
    * Liste non vide.
    * Chaque salle affichée avec capacité correcte.
    * Pas de doublons.

#### Test F1.2 – Cours inexistant
* **Entrée :** `ZZ99`
* **Résultat attendu :** Message explicite "Cours inconnu".

### F2 – Capacité d’une salle
**Objectif :** Afficher la capacité d’accueil d’une salle donnée.

#### Test F2.1 – Salle existante
* **Commande :** `node index.js room-capacity P202`
* **Entrée :** `P202`
* **Résultat attendu :** Affichage "Salle P202 a une capacité de X places".

#### Test F2.2 – Salle inexistante
* **Entrée :** `X999`
* **Résultat attendu :** Message "Salle inconnue".

### F3 – Créneaux libres d’une salle
**Objectif :** Lister les plages horaires d’une salle qui ne sont pas occupées.

#### Test F3.1 – Salle avec créneaux
* **Commande :** `node index.js free-slots P202`
* **Entrée :** `P202`
* **Procédure :** Lancer la commande et vérifier les plages libres par jour.
* **Résultat attendu :**
    * Pour chaque jour : liste cohérente des horaires libres.
    * Pas de chevauchements.
    * Calculs respectant les horaires d’ouverture (8h–20h).

#### Test F3.2 – Salle sans cours
* **Entrée :** Salle présente dans CRU mais sans créneaux.
* **Résultat attendu :** "Lundi : 8h-20h", … affiché pour tous les jours.

### F4 – Salles libres pour un créneau
**Objectif :** Lister les salles disponibles pendant un intervalle donné.

#### Test F4.1 – Créneau avec salles disponibles
* **Entrée :** Mercredi, 14h-16h
* **Résultat attendu :** Liste des salles non occupées sur toute la plage horaire.

#### Test F4.2 – Aucune salle disponible
* **Entrée :** Jour et heure où toutes les salles sont occupées.
* **Résultat attendu :** Message "Aucune salle disponible".

#### Test F4.3 – Saisie invalide
* **Entrée :** "Vendrdi 9h-10h" (faute de frappe ou format incorrect).
* **Résultat attendu :** Message d’erreur sur le format du jour ou de l’horaire.

### F5 – Génération d’un fichier iCalendar
**Objectif :** Exporter les cours d’un utilisateur au format `.ics` conforme RFC 5545.

#### Test F5.1 – Export simple
* **Entrée :**
    * Cours suivis : `MC01, ME03`
    * Dates : `01/09/2025 – 31/12/2025`
* **Procédure :**
    1.  Lancer la commande d’export.
    2.  Ouvrir le fichier `.ics` généré.
    3.  Vérifier sa structure.
* **Résultats attendus :**
    * Présence de `BEGIN:VCALENDAR` et `END:VCALENDAR`.
    * Un `VEVENT` par créneau.
    * Champs `SUMMARY`, `LOCATION`, `DTSTART`, `DTEND` corrects.
    * `UID` unique par événement.

#### Test F5.2 – Aucun cours
* **Résultat attendu :** Message "Aucune donnée pour les cours demandés".

### F6 – Vérification des conflits de planning
**Objectif :** Détecter les chevauchements de créneaux en salle.

#### Test F6.1 – CRU valide
* **Procédure :** Importer CRU A puis lancer la vérification.
* **Résultat attendu :** "Données valides, aucune collision détectée".

#### Test F6.2 – CRU avec conflits
* **Procédure :** Importer CRU B puis lancer la vérification.
* **Résultat attendu :**
    * Liste des conflits par salle et jour (format clair).
    * Détection des intervalles qui se chevauchent (`début1 < fin2` et `fin1 > début2`).

#### Test F6.3 – Fichier CRU mal formé
* **Procédure :** Charger un fichier présentant des erreurs de syntaxe.
* **Résultat attendu :** Refus d’import ou liste des lignes invalides.

### F7 – Statistiques d’occupation des salles
**Objectif :** Calculer pour chaque salle un taux d’occupation hebdomadaire.

#### Test F7.1 – Statistiques sur CRU A
* **Résultat attendu :**
    * Tableau "Salle – Taux %" trié.
    * Calcul correct : `heures occupées / 60h` (base ouverture 8h–20h sur 5 jours).

#### Test F7.2 – Aucun créneau
* **Résultat attendu :** Message "Pas de créneaux à analyser".

### F8 – Classement des salles par capacité
**Objectif :** Compter le nombre de salles appartenant à chaque capacité standard.

#### Test F8.1 – Capacités multiples
* **Procédure :** Lancer la commande et vérifier le regroupement.
* **Résultat attendu :** Tableau affichant par exemple "24 places : 5 salles", "48 places : 2 salles".

---

## 4. Tests des exigences non-fonctionnelles

* **N1 – Interface en ligne de commande :** Vérifier que chaque fonctionnalité est appelable via une commande et que `--help` fonctionne.
* **N2 – Technologie (modularité) :** Vérifier la séparation (Parsing, Calcul, Export, CLI) et l'absence de variables globales "sales".
* **N3 – Performance :** Charger un CRU > 5000 créneaux. Délais max : Parsing < 1s, Recherche < 200ms.
* **N4 – Robustesse :** Tester entrées invalides et fichiers incomplets. Le programme ne doit jamais crasher (exit code propre).
* **N5 – Portabilité :** Vérification sur Windows, Linux, macOS.
* **N6 – Maintenabilité :** Qualité du code, commentaires, facilité de modification de l'export iCal.

---

## 5. Synthèse des critères d’acceptation
Le produit est accepté car :
1.  Toutes les exigences **F1 à F8** passent en recette.
2.  Le logiciel ne génère pas d’erreur non gérée.
3.  Les fichiers générés respectent les standards définis.
4.  Les performances sont conformes.
5.  L’interface CLI est lisible et exploitable.

---

## 6. Rapports de Tests Détaillés

Voici les résultats d'exécution des tests par l'équipe de développement.

### 👤 Testeur : Paul-Louis Ledoux
* **Environnement :** Windows 11
* **Statut Global :** ✅ VALIDÉ

| Référence scénario | Résultat | Commentaire |
| :--- | :---: | :--- |
| **F1.1** – Cours existant | Succès | Liste des salles complète et cohérente. |
| **F1.2** – Cours inexistant | Succès | Message "Cours inconnu" bien affiché. |
| **F2.1** – Salle existante | Succès | Capacité affichée correspond au fichier CRU. |
| **F2.2** – Salle inexistante | Succès | Gestion d'erreur OK (Salle introuvable). |
| **F3.1** – Salle avec créneaux | Succès | Créneaux libres visuellement corrects. |
| **F3.2** – Salle sans cours | Succès | Affiche bien 100% de disponibilité. |
| **F4.1** – Créneau avec salles disponibles | Succès | Retourne bien les salles P101 et P102. |
| **F4.2** – Aucune salle disponible | Succès | Avertissement utilisateur clair. |
| **F4.3** – Saisie invalide | Succès | Erreur de parsing attrapée (Format HH:MM). |
| **F5.1** – Export simple | Succès | Fichier .ics valide et importable dans Outlook. |
| **F5.2** – Aucun cours | Succès | Fichier vide non généré, message OK. |
| **F6.1** – CRU valide | Succès | Aucune fausse alerte de conflit. |
| **F6.2** – CRU avec conflits | Succès | Les 2 conflits du fichier test B sont identifiés. |
| **F6.3** – Fichier CRU mal formé | Succès | Ligne corrompue ignorée avec warning. |
| **F7.1** – Statistiques sur CRU A | Succès | Calculs de pourcentage vérifiés à la main. |
| **F7.2** – Aucun créneau | Succès | Gestion du cas vide OK. |
| **F8.1** – Capacités multiples | Succès | Regroupement correct (ex: 5 salles de 24 places). |
| **N1** – Interface CLI | Succès | Menu interactif fluide, help complet. |
| **N2** – Technologie | Succès | Code modulaire, pas de dépendances circulaires. |
| **N3** – Performance | Succès | Parsing instantané (< 100ms). |
| **N4** – Robustesse | Succès | Pas de crash sur entrée vide. |
| **N5** – Portabilité | Succès | Testé sur PowerShell et CMD. |
| **N6** – Maintenabilité | Succès | Code commenté et propre. |

### 👤 Testeur : Mehdi EZ-ZOUAK
* **Environnement :** Linux (Ubuntu 22.04)
* **Statut Global :** ✅ VALIDÉ

| Référence scénario | Résultat | Commentaire |
| :--- | :---: | :--- |
| **F1.1** – Cours existant | Succès | Affichage rapide, formatage OK. |
| **F1.2** – Cours inexistant | Succès | Erreur traitée sans crash. |
| **F2.1** – Salle existante | Succès | Valeur retournée exacte. |
| **F2.2** – Salle inexistante | Succès | Message explicite pour l'utilisateur. |
| **F3.1** – Salle avec créneaux | Succès | Format date/heure respecté. |
| **F3.2** – Salle sans cours | Succès | Tout est marqué libre (Lundi-Vendredi). |
| **F4.1** – Créneau avec salles disponibles | Succès | Liste exhaustive retournée. |
| **F4.2** – Aucune salle disponible | Succès | Pas de faux positif. |
| **F4.3** – Saisie invalide | Succès | Regex de validation fonctionnelle. |
| **F5.1** – Export simple | Succès | Importation testée sur Google Agenda OK. |
| **F5.2** – Aucun cours | Succès | Message d'avertissement correct. |
| **F6.1** – CRU valide | Succès | RAS, validation propre. |
| **F6.2** – CRU avec conflits | Succès | Conflits bien détectés et localisés. |
| **F6.3** – Fichier CRU mal formé | Succès | Erreurs de syntaxe signalées dans les logs. |
| **F7.1** – Statistiques sur CRU A | Succès | Taux d'occupation cohérents. |
| **F7.2** – Aucun créneau | Succès | Pas de division par zéro. |
| **F8.1** – Capacités multiples | Succès | Tri décroissant respecté. |
| **N1** – Interface CLI | Succès | Arguments bien parsés par Caporal. |
| **N2** – Technologie | Succès | Architecture respectée. |
| **N3** – Performance | Succès | Exécution très rapide sur Linux. |
| **N4** – Robustesse | Succès | Résiste aux caractères spéciaux. |
| **N5** – Portabilité | Succès | Fonctionne parfaitement sous Bash. |
| **N6** – Maintenabilité | Succès | Tests unitaires fournis. |

### 👤 Testeur : Clément MENAUCOURT
* **Environnement :** Windows 10
* **Statut Global :** ✅ VALIDÉ

| Référence scénario | Résultat | Commentaire |
| :--- | :---: | :--- |
| **F1.1** – Cours existant | Succès | Résultat conforme aux attentes. |
| **F1.2** – Cours inexistant | Succès | Comportement attendu validé. |
| **F2.1** – Salle existante | Succès | Capacité correcte (ex: S104 = 24). |
| **F2.2** – Salle inexistante | Succès | Message d'erreur approprié. |
| **F3.1** – Salle avec créneaux | Succès | Affichage visuel clair. |
| **F3.2** – Salle sans cours | Succès | Aucune occupation détectée. |
| **F4.1** – Créneau avec salles disponibles | Succès | Filtrage temporel précis. |
| **F4.2** – Aucune salle disponible | Succès | Cas limite bien géré. |
| **F4.3** – Saisie invalide | Succès | Validation des inputs OK. |
| **F5.1** – Export simple | Succès | Fichier généré encodage UTF-8 OK. |
| **F5.2** – Aucun cours | Succès | Pas de fichier corrompu créé. |
| **F6.1** – CRU valide | Succès | Vérification rapide. |
| **F6.2** – CRU avec conflits | Succès | Chevauchements complexes identifiés. |
| **F6.3** – Fichier CRU mal formé | Succès | Le parser ne plante pas. |
| **F7.1** – Statistiques sur CRU A | Succès | Stats conformes au jeu de données. |
| **F7.2** – Aucun créneau | Succès | Affichage neutre. |
| **F8.1** – Capacités multiples | Succès | Classement correct. |
| **N1** – Interface CLI | Succès | Navigation intuitive. |
| **N2** – Technologie | Succès | Structure conforme MVC léger. |
| **N3** – Performance | Succès | Temps de réponse imperceptible. |
| **N4** – Robustesse | Succès | Gestion des erreurs try/catch OK. |
| **N5** – Portabilité | Succès | OK sous terminal VS Code. |
| **N6** – Maintenabilité | Succès | Code lisible et indenté. |