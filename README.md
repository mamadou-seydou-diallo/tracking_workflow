<div align="center">

# 📬 Tracking

### Suivi automatisé des délais de traitement des dossiers de crédit

**Un flux Power Automate qui transforme de simples e-mails en données de pilotage : durée par équipe, localisation des dossiers et respect des délais (SLA), sans aucune saisie supplémentaire pour les équipes.**

![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=for-the-badge&logo=powerautomate&logoColor=white)
![SharePoint](https://img.shields.io/badge/SharePoint-0078D4?style=for-the-badge&logo=microsoftsharepoint&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Outlook](https://img.shields.io/badge/Outlook-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-1E2761?style=for-the-badge)
![Statut](https://img.shields.io/badge/statut-prototype%20fonctionnel-2ea44f?style=for-the-badge)

</div>

> **English summary.** *Tracking* is a no-code/low-code workflow I designed and built during an internship in the credit department of a bank. Credit files travel between teams by e-mail, and nobody could measure how long each team kept a file. A Power Automate flow now reads each transmission e-mail (a short tag in the subject, a shared mailbox in copy), writes one row per step in a SharePoint list, closes the previous step, detects duplicates and infers the receiving team from the recipients' addresses. A Power BI report computes durations in **business days**, compares them with an SLA per team and highlights breaches. Teams type nothing beyond a tag in the subject line. Tools: Power Automate, SharePoint Online, Power Query, DAX, Power BI.

---

## Sommaire

1. [En bref](#1-en-bref)
2. [Contexte et problème](#2-contexte-et-problème)
3. [La solution en 30 secondes](#3-la-solution-en-30-secondes)
4. [Architecture](#4-architecture)
5. [Le flux Power Automate en détail](#5-le-flux-power-automate-en-détail)
6. [Modèle de données SharePoint](#6-modèle-de-données-sharepoint)
7. [Power BI : modèle, calculs et pages](#7-power-bi--modèle-calculs-et-pages)
8. [Décisions de conception](#8-décisions-de-conception)
9. [Tests et résultats](#9-tests-et-résultats)
10. [Problèmes rencontrés et solutions](#10-problèmes-rencontrés-et-solutions)
11. [Compétences démontrées](#11-compétences-démontrées)
12. [Limites et perspectives](#12-limites-et-perspectives)
13. [Reproduire ce projet](#13-reproduire-ce-projet)
14. [Structure du dépôt](#14-structure-du-dépôt)
15. [Confidentialité et données](#15-confidentialité-et-données)
16. [Auteur](#16-auteur)

---

## 1. En bref

| | |
|---|---|
| **Problème** | Un dossier de crédit passe de équipe en équipe par e-mail. Le temps passé chez chacune n'était reconstitué qu'à la main, par captures d'écran des dates d'envoi et de réception, dossier par dossier. Aucune consolidation, aucun repérage des blocages. |
| **Solution** | Chaque mail de transmission devient une donnée. Un flux Power Automate lit le mail, enregistre l'étape dans une liste SharePoint, ferme l'étape précédente et calcule la durée. Un rapport Power BI restitue les durées par équipe, en jours ouvrés, face à un SLA. |
| **Résultat** | Prototype fonctionnel de bout en bout, testé avec des équipes pilotes. Durée calculée automatiquement à chaque mail, **zéro saisie** autre qu'un tag dans l'objet, parcours complet de chaque dossier, détection des dépassements de SLA. |
| **Mon rôle** | Cadrage du besoin, conception, développement du flux, modélisation des données, calculs DAX, rapport Power BI, tests, documentation, guide utilisateur et présentation à la direction. |
| **Stack** | Power Automate · SharePoint Online · Outlook (boîte partagée) · Power Query · DAX · Power BI |

### Ce qui est techniquement intéressant

- **Un flux piloté par événement** : chaque mail déclenche une exécution qui ferme une étape et en ouvre une autre.
- **Déduction à partir des métadonnées** : l'équipe qui envoie et l'équipe qui reçoit sont déduites des adresses mail et d'une table de correspondance, pas de la saisie.
- **Robustesse** : extraction tolérante de l'objet (préfixe `RE:`, espaces), détection des doublons, exécution séquentielle contre les exécutions concurrentes, valeurs inconnues isolées au lieu d'être perdues.
- **Modèle de données** : une ligne par étape, qui préserve l'historique complet, y compris les allers-retours.
- **Calcul métier en DAX** : durée **en jours ouvrés** (week-ends exclus), SLA paramétrable par équipe, rattachement d'un acteur partagé au segment du dossier.

---

## 2. Contexte et problème

Ce projet a été réalisé pendant un stage dans la direction du crédit d'une banque. Un dossier de crédit traverse plusieurs équipes avant la décision : équipes commerciales, chaîne d'analyse du crédit, puis direction. Chaque transmission se fait **par e-mail, avec le dossier Excel en pièce jointe**, sans outil de suivi dédié.

Pour connaître le temps passé par une équipe, il fallait retrouver les mails, faire une capture d'écran des dates, puis calculer l'écart à la main. Cette méthode :

- est longue et ne se fait qu'à la demande, pour un dossier précis ;
- ne produit **aucune donnée consolidée** par équipe ou par période ;
- ne permet pas de repérer systématiquement les dossiers qui stagnent.

**Question à résoudre :** comment mesurer automatiquement le temps que chaque dossier passe chez chaque équipe, **sans alourdir le travail de ces équipes** ?

### Contraintes

- Aucune saisie supplémentaire, aucun nouvel outil à apprendre pour les équipes.
- Outils Microsoft 365 existants : pas de licence supplémentaire ni de développement lourd.
- Pas de droits d'administration : les adresses des équipes sont individuelles et ne peuvent pas toutes être surveillées. Une **boîte partagée en copie** est donc nécessaire.
- Cohabitation avec la solution d'instruction de crédit du Groupe, en cours de déploiement : le dispositif doit rester un **outil de mesure**, sans décision ni routage.
- Source de données indépendante du compte d'une personne.

---

## 3. La solution en 30 secondes

Les équipes continuent d'envoyer leurs mails comme d'habitude. Elles ajoutent un **tag** dans l'objet et mettent une **boîte partagée en copie**. Le flux fait le reste.

```text
Objet : [DOSSIER-2026-00456] Demande de crédit : dossier complet
À     : destinataire@exemple.org
Cc    : suivi@exemple.org          <- boîte partagée de suivi
```

| Situation | Tag dans l'objet | Effet dans le journal |
|---|---|---|
| **Ouvrir** un dossier (première équipe) | `[DOSSIER-2026-00456][EQUIPE-CHARGE_AFFAIRES]` | Crée l'étape de l'initiateur : le chronomètre démarre |
| **Transmettre** ou renvoyer à une équipe antérieure | `[DOSSIER-2026-00456]` (l'équipe est déduite des destinataires) | Ferme l'étape ouverte (date de fin, durée, `Transféré`) et ouvre celle de l'équipe destinataire |
| **Clôturer** (décision finale) | `[DOSSIER-2026-00456][STATUT-APPROUVE]` ou `[STATUT-REJETE]` | Ferme la dernière étape (`Clôturé` ou `Rejeté`), sans nouvelle étape |

L'équipe qui **envoie** est toujours déduite de l'adresse de l'expéditeur. L'équipe qui **reçoit** est déduite des destinataires ; le tag `[EQUIPE-…]` ne sert plus que de repli.

---

## 4. Architecture

```mermaid
flowchart LR
    A["📧 Mail de transmission<br/>objet : [DOSSIER-…] + boîte de suivi en Cc"] --> B[("Boîte aux lettres<br/>partagée")]
    B -->|"nouvel e-mail"| C{{"⚙️ Flux Power Automate"}}
    R[("Table de routage<br/>adresse → équipe")] --> C
    C -->|"1 ligne par étape"| D[("Liste SharePoint<br/>Journal des dossiers")]
    D --> E["Power Query"] --> F["📊 Rapport Power BI"]
    S[("Table SLA_Cible<br/>délai cible par équipe")] --> F
```

| Brique | Rôle |
|---|---|
| **Boîte aux lettres partagée** | Reçoit en copie tous les mails de transmission. Source indépendante du compte d'une personne. |
| **Power Automate** | Lit chaque mail, extrait les données, applique les règles, écrit dans SharePoint. |
| **SharePoint** | Stocke le `Journal des dossiers` (une ligne par étape) et la `Table de routage`. |
| **Power Query** | Charge la liste dans Power BI, type et nettoie les colonnes. |
| **Power BI** | Calcule les durées ouvrées, compare au SLA et restitue en quatre pages. |

---

## 5. Le flux Power Automate en détail

### 5.1 Logique d'un mail

```mermaid
flowchart TD
    A(["📧 Mail reçu"]) --> B["1 · Extraire le n° de dossier,<br/>l'équipe (tag) et le type d'action"]
    B --> C["2 · Équipe expéditrice<br/>adresse de l'expéditeur → Table de routage"]
    C --> D["3 · Équipe destinataire<br/>adresses « À » → Table de routage<br/>(repli : tag EQUIPE)"]
    D --> E["4 · Chercher l'étape ouverte du dossier"]
    E --> F{"L'étape ouverte est déjà<br/>chez l'équipe destinataire ?"}
    F -- Oui --> G["Doublon : aucune ligne créée<br/>moins de 30 min : date de réception remplacée"]
    F -- Non --> H["5 · Fermer l'étape ouverte<br/>date de fin · durée · statut"]
    H --> I{"Tag de transmission ?"}
    I -- Oui --> J["6 · Créer l'étape de l'équipe destinataire<br/>statut : En cours"]
    I -- Non --> K["Clôture : aucune nouvelle étape"]
```

Un même mail joue donc **deux rôles** : il ferme l'étape de l'équipe qui envoie et ouvre celle de l'équipe qui reçoit.

### 5.2 Réglages du déclencheur

| Réglage | Valeur |
|---|---|
| Déclencheur | Office 365 Outlook : *À l'arrivée d'un nouvel e-mail (V3)* |
| Dossier surveillé | Boîte de réception de la boîte partagée |
| Filtre d'objet | `[DOSSIER-` |
| Contrôle d'accès concurrentiel | **Activé, parallélisme = 1** |

### 5.3 Les expressions clés

Toutes les expressions sont détaillées dans [`power-automate/expressions.md`](power-automate/expressions.md). Voici les plus représentatives.

**Extraction du numéro de dossier.** La recherche du tag est indépendante de sa position : elle ignore un préfixe `RE:` ou un espace entre deux tags.

```text
trim(split(split(triggerOutputs()?['body/subject'], '[DOSSIER-')[1], ']')[0])
```

**Déduction de l'équipe destinataire à partir des adresses.** Les adresses du champ « À » sont normalisées, puis cherchées dans la Table de routage. Si elles correspondent à **une seule équipe**, c'est l'équipe destinataire ; sinon le flux se rabat sur le tag.

<details>
<summary>Voir les quatre actions (normalisation, filtre, sélection, décision)</summary>

&nbsp;

*1. Normalisation des adresses du champ « À »* (variable `Destinataires`) :

```text
concat(';',
  replace(replace(replace(replace(replace(
    toLower(string(coalesce(triggerOutputs()?['body/toRecipients'], ''))),
    '<', ';'), '>', ';'), ',', ';'), '"', ';'), ' ', ''),
';')
```

*2. Filtre de la Table de routage* (`FiltreDestinataires`) : une ligne est retenue si son adresse figure dans `Destinataires`. Les `;` de début et de fin évitent qu'une adresse soit reconnue à l'intérieur d'une autre.

```text
@and(
  greater(length(trim(coalesce(item()?['Adressemail'], ''))), 0),
  contains(variables('Destinataires'),
           concat(';', toLower(trim(coalesce(item()?['Adressemail'], ''))), ';'))
)
```

*3. Sélection des noms d'équipes* (`SelectEquipes`, mode texte) : `item()?['Title']`

*4. Décision* (variable `EquipeDestinataire`) : une équipe unique est retenue ; sinon le tag, s'il existe.

```text
if(
  and(equals(variables('TypeAction'), 'Equipe'),
      equals(length(union(body('SelectEquipes'), body('SelectEquipes'))), 1)),
  first(body('SelectEquipes')),
  if(contains(triggerOutputs()?['body/subject'], '[EQUIPE-'),
     split(split(triggerOutputs()?['body/subject'], '[EQUIPE-')[1], ']')[0],
     '')
)
```

`union(x, x)` supprime les doublons : plusieurs personnes d'une même équipe comptent pour une seule équipe.

</details>

**Contrôle anti-doublon.** Si l'étape ouverte du dossier est déjà celle de l'équipe destinataire, le mail n'est pas un vrai transfert : aucune étape n'est créée ni fermée. Si l'étape a moins de 30 minutes, sa date de réception est remplacée par celle du dernier mail (le plus récent) ; au-delà, la date d'origine est conservée.

<details>
<summary>Voir l'expression</summary>

&nbsp;

```text
if(
  equals(length(body('Filtrer_un_tableau')), 0), 'Non',
  if(
    equals(
      toLower(trim(string(first(body('Filtrer_un_tableau'))?['Equipe_x002f_Etape']?['Value']))),
      toLower(trim(variables('EquipeDestinataire')))),
    'Oui', 'Non')
)
```

</details>

**Durée de l'étape.** Un jour vaut 864 000 000 000 *ticks*. La conversion `float()` est indispensable : sans elle, la division est entière et toute durée inférieure à un jour est arrondie à zéro.

```text
div(
  float(sub(ticks(utcNow()), ticks(item()?['Dateder_x00e9_ception']))),
  864000000000
)
```

**Statut de clôture.**

```text
if(equals(variables('TypeAction'), 'Statut'),
   if(equals(variables('StatutFinal'), 'REJETE'), 'Rejeté', 'Clôturé'),
   'Transféré')
```

---

## 6. Modèle de données SharePoint

Deux listes, détaillées dans [`sharepoint/schema.md`](sharepoint/schema.md).

**`Journal des dossiers` : une ligne = un passage d'un dossier dans une équipe.**

| Colonne | Type | Alimentation |
|---|---|---|
| N° Dossier | Texte | Flux, depuis l'objet |
| Equipe/Etape | Choix | Flux, depuis les destinataires (repli : tag) |
| Equipe Précédente | Choix | Flux, depuis l'expéditeur |
| Type d'étape | Choix | Flux (`Traitement`, `Correction`) |
| Date de réception | Date et heure | Flux |
| Date fin | Date et heure | Flux, à la fermeture |
| Durée (Jours) | Nombre | Flux, jours calendaires |
| Statut | Choix | Flux (`En cours`, `Transféré`, `Clôturé`, `Rejeté`) |

**`Table de routage` : correspondance adresse mail → équipe**, une ligne par personne. Elle permet au flux de retrouver l'équipe de l'expéditeur et celle des destinataires.

Un jeu de données **fictif** est fourni dans [`sample-data/journal_exemple.csv`](sample-data/journal_exemple.csv) : trois dossiers, dont un parcours à cheval sur un week-end et un retour pour complément.

---

## 7. Power BI : modèle, calculs et pages

### 7.1 Chargement (Power Query)

Quatre opérations préparent la liste : navigation vers la liste SharePoint, conversion des types (dates, nombres), renommage des colonnes, puis sélection des colonnes utiles. Les métadonnées techniques de SharePoint (auteur, éditeur, type de contenu...) sont écartées.

### 7.2 Modèle et colonnes calculées

Le modèle compte deux tables : `Journal des dossiers` et `SLA_Cible` (un délai cible par équipe, saisi dans Power BI et modifiable équipe par équipe). Le code complet est dans [`power-bi/dax/calculated-columns.dax`](power-bi/dax/calculated-columns.dax).

| Colonne calculée | Rôle |
|---|---|
| `Groupe équipe` | Rattache chaque équipe à un groupe. Les valeurs inconnues tombent dans `À classer` : les fautes de saisie restent **visibles** au lieu de disparaître. |
| `Équipe SLA` | Groupe de l'équipe, sauf pour un acteur partagé entre deux circuits, qui prend le **segment du dossier**. |
| `Durée ouvrée (jours)` | Durée de l'étape **sans les samedis ni les dimanches**. |
| `SLA Cible (jours)` | Délai cible lu dans `SLA_Cible`. |
| `Ecart (jours)` | Durée ouvrée moins SLA cible. |
| `Dépassement SLA` | `Oui` si l'écart est positif. |

**Durée ouvrée.** Pour chaque jour compris entre la réception et la fin, on retire la part de ce jour située dans un week-end.

```dax
Durée ouvrée (jours) =
VAR s = 'Journal des dossiers'[Date_reception]
VAR e = 'Journal des dossiers'[Date_fin]
RETURN
    IF (
        ISBLANK ( s ) || ISBLANK ( e ),
        BLANK (),
        ( e - s )
            - SUMX (
                GENERATESERIES ( INT ( s ), INT ( e ), 1 ),
                VAR j = [Value]
                RETURN
                    IF (
                        WEEKDAY ( j, 2 ) >= 6,
                        MAX ( 0, MIN ( e, j + 1 ) - MAX ( s, j ) ),
                        0
                    )
            )
    )
```

**Acteur partagé entre deux circuits.** Un même acteur peut intervenir dans plusieurs circuits. Son temps est rattaché au segment du dossier, déduit des étapes commerciales de ce dossier.

```dax
Équipe SLA =
VAR d      = 'Journal des dossiers'[N_Dossier]
VAR e      = TRIM ( 'Journal des dossiers'[Equipe_Etape] )
VAR lignes = FILTER ( ALL ( 'Journal des dossiers' ), 'Journal des dossiers'[N_Dossier] = d )
VAR segment =
    SWITCH (
        TRUE (),
        COUNTROWS ( FILTER ( lignes, 'Journal des dossiers'[Groupe équipe] = "Corporate" ) ) > 0, "Corporate",
        COUNTROWS ( FILTER ( lignes, 'Journal des dossiers'[Groupe équipe] = "Retail" ) ) > 0,    "Retail",
        "À classer"
    )
RETURN
    IF ( e = "DIR_CLIENTELE", segment, 'Journal des dossiers'[Groupe équipe] )
```

### 7.3 Pourquoi des jours ouvrés

Prenons une étape ouverte le **vendredi à 17 h 22** et fermée le **lundi à 16 h 47**.

| Mesure | Durée | Verdict pour un SLA de 2 jours |
|---|---|---|
| Jours calendaires | 2,98 | Dépassement de 0,98 jour |
| **Jours ouvrés** | **0,98** | **Respecté** |

Sans l'exclusion des week-ends, le dispositif désignerait à tort l'équipe qui détient le dossier. Cet exemple figure dans le jeu de données fictif (`DEMO-0001`).

### 7.4 Pages du rapport

| Page | Contenu |
|---|---|
| **KPI** | Cartes : nombre de dossiers, dossiers en cours, durée moyenne, dossiers approuvés et rejetés. Durée moyenne par équipe. |
| **Dossiers** | Tableau des étapes avec code couleur sur la durée, matrice équipe × statut, filtre sur le statut. |
| **Détail équipe** | Respect du SLA par dossier et par groupe d'équipes, durée ouvrée cumulée. |
| **Détail Dossiers** | Parcours complet d'un dossier (clic droit → *Extraire*) : équipe, dates, durée, SLA cible, écart, dépassement. |

---

## 8. Décisions de conception

Trois approches ont été comparées avant de retenir celle qui répond le mieux aux contraintes.

| Option | Principe | Avantages et limites | Décision |
|---|---|---|---|
| **A. Bouton « Terminé »** | Le responsable valide chaque étape dans une approbation Power Automate. | Chronométrage précis, mais une action de plus à chaque étape, risque d'oubli, changement d'habitudes. | Écartée |
| **B. Lecture des mails avec un tag** | Les équipes ajoutent un tag à l'objet et mettent une boîte partagée en copie ; un flux lit les mails. | Aucune saisie hors de l'objet, s'appuie sur l'usage existant. Dépend du respect du tag. | **Retenue** |
| **C. Routage automatique et approbations multi-signataires** | Le flux envoie lui-même le dossier à l'équipe suivante et gère les signatures. | Circuit entièrement piloté, mais recoupe les fonctions de la solution Groupe. Complexe : étapes répétées, retours vers une équipe quelconque. | Écartée |

### Un périmètre volontairement limité

L'analyse du cadrage de la solution d'instruction de crédit du Groupe a montré que la **gestion des seuils de délégation** et le **reporting opérationnel** y étaient déjà prévus. J'ai donc **retiré du prototype** l'automatisation des approbations et du routage, que j'avais d'abord envisagée, pour ne pas créer de développement parallèle. Le dispositif :

- **ne décide rien**, ne note rien, n'automatise aucun envoi ;
- est positionné comme un **prototype à échéance déterminée**, avec une clause de caducité liée au déploiement de la solution Groupe ;
- documente les circuits et les indicateurs de pilotage comme contribution au cadrage de cette solution.

> Savoir retirer du périmètre ce qui fait doublon est une décision de conception à part entière.

### Du tag obligatoire à la déduction automatique

Dans la première version, l'équipe destinataire devait être saisie dans le tag. Les fautes de frappe faisaient échouer l'enregistrement de l'étape. L'équipe est désormais **déduite des adresses des destinataires** (table de correspondance), et le tag n'est plus qu'un **repli**. Les équipes n'ont plus qu'un tag à taper, voire aucun pour les transmissions.

---

## 9. Tests et résultats

### Scénarios de test

| Scénario | Résultat attendu | Statut |
|---|---|---|
| Ouverture d'un dossier par l'initiateur | Une étape `En cours` est créée pour l'équipe de l'initiateur | ✅ Validé |
| Transmission à l'équipe suivante | L'étape précédente est fermée (date de fin, durée, `Transféré`), une nouvelle étape est ouverte | ✅ Validé |
| Équipe destinataire déduite des adresses, sans tag | L'équipe correspondant au destinataire est enregistrée | ✅ Validé |
| Mail renvoyé ou reçu deux fois | Une seule étape subsiste ; date de réception du dernier envoi s'il date de moins de 30 minutes | ✅ Validé |
| Objet avec préfixe `RE:` ou espace entre deux tags | Le numéro de dossier est extrait correctement | ✅ Validé |
| Étape à cheval sur un week-end | Les samedis et dimanches sont retirés de la durée ouvrée | ✅ Validé (calcul vérifié sur exemple) |
| Clôture par `[STATUT-APPROUVE]` ou `[STATUT-REJETE]` | Dernière étape fermée, sans nouvelle étape | ⏳ Prévu, à observer en conditions réelles |
| Retour pour complément vers une équipe antérieure | Traité comme une transmission | ⏳ À observer en conditions réelles |

### Résultats

Au 22 octobre 2026, en phase de test avec des équipes pilotes :

| Indicateur | Valeur |
|---|---|
| Dossiers suivis | 7 |
| Étapes enregistrées | 25 (21 transférées, 4 en cours) |
| Équipes ayant enregistré au moins une étape | 8 |
| Saisie manuelle demandée aux équipes | **0** (hors tag dans l'objet) |

> Ces volumes valident le **fonctionnement** du dispositif. Ils sont trop faibles pour évaluer la performance des équipes : avec si peu d'étapes, une seule valeur élevée suffit à relever la moyenne d'une équipe. Il faudra compléter par la médiane et un percentile élevé dès que les volumes le permettront.

### Avant et après

| Critère | Avant | Avec Tracking |
|---|---|---|
| Mesure d'un délai | Capture d'écran, calcul à la main, dossier par dossier | Enregistrement automatique à chaque mail |
| Consolidation | Aucune | Journal unique, durées par équipe et par période |
| Localisation d'un dossier | Recherche dans les boîtes mail | Statut `En cours` et équipe détentrice |
| Comparaison à un délai cible | Impossible sans consolidation | SLA par équipe, écart et dépassement |
| Week-ends | Traités au cas par cas | Exclus automatiquement |
| Effort pour les équipes | Fournir des captures à la demande | Un tag dans l'objet, une adresse en copie |

---

## 10. Problèmes rencontrés et solutions

C'est la partie qui montre la méthode : chaque problème a été diagnostiqué à partir de l'historique d'exécution du flux (entrées et sorties brutes de chaque action).

| Problème | Cause | Solution |
|---|---|---|
| Droits insuffisants au démarrage | Création de site réservée à l'IT, compte pas encore provisionné | Prototype sur un environnement de test, puis reproduction ; demande ciblée à l'IT |
| `Group Shard is used in non-Groups URI` | Boîte créée comme groupe Microsoft 365 et non comme boîte partagée | Boîte remplacée par une boîte partagée Exchange |
| `Default folder Inbox not found` | Boîte neuve dont les dossiers n'étaient pas initialisés | Première ouverture dans Outlook sur le web, puis sélection du dossier depuis le sélecteur |
| Déclencheur resté muet | Message *« ce flux ne s'est pas exécuté depuis que son déclencheur a été modifié »* | Retest en mode automatique, puis envoi d'un vrai mail |
| Condition en erreur (`greater` sur texte et entier) | Comparaison de types différents | Expression typée : `greater(length(...), 0)` |
| Durées toutes égales à `0` | Division entière : toute durée inférieure à un jour arrondie à 0 | Conversion avec `float()` avant la division |
| Colonnes introuvables dans les expressions | SharePoint garde le nom interne d'origine (`Title`, `Dateder_x00e9_ception`) | Filtres par *Filtrer un tableau* plutôt que par requête OData ; lecture des noms internes dans les sorties brutes |
| Numéro de dossier erroné | Préfixe `RE:`, espace entre deux tags | Extraction par recherche du tag n'importe où dans l'objet, puis `trim()` |
| **Étapes d'autres dossiers fermées à tort** | Une boucle interne parcourait toutes les étapes ouvertes de tous les dossiers | Boucle restreinte à l'étape du dossier concerné |
| Lignes en double sans double envoi | Mail reçu en destinataire et en copie, « Répondre à tous », exécutions simultanées | Contrôle anti-doublon et exécution séquentielle |
| `Self reference is not supported` | Une action *Définir la variable* relisait la variable qu'elle modifiait | Le repli relit directement l'objet du mail |
| Équipe destinataire toujours vide | Le champ « À » est exposé sous le nom `toRecipients`, et non `to` | Lecture des **sorties brutes** du déclencheur, puis correction du nom du champ |
| Valeurs d'équipe hors liste refusées sans erreur visible | Colonne à choix stricte | Saisie hors liste autorisée, et groupe `À classer` dans Power BI pour repérer les écarts |

**Ce que j'en retiens :** un automatisme n'est fiable que si ses règles sont explicites et testées sur des **cas imparfaits** (renvois, retours, noms mal écrits, plusieurs dossiers en parallèle). La lecture de l'historique d'exécution, action par action, est l'outil de diagnostic le plus efficace.

---

## 11. Compétences démontrées

| Domaine | Compétences |
|---|---|
| **Automatisation** | Power Automate : déclencheurs, variables, conditions, boucles, expressions (`split`, `contains`, `union`, `ticks`...), contrôle de concurrence, diagnostic par l'historique d'exécution |
| **Données** | Modélisation SharePoint (une ligne par étape), colonnes à choix, table de correspondance, qualité des données |
| **Analytique** | Power Query, DAX (variables, `FILTER`, `ALL`, `SUMX`, `GENERATESERIES`, `RELATED`), calcul en jours ouvrés, SLA paramétrable |
| **Restitution** | Power BI : pages, matrice, extraction (*drillthrough*), mise en forme conditionnelle |
| **Conception** | Comparaison d'options, arbitrage, définition d'un périmètre, prise en compte des contraintes (droits, outils existants, cohabitation avec un projet Groupe) |
| **Conduite du changement** | Guide utilisateur, mémo de positionnement, documentation technique, présentation à la direction, intégration des retours |
| **Esprit critique** | Tests sur cas imparfaits, résultats présentés avec leurs limites, retrait du périmètre de ce qui fait doublon |

---

## 12. Limites et perspectives

### Limites actuelles

- **Dépendance au tag et aux adresses** : un mail sans numéro de dossier n'est pas suivi. Une adresse absente de la Table de routage oblige à utiliser le tag.
- **Erreur de destinataire** : un mail envoyé à la mauvaise équipe, puis renvoyé à la bonne, laisse une étape parasite de courte durée.
- **Mails rappelés** : non détectés (le connecteur ne propose aucun déclencheur pour un rappel).
- **Durée ouvrée simplifiée** : seuls les week-ends sont retirés. Les jours fériés et les heures de nuit sont comptés.
- **SLA provisoire** : un seuil par défaut, en attendant des valeurs validées par la direction.
- **Volumes faibles** : les résultats viennent de la phase de test.
- **Propriété du flux** : il s'exécute avec les connexions de son propriétaire.

### Perspectives

1. **Pérenniser** : transférer la propriété du flux à un compte de service et activer une alerte en cas d'échec.
2. **Affiner le calcul du temps** : exclure les jours fériés et limiter le calcul aux heures de travail.
3. **Gérer les corrections** : tag dédié pour annuler une étape saisie par erreur, et écarter les messages de rappel au niveau du déclencheur.
4. **Passer à des indicateurs statistiques robustes** : médiane, percentile élevé, dispersion des durées.
5. **Enrichir le suivi** : statut global par dossier, équipe à l'origine du dépassement, évolution du taux de respect dans le temps.
6. **Alimenter les colonnes complémentaires** (segment, montant) pour analyser les durées par type de dossier.

---

## 13. Reproduire ce projet

### Prérequis

- Microsoft 365 avec **SharePoint Online**, **Power Automate** (connecteurs standard uniquement, pas de connecteur premium) et **Power BI** (licence permettant de publier).
- Une **boîte aux lettres partagée** (Exchange Online) dont vous avez le contrôle complet. Elle doit être créée comme *boîte partagée*, et non comme groupe Microsoft 365.

### Étapes

1. **Créer le site SharePoint** et les deux listes décrites dans [`sharepoint/schema.md`](sharepoint/schema.md). Autoriser la saisie de valeurs hors liste sur les colonnes d'équipe.
2. **Renseigner la Table de routage** : une ligne par personne, une adresse une seule fois.
3. **Créer le flux** en suivant l'ordre et les expressions de [`power-automate/expressions.md`](power-automate/expressions.md). Régler le déclencheur en exécution séquentielle.
4. **Tester** chaque scénario du tableau de la section 9, en lisant les entrées et sorties brutes de chaque action dans l'historique d'exécution.
5. **Charger la liste dans Power Query**, ajouter la table `SLA_Cible`, puis créer les colonnes de [`power-bi/dax/calculated-columns.dax`](power-bi/dax/calculated-columns.dax).
6. **Construire les pages** du rapport et publier.
7. **Distribuer le guide** [`docs/guide-utilisateur.md`](docs/guide-utilisateur.md) aux équipes pilotes.

Pour essayer le modèle Power BI sans SharePoint, importez [`sample-data/journal_exemple.csv`](sample-data/journal_exemple.csv) : il reproduit la structure du journal, avec des données fictives.

---

## 14. Structure du dépôt

```text
tracking-workflow/
├── README.md                          ← ce document
├── docs/
│   └── guide-utilisateur.md           ← guide remis aux équipes
├── power-automate/
│   └── expressions.md                 ← actions et expressions du flux, annotées
├── power-bi/
│   └── dax/
│       └── calculated-columns.dax     ← colonnes calculées (DAX)
├── sharepoint/
│   └── schema.md                      ← modèle de données des deux listes
└── sample-data/
    └── journal_exemple.csv            ← jeu de données fictif
```

---

## 15. Confidentialité et données

Ce dépôt documente un projet réalisé dans le cadre d'un stage. Il est volontairement **générique** :

- aucune donnée réelle, aucun nom de personne, aucune adresse mail, aucun numéro de dossier de l'organisation ;
- les codes d'équipe (`CHARGE_AFFAIRES`, `ANALYSTE`...) et les adresses (`exemple.org`) sont des valeurs de démonstration ;
- le jeu de données `sample-data/journal_exemple.csv` est entièrement fictif.

---

## 16. Auteur

**Mamadou Seydou Diallo**, étudiant en Master 2 Mathématiques appliquées (Probabilités et statistiques), Université de Lorraine.

- LinkedIn : www.linkedin.com/in/msdiallo-data-scientist
- E-mail : msdiallo1441@gmail.com

> Projet réalisé pendant un stage de fin d'études. Les retours sont les bienvenus.
