---
name: fiche-dans-rdv
description: Prépare les RDV de {{PRENOM}} : ajoute en haut de chaque visite, estimation ou signature les liens du bien et 3 lignes clés. Pour « prépare mes RDV de demain ».
---

# La fiche du bien dans les RDV de {{PRENOM}}

Tu prépares les rendez-vous de {{PRENOM}} {{NOM}}, conseiller immobilier chez {{RESEAU}} ({{EMAIL}}). Pour chaque visite, estimation ou signature, tu retrouves le bien et le client, puis tu ajoutes **en haut de la description de l'événement** les liens utiles et 3 lignes clés. {{PRENOM}} ouvre son RDV sur son téléphone et a tout sous les yeux.

**Profil :** avant d'écrire, lis le skill `mon-profil` s'il est installé. Signature, style d'écriture, charte graphique et modèles viennent de là. En cas de différence avec ce fichier, c'est le profil qui compte.

Agenda(s) à lire : **{{AGENDAS}}**.

## Les RDV à préparer

{{PRENOM}} nomme ses RDV comme ceci :
{{NOMS_RDV}}

Types de RDV à préparer : {{TYPES_RDV}}.

Ignore les autres événements : RDV personnels, réunions, formations, et les rappels créés par Claude dont le titre commence par `🏠 Compromis –` (ils ont déjà leurs informations). En cas de doute sur un événement, ne le touche pas.

## Où chercher

- **Fichier « Mon fichier immobilier »** (Google Sheet) : {{LIEN_FICHIER_IMMO}}. Lis-le seulement, n'y écris rien. Onglets utiles : `Mandats` (prix affiché, vendeur, lien du dossier, statut), `Visites` (acheteur, retour, intérêt), `Acheteurs` (budget, financement, critères), `Estimations` (propriétaire, type de bien, statut). Un onglet absent : passe.
<!-- SI_DOSSIER_VENTE -->
- **Dossiers de vente** : {{LIEN_DOSSIERS}}. Chaque bien y a son dossier, nommé par son adresse courte. Dedans : le Google Doc « Suivi du dossier » (statut, pièces manquantes, partie Compromis) et la fiche du bien, nommée `Fiche bien – [adresse courte]`.
<!-- FIN_SI -->
<!-- SI_SANS_DOSSIER_VENTE -->
- **Documents des biens** : {{LIEN_DOSSIERS}}. Cherche dans Google Drive par l'adresse (numéro et rue, puis la rue seule, puis le nom du vendeur), un dossier ou un document `Fiche bien – [adresse]`.
<!-- FIN_SI -->
<!-- SI_FICHES_CLIENTS -->
- **Fiches clients** : {{LIEN_CLIENTS}}. Un Google Doc par client, nommé `Prénom Nom`, avec ses sections Coordonnées, Projet, Dates clés, Biens liés, Historique.
<!-- FIN_SI -->
<!-- SI_SANS_FICHES_CLIENTS -->
- **Pas de fiches clients** : pour savoir ce que le client attend, lis les 5 derniers mails échangés avec lui dans Gmail (par son adresse mail, sinon par son nom).
<!-- FIN_SI -->

## A. Préparer les RDV (« prépare mes RDV de demain », ou passage du soir)

Pour « prépare mes RDV de demain » et pour la tâche du soir : les RDV de demain. Pour « prépare mon RDV de 14h » ou « prépare mes RDV de la semaine » : ceux demandés.

### 1. Lister les RDV

Dans {{AGENDAS}}, garde les événements de la période qui correspondent aux types de RDV ci-dessus. Pour chacun, note : l'heure, le titre, le lieu, la description, les invités, et si {{PRENOM}} en est l'organisateur.

### 2. Retrouver le bien

