# Flux Power Automate : actions et expressions

Ce document recense, dans l'ordre d'exécution, les actions du flux `Suivi des dossiers` et les expressions qu'elles utilisent. Les expressions sont présentées sur plusieurs lignes pour la lisibilité ; dans Power Automate, elles se saisissent sur une seule ligne, dans l'onglet **Expression** du champ.

Les libellés d'équipe (`CHARGE_AFFAIRES`, `ANALYSTE`...) sont des codes génériques.

## 0. Déclencheur

| Réglage | Valeur |
|---|---|
| Déclencheur | Office 365 Outlook : **À l'arrivée d'un nouvel e-mail (V3)** |
| Dossier surveillé | Boîte de réception de la boîte partagée de suivi |
| Filtre d'objet | `[DOSSIER-` |
| Pièces jointes | Non incluses |
| Contrôle d'accès concurrentiel | **Activé, parallélisme = 1** (exécutions séquentielles) |

Le contrôle de concurrence évite que deux exécutions simultanées du même mail créent deux lignes : sans lui, aucune des deux ne « voit » l'autre.

## 1. Variables de travail

Sept variables de type chaîne sont initialisées au début du flux.

### `NumeroDossier`

Texte entre `[DOSSIER-` et le `]` suivant. La recherche du tag est indépendante de sa position : elle ignore un préfixe `RE:` ou un espace entre deux tags.

```
trim(
  split(
    split(triggerOutputs()?['body/subject'], '[DOSSIER-')[1],
    ']'
  )[0]
)
```

### `EquipeDestinataire` (valeur initiale, lue dans le tag)

Vide si le mail ne contient pas de tag `[EQUIPE-…]`.

```
if(
  contains(triggerOutputs()?['body/subject'], '[EQUIPE-'),
  split(split(triggerOutputs()?['body/subject'], '[EQUIPE-')[1], ']')[0],
  ''
)
```

### `TypeAction`

Distingue une transmission d'une clôture.

```
if(contains(triggerOutputs()?['body/subject'], '[STATUT-'), 'Statut', 'Equipe')
```

### `StatutFinal`

Valeur du tag `[STATUT-…]` (`APPROUVE` ou `REJETE`), vide sinon.

```
if(
  equals(variables('TypeAction'), 'Statut'),
  split(split(triggerOutputs()?['body/subject'], '[STATUT-')[1], ']')[0],
  ''
)
```

### `EquipePrecedente`

Chaîne vide à l'initialisation. Elle est remplie à l'étape 2.

### `Destinataires`

Adresses du champ « À », normalisées : minuscules, sans espaces, séparées et encadrées par des `;`. Les `;` de début et de fin évitent qu'une adresse soit reconnue à l'intérieur d'une autre.

> ⚠️ Le champ « À » est exposé par ce déclencheur sous le nom **`toRecipients`**, et non `to` (qui reste vide). Cette différence ne se voit que dans les **sorties brutes** du déclencheur.

```
concat(';',
  replace(replace(replace(replace(replace(
    toLower(string(coalesce(triggerOutputs()?['body/toRecipients'], ''))),
    '<', ';'), '>', ';'), ',', ';'), '"', ';'), ' ', ''),
';')
```

### `EstDoublon`

