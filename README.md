# 🌱 Tithonia Innov - Application Mobile IoT

Application Streamlit pour la gestion intelligente d'un **biodigesteur connecté** destiné aux agriculteurs et communautés.

## 📱 Fonctionnalités Principales

### 1. **Tableau de Bord IoT en Temps Réel** 📊
- Suivi en direct des capteurs (Température, Pression, pH, Production de gaz)
- Graphiques interactifs (tendances 7j, 30j, 90j)
- Système d'alertes automatiques
- Indicateurs de performance

### 2. **Alimentation du Digesteur** ➕
- Enregistrement des intrants (Tithonia + déchets organiques)
- Suivi des quantités par type de déchet
- Journal d'historique
- Notes et observations

### 3. **Calculateur de Production** 🧮
- Estimation du biogaz à produire (m³)
- Prévision fertilisant liquide (L)
- Calcul digestat solide (kg)
- **Valeur économique** en temps réel (€)

### 4. **Impact Écologique & Économique** 📈
- CO₂ évité (tonnes)
- Déchets détournés (kg)
- Économies vs engrais chimique (€)
- Graphiques mensuels
- Certificats carbone

### 5. **Gestion de la Maintenance** 🔧
- Calendrier de maintenance préventive
- Historique des interventions
- Formulaire d'urgence pour techniciens
- Rappels automatiques

### 6. **Rapports & Exportation** 📝
- Génération de rapports (PDF, CSV, Excel)
- Certificats d'impact carbone
- Historique de performance

---

## 🚀 Installation

### Prérequis
- Python 3.8+
- pip (gestionnaire de paquets)

### Étapes

1. **Cloner le repository**
```bash
git clone https://github.com/ndouramadouabou-maker/abou.git
cd abou
```

2. **Créer un environnement virtuel** (recommandé)
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

3. **Installer les dépendances**
```bash
pip install -r requirements.txt
```

4. **Lancer l'application**
```bash
streamlit run app.py
```

5. **Accéder à l'application**
L'app s'ouvre automatiquement à : `http://localhost:8501`

---

## 📊 Structure de l'Application

```
abou/
├── app.py                 # Application principale Streamlit
├── requirements.txt       # Dépendances Python
├── README.md             # Ce fichier
├── data/                 # (À venir) Données historiques
├── models/               # (À venir) ML pour prédictions
└── utils/                # (À venir) Fonctions utilitaires
```

---

## 🔌 Intégration API / Base de Données

Actuellement, l'app utilise des **données simulées** pour la démo.

Pour une **production réelle**, intégrez:

- **IoT / MQTT** : Connexion directe aux capteurs
- **Firebase** : Base de données temps réel
- **PostgreSQL** : Stockage données historiques
- **AWS/Google Cloud** : Hébergement serveur

Voir section "Roadmap" ci-dessous.

---

## 💡 Pages Disponibles

| Page | Description |
|------|-------------|
| 📊 **Tableau de Bord** | Suivi IoT en temps réel |
| ➕ **Ajouter Intrants** | Enregistrement des déchets |
| 🧮 **Calculateur** | Estimation de production |
| 📈 **Impact Écologique** | Métriques environnementales |
| 🔧 **Maintenance** | Gestion préventive |
| 📝 **Rapports** | Export et certificats |

---

## 🎯 Cas d'Usage

### Pour un Agriculteur
"Je veux suivre ma production de biogaz, calculer mon économie mensuelle et générer un certificat CO₂"

### Pour une Municipalité
"Je dois gérer 50 biodigesteurs et suivre l'impact environnemental collectif"

### Pour un Technicien
"Je dois surveiller les alertes système et planifier les interventions de maintenance"

---

## 📈 Roadmap (À venir)

- [ ] **Connexion API réelle** aux capteurs IoT
- [ ] **Marketplace** pour vendre les biofertilisants
- [ ] **Application Mobile native** (React Native / Flutter)
- [ ] **Intelligence Artificielle** pour optimiser la production
- [ ] **Multi-langue** (Français, Anglais, Espagnol)
- [ ] **Authentification** (Google, Microsoft, local)
- [ ] **Système de paiement** intégré
- [ ] **Dashboard analytique** avancé pour municipalités

---

## 🛠️ Technologies Utilisées

- **Frontend** : Streamlit
- **Visualisation** : Plotly
- **Data** : Pandas, NumPy
- **ML** : Scikit-learn (prédictions)
- **Backend** : Python

---

## 📞 Support & Contact

- 📧 Email: support@tithonia-innov.com
- 🌐 Site: www.tithonia-innov.com
- 📱 WhatsApp: +33 X XX XX XX XX

---

## 📄 Licence

Ce projet est sous licence MIT. Voir `LICENSE` pour plus de détails.

---

## 🙏 Remerciements

Merci à tous les contributeurs et partenaires agricoles qui ont participé à la conception de cette solution innovante.

---

**Dernière mise à jour:** 23 Avril 2026  
**Version:** 1.0.0