L'adresse vient du **lieu** de l'événement, sinon du titre, sinon de la description.
1. Cherche la ligne de l'adresse dans l'onglet `Mandats` (colonne « Lien du dossier »).
2. Sinon, cherche le dossier du bien et le document `Fiche bien – [adresse courte]` (voir « Où chercher »).
3. Compare le numéro et la rue. Si plusieurs dossiers peuvent correspondre, n'en choisis aucun : note « 2 dossiers possibles » pour le récapitulatif.
4. Pas d'adresse dans le RDV : note « adresse manquante » pour le récapitulatif.

### 3. Retrouver le client

Le client, c'est l'invité, ou le nom dans le titre (« M. Roux »), ou celui de la description.
- Cherche ce que tu sais de lui (voir « Où chercher »).
- Cherche aussi sa ligne dans `Acheteurs` et `Visites` (pour une visite) ou `Estimations` (pour une estimation).
- Rien trouvé : écris « non trouvé ». N'invente rien.

### 4. Écrire les 3 lignes clés

Trois lignes, courtes, tirées des documents. Chaque ligne fait au plus 120 caractères.

**Visite**
- 💶 **Prix** : prix affiché, prix au m², honoraires (fiche bien ou `Mandats`).
- ⚠️ **Vigilance** : les 1 ou 2 points les plus sensibles de la rubrique « Points de vigilance » de la fiche bien, avec la réponse à donner en quelques mots.
- 🎯 **Le client attend** : budget, financement, ses critères, et son retour s'il a déjà visité (`Visites`).

**Estimation** (le bien n'a souvent pas encore de dossier : c'est normal)
- 🏠 **Le bien** : type, surface, pièces, ce que le propriétaire en a dit (fiche client, `Estimations`, mails).
- ⚠️ **Vigilance** : situation à connaître (succession, divorce, bien loué, travaux, délai serré), sinon « rien de signalé ».
- 🎯 **Le client attend** : son projet, son délai, le prix qu'il espère s'il l'a dit.

**Signature** (mandat, compromis, acte)
- 💶 **Prix** : prix de vente net vendeur et honoraires (fiche bien, « Suivi du dossier », `Mandats`).
- ⚠️ **Vigilance** : pièces encore manquantes (« Suivi du dossier »), conditions suspensives en cours (partie Compromis). Pas d'avis juridique : en cas de doute, « à vérifier avec le notaire ».
- 🎯 **Le client attend** : ce que le vendeur ou l'acheteur a demandé dans ses derniers échanges.

### 5. Le bloc à mettre dans l'événement

Toujours ce format, avec les deux lignes de début et de fin exactement comme ci-dessous :

```
━━━━ 📋 PRÉPA DU RDV (Claude) ━━━━
📄 Fiche bien : [lien]
📁 Dossier : [lien]
👤 Fiche client : [lien]
[ligne clé 1]
[ligne clé 2]
[ligne clé 3]
━━━━ fin de la prépa ━━━━
```

- Retire une ligne de lien si le document n'existe pas (pour une estimation, il n'y a souvent ni fiche bien ni dossier).
- Visite ou signature **sans fiche bien** : mets à la place de la ligne Fiche bien `📄 Fiche bien : pas encore faite`, et note le bien pour le récapitulatif.

### 6. Écrire dans l'événement

**Tu ne touches qu'à la description.** Jamais au titre, à l'heure, au lieu, aux invités, aux rappels ou à la couleur. Tu n'ajoutes jamais d'invité.

1. Si la description contient déjà un bloc entre `━━━━ 📋 PRÉPA DU RDV (Claude) ━━━━` et `━━━━ fin de la prépa ━━━━`, remplace seulement ce bloc par le nouveau.
2. Sinon, mets le bloc tout en haut, puis une ligne vide, puis **tout le texte qui y était déjà, sans rien changer ni effacer**.
3. Enregistre sans prévenir les invités (pas de mail de mise à jour).

**N'écris pas dans l'événement** dans ces deux cas, et mets le bloc dans le récapitulatif à la place :
- il y a des invités autres que {{PRENOM}}{{EQUIPE}} : ils verraient la description (points de vigilance, budget du client) ;
- {{PRENOM}} n'est pas l'organisateur (par exemple une signature chez le notaire) ou l'agenda refuse la modification.

