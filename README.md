# Smart Forest & Oasis Fire Early-Warning System (PFM IoT)

**Université Cadi Ayyad - Faculté des Sciences Semlalia Marrakech (FSSM)**  
**Filière :** Sciences Informatiques (SI) - 3ème Licence (2026/2027)  
**Encadrants :** Pr. GRIF Abdelali, Pr. SATIF Amal, Pr. ABOUHILAL Abdelmoula  

## 1. Architecture du Système (4 Couches)
1. **Couche Perception (Wokwi) :** ESP32, capteur DHT22 (Température/Humidité), capteur MQ-2 (Fumée/Gaz), bouton poussoir (simulation capteur de flamme), LED rouge et Buzzer.
2. **Couche Réseau / Passerelle :** Wi-Fi (`Wokwi-GUEST`) + protocole MQTT via **EMQX Cloud**.
3. **Couche Traitement (Node-RED) :** Machine à états à 4 niveaux (`NORMAL`, `AVERTISSEMENT`, `DANGER`, `CRITIQUE`), détection de hausse rapide de température (*Rate-of-Rise*), et historisation CSV.
4. **Couche Application :** Tableau de bord **Node-RED Dashboard** temps réel avec contrôle manuel des actionneurs.

## 2. Structure du Dépôt
- `esp32/sketch.ino` : Code source du microcontrôleur ESP32.
- `wokwi/diagram.json` & `libraries.txt` : Schéma de simulation et bibliothèques requises.
- `node-red/flows.json` : Flux complet Node-RED et interface Dashboard.
- `data/oasis_fire_history.csv` : Journal historique des mesures et alertes.

## 3. Guide d'Exécution
1. Importer `wokwi/diagram.json` et `esp32/sketch.ino` sur [Wokwi](https://wokwi.com/) et lancer la simulation.
2. Démarrer **Node-RED** (`http://localhost:1880`), installer `node-red-dashboard`, puis importer `node-red/flows.json` et cliquer sur **Deploy**.
3. Accéder au tableau de bord via `http://localhost:1880/ui`.

## 4. Équipe du Projet
- **Anass Lachguer** (Chef de projet - Couche Application)
- **EL Motassadeq Ibrahim** (Coordination, Rapport & Présentation)
- **Eddamani Abdellah** (Couche Perception & Réseau)
- **Mohamed Monir Karam** (Couche Perception & Traitement)
- **Achraf El Jabbari** (Couche Réseau ESP32/MQTT)
- **Manssouri Ahmed** (Couche Traitement Node-RED)
