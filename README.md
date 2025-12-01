# TP17 - Comparaison de Sérialisation : JSON vs XML vs Protobuf

Ce projet est un laboratoire pratique démontrant les différences de performance et d'efficacité entre trois formats de sérialisation de données majeurs : **JSON**, **XML** et **Protocol Buffers (Protobuf)**.

L'objectif principal est d'illustrer pourquoi des technologies modernes comme **gRPC** privilégient Protobuf pour les communications réseau à haute performance.

<img width="643" height="155" alt="image" src="https://github.com/user-attachments/assets/0ed52a0d-0d58-4e60-b70b-be47ecd337df" />

<img width="774" height="85" alt="image" src="https://github.com/user-attachments/assets/48090ce5-51dc-428c-95f0-7a140a9cbaad" />


## 📋 Aperçu

Le script génère une liste d'employés et la sérialise dans les trois formats. Il compare ensuite :
1.  **La taille des fichiers générés** (Espace disque / Bande passante).
2.  **Le temps d'exécution** pour l'encodage et le décodage (Performance CPU).

### Résultats Types
Comme observé lors de l'exécution :
- **Protobuf** est extrêmement compact (~3x plus petit que JSON, ~5x plus petit que XML).
- **JSON** est très rapide à encoder/décoder en JavaScript (optimisation V8).
- **XML** est le plus verbeux et le plus lent à traiter.

## 🛠️ Technologies Utilisées

-   **Node.js** : Environnement d'exécution.
-   **xml-js** : Librairie pour la conversion JSON ↔ XML.
-   **protobufjs** : Librairie pour l'utilisation de Protocol Buffers en pur JavaScript.

## 🚀 Installation et Exécution

### Prérequis
-   Node.js (v14 ou supérieur)
-   npm

### Étapes

1.  Clonez ce dépôt :
    ```bash
    git clone https://github.com/el-houfi-achraf/TP17.git
    cd TP17/json-xml-protobuf-lab
    ```

2.  Installez les dépendances :
    ```bash
    npm install
    ```

3.  Lancez le script de comparaison :
    ```bash
    node index.js
    ```

## 📂 Structure du Projet

```
TP17/
├── json-xml-protobuf-lab/
│   ├── employee.proto    # Définition du schéma Protobuf
│   ├── index.js          # Script principal (logique de sérialisation et mesures)
│   ├── package.json      # Dépendances du projet
│   ├── data.json         # Sortie JSON (généré)
│   ├── data.xml          # Sortie XML (généré)
│   └── data.proto        # Sortie Protobuf binaire (généré)
└── README.md             # Documentation
```


