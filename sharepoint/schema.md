# Modèle de données SharePoint

Le dispositif utilise deux listes dans un même site SharePoint Online.

## 1. Liste `Journal des dossiers`

**Une ligne = un passage d'un dossier dans une équipe.** Un dossier génère donc autant de lignes que d'étapes traversées, retours inclus.

| Colonne | Type SharePoint | Alimentation | Remarque |
|---|---|---|---|
| `N° Dossier` | Texte (colonne `Title` renommée) | Flux, depuis l'objet du mail | Nom interne : `Title` |
| `Equipe/Etape` | Choix | Flux, depuis les adresses des destinataires (repli : tag `EQUIPE`) | Équipe qui détient le dossier |
| `Equipe Précédente` | Choix | Flux, depuis l'adresse de l'expéditeur | Équipe qui a envoyé le mail |
| `Type d'étape` | Choix (`Traitement`, `Correction`) | Flux | `Traitement` par défaut |
| `Date de réception` | Date et heure | Flux (`utcNow()`) | Nom interne : `Dateder_x00e9_ception` |
| `Date fin` | Date et heure | Flux, à la fermeture de l'étape | Vide tant que l'étape est ouverte |
| `Durée (Jours)` | Nombre | Flux, à la fermeture | Jours **calendaires** |
| `Statut` | Choix (`En cours`, `Transféré`, `Clôturé`, `Rejeté`) | Flux | |
| `Commentaire` | Texte | Libre | Non alimentée par le flux |
| `Responsable assigné` | Texte | Libre | Non alimentée par le flux |
| `Segment du client` | Choix | Libre | Non alimentée par le flux |
| `Montant du prêt (M)` | Nombre | Libre | Non alimentée par le flux |
| `Lien fichier` | Lien hypertexte | Libre | Non alimentée par le flux |

### Points d'attention

- Les colonnes `Equipe/Etape` et `Equipe Précédente` sont des **colonnes à choix**, avec **saisie de valeurs hors liste autorisée**. Sans cette option, une valeur mal orthographiée serait refusée sans message d'erreur visible et l'étape serait perdue. Les écarts sont ensuite repérés dans Power BI par le groupe `À classer`.
- SharePoint **conserve le nom interne d'origine** d'une colonne renommée (`Title`) ou accentuée (`Dateder_x00e9_ception`). Les expressions Power Automate utilisent ces noms internes.
- Une étape ouverte n'a ni `Date fin` ni `Durée (Jours)` : elle porte le statut `En cours`.

## 2. Liste `Table de routage`

Table de correspondance entre **adresses mail et équipes**. Le flux l'interroge deux fois par mail : pour retrouver l'équipe de l'expéditeur et l'équipe des destinataires.

| Colonne | Type | Rôle |
|---|---|---|
| `Equipe / Acteur actuel` | Texte (colonne `Title` renommée) | Code de l'équipe, identique aux choix du journal |
| `Adresse mail` | Texte | Adresse complète d'**une** personne (nom interne : `Adressemail`) |
| `Equipe suivante` | Texte | Colonne documentaire, non utilisée par le flux |

Exemple (adresses fictives) :

| Equipe / Acteur actuel | Adresse mail | Equipe suivante |
|---|---|---|
| `CHARGE_AFFAIRES` | `prenom1.nom1@exemple.org` | `ASSISTANTE` |
| `CHARGE_AFFAIRES` | `prenom2.nom2@exemple.org` | `ASSISTANTE` |
| `ASSISTANTE` | `prenom3.nom3@exemple.org` | `CHARGE_AFFAIRES` |

Règles :

- **Une ligne par personne** : deux personnes d'une même équipe ont chacune leur ligne.
- **Une adresse ne doit apparaître qu'une seule fois** dans toute la table, sinon l'équipe détectée devient imprévisible.
- La colonne `Equipe suivante` reste documentaire : un même acteur peut intervenir à deux moments d'un circuit, et un retour peut viser n'importe quelle équipe antérieure. Un routage automatique aurait donc été trompeur.
