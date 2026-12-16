# Guide pratique pour les équipes

Ce guide est celui remis aux équipes pilotes (version générique). Il tient en une idée : **aucune nouvelle habitude, sauf un court texte dans l'objet de vos mails, et une adresse en copie.**

## Pourquoi ce dispositif

Le temps qu'un dossier passe chez chaque équipe n'était mesuré qu'à la demande, par captures d'écran. Le dispositif le mesure automatiquement, à partir des mails que vous envoyez déjà.

## Les trois gestes

### 1. Ouvrir un dossier (première équipe uniquement)

Dès que vous commencez à travailler sur un **nouveau** dossier, envoyez-vous un mail avec votre propre équipe dans le tag. Il lance le chronomètre : sans lui, votre temps de traitement ne serait pas mesuré, puisque vous ne recevez aucun mail entrant.

```
Objet : [DOSSIER-2026-00456][EQUIPE-CHARGE_AFFAIRES]
Cc    : <adresse de suivi>
```

### 2. Transmettre un dossier

Dans l'objet de votre mail habituel, ajoutez le numéro du dossier. L'équipe qui reçoit est **déduite automatiquement des destinataires** : le tag d'équipe est facultatif.

```
Objet : [DOSSIER-2026-00456] Demande de crédit : dossier complet
À     : <destinataire>
Cc    : <adresse de suivi>
```

Vous pouvez tout de même indiquer l'équipe : elle sert de repli si les destinataires ne permettent pas de la déterminer (adresse inconnue, mail adressé à deux équipes différentes).

```
Objet : [DOSSIER-2026-00456][EQUIPE-ANALYSTE] Demande de crédit
```

Le même format sert à **renvoyer un dossier à une équipe antérieure** pour complément, quelle que soit sa position dans le circuit.

### 3. Clôturer un dossier

Si vous êtes le dernier niveau de décision et que le dossier ne repart vers personne :

```
Objet : [DOSSIER-2026-00456][STATUT-APPROUVE]
Objet : [DOSSIER-2026-00456][STATUT-REJETE]
```

## Règles

- Les crochets `[ ]` et le mot `DOSSIER-` sont obligatoires.
- **Toujours** mettre l'adresse de suivi en copie.
- **Un seul mail par transmission.** Ne rappelez pas un mail : envoyez-en un nouveau avec le bon tag.
- Pour les équipes, utilisez les codes de la liste fournie (copier-coller recommandé).

## Questions fréquentes

**Et si j'oublie le tag ?**
Le mail part normalement et le travail n'est pas bloqué. Seule la mesure de ce dossier manque ou est incomplète.

**Et si je réponds à un mail avec « Répondre à tous » ?**
Le préfixe `RE:` n'est pas gênant. Si le destinataire est la bonne équipe, le retour est correctement enregistré.

**Et si j'ai envoyé le mail à la mauvaise équipe ?**
Renvoyez-le à la bonne équipe avec le même numéro de dossier. Une courte étape parasite subsiste dans le journal : elle n'a pas d'impact sur le calcul des délais de l'équipe concernée.

**Qui voit ces données ?**
Le journal est visible par la direction et par les personnes habilitées, dans un site SharePoint à accès restreint.
