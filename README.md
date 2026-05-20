

# 🏠 Smart Room - Système Domotique Intelligent

> Contrôle hybride Web & Vocal pour l'automatisation résidentielle

[![React](https://img.shields.io/badge/React-18+-61DAFB?logo=react&logoColor=white)](https://reactjs.org/)
[![Arduino](https://img.shields.io/badge/Arduino-Mega_2560-00979D?logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![Web Serial API](https://img.shields.io/badge/Web_Serial_API-Chrome%2FEdge-4285F4?logo=googlechrome&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📋 Description

**Smart Room** est un système domotique IoT permettant le contrôle intelligent de l'éclairage et de l'accès sécurisé via une interface web moderne et des capteurs physiques. Le projet combine technologies web (React) et systèmes embarqués (Arduino) pour créer une solution domotique accessible et extensible.

### ✨ Fonctionnalités principales

- 💡 **Contrôle d'éclairage multi-zones** : Gestion individuelle des lumières (salon, cuisine) avec extensibilité
- 🎤 **Commande vocale par claps** : 1 clap = allumer, 2 claps = éteindre
- 🔐 **Accès sécurisé RFID** : Authentification par badge NFC avec gestion dynamique des UIDs autorisés
- 🌐 **Interface web React moderne** : Dashboard intuitif avec contrôle temps réel et feedback visuel
- 📊 **Système de logs** : Traçabilité complète des accès pour audit de sécurité
- 🔌 **Communication directe USB** : Web Serial API pour liaison navigateur ↔ Arduino sans serveur

## 🛠️ Stack Technologique

### Frontend
- **React** - Composants réutilisables et gestion d'état
- **JavaScript (ES6+) & JSX** - Syntaxe moderne
- **CSS3 (Flexbox/Grid)** - Design responsive
- **Lucide React** - Icônes modernes
- **React Router DOM** - Navigation SPA
- **React Hot Toast** - Notifications élégantes
- **Web Storage API** - Persistance localStorage

### Communication
- **Web Serial API** - Communication directe navigateur-Arduino via USB (9600 bauds)

### Hardware
- **Arduino Mega 2560** - Microcontrôleur principal (54 I/O pins)
- **Module RFID MFRC522** - Lecture badges NFC 13.56MHz
- **Capteur de son digital** - Détection patterns de claps
- **Servomoteur MG995** - Mécanisme de verrouillage porte
- **Relais 5V** - Isolation électrique lampes secteur
- **LEDs** - Indicateurs visuels (extensible)

## 🏗️ Architecture

```
┌─────────────────┐
│  React Frontend │  Interface utilisateur (HTML/CSS/JS)
│   (Dashboard)   │  Gestion états & interactions
└────────┬────────┘
         │
    Web Serial API  ← Communication USB directe
         │
┌────────┴────────┐
│  Arduino Mega   │  Logique embarquée C++
│   + Capteurs    │  RFID, Son, Servo, LEDs
└─────────────────┘
```

**Architecture 3 niveaux** :
1. **Frontend** : Interface React interactive
2. **Communication** : Web Serial API (pont USB)
3. **Hardware** : Arduino + capteurs/actionneurs

## 🚀 Installation & Utilisation

### Prérequis
- Node.js 16+ et npm
- Arduino IDE 2.x
- Navigateur Chrome ou Edge (Web Serial API)
- Carte Arduino Mega 2560
- Composants électroniques (voir [BOM](#))

### Configuration Arduino

1. Câbler les composants selon le schéma Fritzing (voir `/hardware/schematic.png`)
2. Ouvrir `/arduino/smart_room.ino` dans Arduino IDE
3. Installer les bibliothèques :
   - `MFRC522` (RFID)
   - `Servo` (incluse)
4. Téléverser le code sur l'Arduino Mega

### Configuration Frontend

```bash
# Cloner le repository
git clone https://github.com/CHEIK-dev/smart-room.git
cd smart-room

# Installer les dépendances
npm install

# Lancer en développement
npm run dev

# Build production
npm run build
```

### Première utilisation

1. Brancher l'Arduino en USB
2. Ouvrir l'interface web (http://localhost:5173)
3. Cliquer sur "Connecter Arduino" et sélectionner le port COM
4. Ajouter un badge RFID autorisé dans Paramètres
5. Contrôler les lumières via claps ou boutons web

## 📡 Protocole de Communication

### Commandes envoyées à l'Arduino
```
LED_ON        → Allumer toutes les lumières
LED_OFF       → Éteindre toutes les lumières
PORTE_OPEN    → Ouvrir la porte (servo 180°)
PORTE_CLOSE   → Fermer la porte (servo 0°)
```

### Réponses de l'Arduino
```
Lumieres ON       → Confirmation allumage
Lumieres OFF      → Confirmation extinction
Porte ouverte     → Confirmation ouverture
Porte fermee      → Confirmation fermeture
Clap detecte      → Notification clap
Carte detectee    → Notification RFID
```

## 📂 Structure du Projet

```
smart-room/
├── src/
│   ├── components/     # Composants React (Dashboard, Logs, Settings)
│   ├── hooks/          # Custom hooks (useSerialPort, useLogs)
│   ├── utils/          # Helpers & constantes
│   └── App.jsx         # Point d'entrée React
├── arduino/
│   └── smart_room.ino  # Firmware Arduino
├── hardware/
│   ├── schematic.png   # Schéma de câblage Fritzing
│   └── BOM.md          # Liste des composants
└── docs/
    └── cahier_charges.pdf
```

## 🎯 Roadmap

- [x] Contrôle d'éclairage vocal (claps)
- [x] Accès RFID avec toggle
- [x] Interface web React
- [x] Logs de sécurité
- [ ] Gestion badges via interface web
- [ ] Contrôle individuel par zone
- [ ] Mode programmation horaire
- [ ] Capteurs température/humidité
- [ ] Application mobile (React Native)

## 🤝 Contribution

Les contributions sont les bienvenues ! Pour proposer des améliorations :

1. Fork le projet
2. Créer une branche (`git checkout -b feature/AmazingFeature`)
3. Commit les changements (`git commit -m 'Add AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier [LICENSE](LICENSE) pour plus de détails.

## 👨‍💻 Auteurs

**Herman HOMAWO** - *DUT Développement Web et Multimédia*  
École Supérieure de Technologie de Meknès - Université Moulay Ismail

## 🙏 Remerciements

- [React](https://reactjs.org/) - Bibliothèque UI
- [Lucide](https://lucide.dev/) - Icônes open-source
- [Arduino](https://www.arduino.cc/) - Plateforme embarquée
- [Web Serial API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API) - Communication USB

---

⭐ **N'oubliez pas de mettre une étoile si ce projet vous a aidé !**