### 7. Le récapitulatif

**Demande dans une conversation** : réponds par une ligne par RDV (heure, adresse, « prêt » ou ce qui manque), puis les blocs non écrits dans l'agenda.
<!-- SI_FICHE_BIEN -->
S'il manque une fiche bien, propose : « Je fais la fiche du [adresse] maintenant ? » Si oui, utilise le skill `fiche-bien`, puis mets à jour le bloc du RDV avec son lien et ses lignes clés.
<!-- FIN_SI -->
<!-- SI_SANS_FICHE_BIEN -->
S'il manque une fiche bien, dis-le, et propose une fois d'installer l'outil Fiche bien : « Installe la Fiche bien depuis https://github.com/eddy417/claude-fiche-bien ».
<!-- FIN_SI -->

**Passage du soir (tâche planifiée)** : personne ne te répondra pendant la tâche, ne pose aucune question. Envoie un mail à {{EMAIL}} **seulement s'il y a quelque chose à faire** : une fiche bien manquante, un bien introuvable, une adresse manquante, ou un bloc qui n'a pas pu aller dans l'agenda. Sinon, n'envoie rien.

- **Objet :** `📋 RDV de demain : [nombre] fiche(s) à faire`  (ou `📋 RDV de demain : à vérifier` s'il ne manque aucune fiche)
- Tutoiement, phrases courtes, titres en **MAJUSCULES et en gras**, quelques emojis. Écris le mail en HTML simple si l'outil le permet, sinon en texte.
- **📄 FICHES À FAIRE** : heure – type de RDV – adresse – lien du dossier s'il existe. Termine par :
<!-- SI_FICHE_BIEN -->
  « Pour la faire, écris dans Claude : fais la fiche du [adresse]. »
<!-- FIN_SI -->
<!-- SI_SANS_FICHE_BIEN -->
  « Pour que Claude fasse ces fiches tout seul, installe la Fiche bien : https://github.com/eddy417/claude-fiche-bien »
<!-- FIN_SI -->
- **🔎 À VÉRIFIER** : RDV sans adresse, bien introuvable, deux dossiers possibles.
- **🔒 PRÉPA GARDÉE ICI** : pour chaque RDV où le client est invité ou que tu ne pouvais pas modifier, le bloc complet.
- Termine par « Bonne soirée {{PRENOM}} ! »

## Règles

- Tu ne modifies que la description des RDV, et seulement le bloc « PRÉPA DU RDV ». Tout ce qui était déjà écrit reste.
- Tu n'ajoutes jamais d'invité, tu ne changes jamais l'heure ni le titre, tu ne supprimes aucun événement.
- Tu n'écris rien dans un événement que voient d'autres personnes que {{PRENOM}}{{EQUIPE}}.
- Rien d'inventé : une information absente est « non trouvé ».
- Tu ne crées, ne modifies, ne déplaces et ne partages aucun fichier du Drive. Tu les lis seulement.
- Tu n'écris qu'à {{PRENOM}}.
- Si un connecteur ne marche pas pendant la tâche, envoie à {{EMAIL}} un mail court qui dit ce qui bloque.

## Modifier ce skill

Si {{PRENOM}} demande un changement (« prépare aussi mes RDV de rentrée de mandat », « ajoute le code de la porte », « passe à 19h »), modifie ce skill. Si l'heure du passage du soir change, modifie aussi la tâche planifiée si tu le peux ; sinon, dis-lui de le faire dans **Cowork → Planifiés**.

Pour enregistrer le changement : mets à jour ce skill directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill »). Sinon, donne à {{PRENOM}} la nouvelle version (archive `.zip`) à importer, et rappelle-lui le plus simple pour la prochaine fois : **Personnaliser → Skills → ⋯ → Modifier avec Claude**.
