# 🚀 BHS — Baggage Handling System Supervision & Control

Système automatisé de tri, de contrôle de sûreté et de supervision pour convoyeurs de bagages aéroportuaires, combinant un automate **Siemens S7-1200 (TIA Portal / PLCSIM)** et une interface **Node-RED Dashboard** (supervision temps réel et simulation des capteurs).

## 📌 Architecture du Système

- **Niveau Automatisme (PLC) :** Siemens S7-1200 (TIA Portal) structuré en blocs fonctionnels (`FC1_CheckIn`, `FC2_XRay`, `FC3_Merge_Tri`, `FC4_Defauts_Bourrage`) pour le séquencement, le routage et la détection de défauts.
- **Passerelle & Échange de Données :** Communication S7 (`s7 in` / `s7 out`) via un bloc de données partagé non optimisé (`DB_NodeRED` / `DB9`) reliant l'automate à Node-RED.
- **Supervision & Simulation (IHM) :** Node-RED Dashboard permettant le pilotage opérateur (`start`, `STOP`, `ACQ`, choix de voie), la simulation directe des capteurs (`SIM-Cap_...`) et le suivi des compteurs et alarmes.

## ⚙️ Fonctionnalités Clés

- **Prise en Charge & Check-In (`FC1`) :** Gestion de l'entrée des bagages (`SIM-Cap_CheckIn`), pilotage des convoyeurs d'amenée (`KM_Conv_CheckIn`) et comptage global (`Total_Bagages`).
- **Contrôle de Sûreté X-Ray (`FC2`) :** Inspection des bagages (`SIM-XRay_Bagage_OK`) avec déviation automatique vers la voie de rejet (`EV_Rejet_XRay`), alarme sécurité (`Voyant_Alarme_Secu`) et suivi des suspects (`Total_Suspects`).
- **Convergence & Tri Automatique (`FC3`) :** Gestion des jonctions (`Cap_Merge_A`) et aiguillage vers les sorties (`Dest_Choisie` 1 ou 2) via vérins poussoirs (`EV_Pusher_1`, `EV_Pusher_2`) et compteurs par voie (`Total_Sortie_1`, `Total_Sortie_2`).
- **Détection de Bourrage & Acquittement (`FC4`) :** Surveillance des blocages sur ligne avec déclenchement de `Alarme_Bourrage`, arrêt sécurisé de la ligne concernée (`KM_Ligne_B`) et réarmement après dégagement et impulsion `ACQ`.

## 🧪 Scénarios de Test (depuis Node-RED)

1. **Démarrage & Routage :** Impulsion sur `start` et sélection de `Dest_Choisie` (`1` ou `2`) -> passage de `Cycle_Actif` à `true`.
2. **Cycle Nominal :** Activation séquentielle de `SIM-Cap_CheckIn` -> `SIM-Cap_Collecteur` -> `SIM-XRay_Bagage_OK` (`true`) -> `SIM-Cap_Merge_A` -> `SIM-Cap_Pusher_1` / `2` -> incrémentation de `Total_Bagages` et de la sortie choisie.
3. **Rejet Sûreté X-Ray :** Passage d'un bagage avec `SIM-XRay_Bagage_OK` à `false` -> activation de `EV_Rejet_XRay`, `Voyant_Alarme_Secu` et `Total_Suspects`, puis acquittement via `ACQ`.
4. **Gestion de Bourrage :** Maintien prolongé de `SIM-Cap_Merge_A` à `true` -> déclenchement de `Alarme_Bourrage` et arrêt de `KM_Ligne_B`, puis libération du capteur et impulsion sur `ACQ`.

## 🛠️ Stack Technique

Siemens TIA Portal (S7-1200) · PLCSIM · Node-RED · Node-RED Dashboard · node-red-contrib-s7
