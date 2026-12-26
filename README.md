# 🏨 Analyse des réservations hôtelières

Projet de Business Intelligence : un modèle de données en étoile et un tableau de bord Power BI pour suivre l’activité, le chiffre d’affaires, la clientèle, le marketing et les annulations de deux hôtels (**City Hotel** et **Resort Hotel**).

## 🎯 Objectifs

- Suivre les réservations et le chiffre d’affaires (réel et théorique).
- Comprendre le profil des clients : pays, type, fidélité.
- Analyser les segments de marché, les canaux de distribution et la saisonnalité.
- Mesurer les annulations et estimer les pertes associées.

## 📊 Chiffres clés des données

| Indicateur | Valeur |
|---|---|
| Réservations | 141 947 |
| Période couverte (table des réservations) | juillet 2018 à août 2020 |
| Profils clients | 495 |
| Réservations marquées annulées (`is_canceled = 1`) | 37,2 % (no-shows compris) |
| ADR médian (tarif journalier moyen) | 90,95 |

## 🗂️ Modèle de données

Schéma en étoile : une table de faits reliée à six dimensions.

```mermaid
erDiagram
    DIMENSION_TEMPS ||--o{ RESERVATIONS : id_temps
    DIMENSION_HOTEL ||--o{ RESERVATIONS : id_hotel
    DIMENSION_CLIENTS ||--o{ RESERVATIONS : id_client
    DIMENSION_CHAMBRE ||--o{ RESERVATIONS : id_chambre
    DIMENSION_REPAS ||--o{ RESERVATIONS : id_repas
    DIMENSION_SEGMENT_MARCHE ||--o{ RESERVATIONS : id_segment
```

| Fichier | Lignes | Contenu |
|---|---|---|
| `reservations.xlsx` | 141 947 | Table de faits : séjours, occupants, tarifs, revenu, statut |
| `dimension_temps.xlsx` | 822 | Année, trimestre, mois, semaine, jour, saison |
| `dimension_hotel.xlsx` | 2 | Type d’hôtel |
| `dimension_clients.xlsx` | 495 | Pays d’origine, type de client, fidélité, type de dépôt |
| `dimension_chambre.xlsx` | 75 | Type de chambre réservé et attribué |
| `dimension_repas.xlsx` | 5 | Formule repas (Undefined, BB, HB, FB, SC) et coût |
| `dimension_segment_marche.xlsx` | 8 | Segment, canal de distribution, taux de remise |

### Principales colonnes de la table de faits

| Colonne | Description |
|---|---|
| `adr` | Tarif journalier moyen |
| `total_nuits` | Nuits en semaine + nuits de week-end |
| `revenu` | `adr × total_nuits` |
| `cout_repas`, `remise` | Coût du repas et taux de remise appliqué |
| `lead_time` | Nombre de jours entre la réservation et l’arrivée |
| `is_canceled` | 1 si la réservation est marquée annulée |
| `reservation_status` | `Check-Out`, `Canceled` ou `No-Show` |

## 📈 Tableau de bord

| Page | Contenu |
|---|---|
| **Vue d’ensemble** | Réservations, revenu, clients, répartition par mois, saison, chambre et pays |
| **CA** | CA théorique et réel, écart, revenu par hôtel et par pays |
| **Clients** | Clients fidèles et nouveaux, types de clients, lead time moyen |
| **Com & Marketing** | Segments de marché, canaux de distribution, carte des pays |
| **Annulations** | Taux d’annulation, perte estimée, analyse par segment, dépôt et type de client |

Filtres disponibles : année, mois ou trimestre, hôtel, type de client et segment de marché.

📄 [Voir les captures du tableau de bord](Doc1.pdf) (les valeurs affichées dépendent des filtres actifs au moment de la capture).

## 🚀 Utilisation

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/VOTRE-NOM/VOTRE-DEPOT.git
   ```
2. Ouvrir Power BI Desktop et importer les sept fichiers Excel (feuille `Feuil1`).
3. Créer les relations un-à-plusieurs sur les colonnes `id_*` indiquées dans le schéma.

## ⚠️ Points d’attention sur les données

- 90 réservations ont le statut `Check-Out` mais `is_canceled = 1`.
- 871 réservations comptent 0 nuit.
- Une réservation a un `adr` négatif.
- Certains pays d’origine sont manquants (6 profils clients).

## 🛠️ Outils

Power BI · Excel · Modélisation en étoile

## 👤 Auteur

**YEO** · [GitHub](https://github.com/VOTRE-NOM