Initialisée plus loin (voir l'étape 5).

## 2. Équipe expéditrice

1. **Obtenir les éléments** sur la liste `Table de routage` (sans filtre : la table est petite).
2. **Filtrer un tableau** : `Adressemail` est égal à l'adresse de l'expéditeur.

```
triggerOutputs()?['body/from']
```

3. **Appliquer à chacun** sur le résultat, avec **Définir la variable** `EquipePrecedente` :

```
item()?['Title']
```

## 3. Équipe destinataire (déduite des adresses)

Les adresses du champ « À » sont cherchées dans la Table de routage. Si elles correspondent à **une seule équipe**, c'est l'équipe destinataire, **même sans tag**. Sinon, le flux se rabat sur le tag.

### Action `FiltreDestinataires` (Filtrer un tableau, mode avancé)

**From** : résultat de la lecture de la Table de routage.

```
@and(
  greater(length(trim(coalesce(item()?['Adressemail'], ''))), 0),
  contains(
    variables('Destinataires'),
    concat(';', toLower(trim(coalesce(item()?['Adressemail'], ''))), ';')
  )
)
```

La première condition écarte les lignes sans adresse, qui seraient sinon considérées comme présentes.

### Action `SelectEquipes` (Sélectionner, mode texte)

**From** : corps de `FiltreDestinataires`. **Mappage** (mode texte, pas clé/valeur) :

```
item()?['Title']
```

### Action `Définir la variable` : `EquipeDestinataire`

```
if(
  and(
    equals(variables('TypeAction'), 'Equipe'),
    equals(length(union(body('SelectEquipes'), body('SelectEquipes'))), 1)
  ),
  first(body('SelectEquipes')),
  if(
    contains(triggerOutputs()?['body/subject'], '[EQUIPE-'),
    split(split(triggerOutputs()?['body/subject'], '[EQUIPE-')[1], ']')[0],
    ''
  )
)
```

- `union(x, x)` supprime les doublons : plusieurs personnes d'une même équipe comptent pour une seule équipe.
- Si les destinataires correspondent à **deux équipes différentes** ou à aucune, le flux utilise le tag.
- La variable **ne se relit pas elle-même** : Power Automate refuse qu'une action `Définir la variable` utilise la variable qu'elle modifie (`Self reference is not supported`). Le repli relit donc directement l'objet du mail.

## 4. Étape ouverte du dossier

1. **Obtenir les éléments** sur le `Journal des dossiers`, filtre OData `Statut eq 'En cours'`.
2. **Filtrer un tableau** : `Title` (le numéro de dossier) est égal à `NumeroDossier`.

Le filtre par numéro est fait dans « Filtrer un tableau » plutôt que dans la requête OData, pour éviter de manipuler les noms internes SharePoint dans la requête.

Existence d'une étape ouverte :

```
greater(length(body('Filtrer_un_tableau')), 0)
```

## 5. Contrôle anti-doublon

Si l'étape ouverte du dossier est déjà celle de l'équipe destinataire, le mail n'est pas un vrai transfert.

### Variable `EstDoublon`

```
if(
  equals(length(body('Filtrer_un_tableau')), 0),
  'Non',
  if(
    equals(
      toLower(trim(string(first(body('Filtrer_un_tableau'))?['Equipe_x002f_Etape']?['Value']))),
      toLower(trim(variables('EquipeDestinataire')))
    ),
    'Oui',
    'Non'
  )
)
```

Les actions des étapes 6 et 7 ne s'exécutent que si `EstDoublon` est égal à `Non`.

### Mise à jour d'un doublon

Si `EstDoublon` vaut `Oui`, aucune étape n'est créée ni fermée. Si l'étape ouverte a **moins de 30 minutes**, sa date de réception est remplacée par celle du dernier mail. Sinon, la date d'origine est conservée.

`18000000000` ticks = 30 minutes.

```
if(
  less(
    sub(ticks(utcNow()),
        ticks(first(body('Filtrer_un_tableau'))?['Dateder_x00e9_ception'])),
    18000000000
  ),
  utcNow(),
  first(body('Filtrer_un_tableau'))?['Dateder_x00e9_ception']
)
```

## 6. Clôture de l'étape ouverte

Condition : une étape ouverte existe **et** `EstDoublon` vaut `Non`. Pour l'étape trouvée (boucle limitée à cette seule ligne), l'action **Mettre à jour l'élément** renseigne :

| Champ | Valeur |
|---|---|
| `Date fin` | `utcNow()` |
| `Statut` | voir ci-dessous |
| `Durée (Jours)` | voir ci-dessous |

### Statut

```
if(
  equals(variables('TypeAction'), 'Statut'),
  if(equals(variables('StatutFinal'), 'REJETE'), 'Rejeté', 'Clôturé'),
  'Transféré'
)
```

### Durée en jours calendaires

Un jour = 864 000 000 000 ticks. La conversion `float()` est **indispensable** : sans elle, la division est entière et toute durée inférieure à un jour est arrondie à `0`.

```
div(
  float(sub(ticks(utcNow()), ticks(item()?['Dateder_x00e9_ception']))),
  864000000000
)
```

## 7. Création de l'étape de l'équipe destinataire

Condition : `TypeAction` est différent de `Statut` **et** `EstDoublon` vaut `Non`. L'action **Créer un élément** renseigne :

| Champ | Valeur |
|---|---|
| `Title` (N° Dossier) | `NumeroDossier` |
| `Equipe/Etape` | `EquipeDestinataire` |
| `Equipe Précédente` | `EquipePrecedente` |
| `Date de réception` | `utcNow()` |
| `Statut` | `En cours` |
| `Type d'étape` | `Traitement` |

Un mail `[STATUT-…]` ne crée donc aucune nouvelle ligne : il ferme la dernière étape, et le dossier est terminé.

## Ordre des blocs dans le flux

```
Déclencheur
 ├─ Initialiser NumeroDossier, EquipeDestinataire, EquipePrecedente, TypeAction, StatutFinal
 ├─ Équipe expéditrice  : Obtenir les éléments → Filtrer un tableau → Appliquer à chacun
 ├─ Initialiser Destinataires
 ├─ FiltreDestinataires → SelectEquipes → Définir EquipeDestinataire
 ├─ Étape ouverte       : Obtenir les éléments → Filtrer un tableau
 ├─ Initialiser EstDoublon
 ├─ Condition (étape ouverte et pas de doublon)  → clôture
 ├─ Condition (transmission et pas de doublon)   → création
 └─ Condition (doublon)                          → mise à jour de la date de réception
```
