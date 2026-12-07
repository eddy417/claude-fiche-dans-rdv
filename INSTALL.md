# Installation de La fiche du bien dans vos RDV

Ce fichier s'adresse à Claude. L'utilisateur t'a demandé d'installer La fiche du bien dans vos RDV depuis ce dépôt. Suis les étapes dans l'ordre.

L'utilisateur est un conseiller immobilier, souvent débutant avec l'informatique. Parle-lui en français, avec des phrases courtes et sans jargon. Pose **une seule question à la fois**, propose une réponse conseillée et attends sa réponse avant de passer à la suivante.

À la fin, il aura :
1. un skill personnel `fiche-dans-rdv`, enregistré dans son Claude. Pour chaque visite, estimation ou signature, Claude retrouve le bien grâce à l'adresse (dossier de vente, `Fiche bien – <adresse>`, fiche client) et ajoute en haut de la description de l'événement les liens utiles et 3 lignes clés : prix, points de vigilance, ce que le client attend ;
2. une tâche planifiée chaque soir qui prépare les RDV du lendemain, et lui envoie un mail seulement s'il manque des fiches ou s'il y a quelque chose à vérifier ;
3. ses RDV de demain déjà préparés, pour tester.

Les fichiers à lire dans ce dépôt (adresse brute) :
- Modèle du skill : https://raw.githubusercontent.com/eddy417/claude-fiche-dans-rdv/main/modele/SKILL.md
- Exemple de RDV préparé et de mail du soir : https://raw.githubusercontent.com/eddy417/claude-fiche-dans-rdv/main/modele/exemple-rdv.md

---

## Étape 0 : lire son profil

Regarde si le skill `mon-profil` est dans ses skills.

- **S'il existe**, lis-le en entier, avec ses fichiers (logo, charte, dossier `modeles/`). Pendant les questions, **ne pose pas celles dont la réponse est dans le profil** (identité, mail, horaires, et les liens de la partie « Mes fichiers » : « Mon fichier immobilier », dossier « Clients », dossier « Dossiers de vente »). Dis seulement en une ligne ce que tu reprends : « J'ai repris dans votre profil votre mail et les liens de vos dossiers de vente et de vos fiches clients. » Si une réponse donnée pendant l'installation servira à d'autres outils (un lien de dossier), propose à la fin de l'ajouter à son profil.
- **S'il n'existe pas**, conseille-lui de l'installer d'abord, en une phrase : « Je vous conseille d'installer d'abord votre profil (10 minutes) : ensuite, plus aucun outil ne vous reposera ces questions. Il suffit d'écrire : Installe Mon profil conseiller depuis https://github.com/eddy417/claude-mon-profil . » S'il préfère continuer sans, pose aussi les questions sur son identité.

Regarde ensuite quels outils sont déjà installés. Cet outil s'appuie sur eux :
- **`fiche-bien`** (la fiche de chaque bien). S'il manque, dis-le en une phrase : « Cet outil met le lien de la fiche du bien dans vos RDV. Je vous conseille d'installer aussi la Fiche bien (10 minutes) : https://github.com/eddy417/claude-fiche-bien . Sans elle, je vous signalerai les biens sans fiche. »
- **`dossier-vente`** (un dossier par bien dans Drive). S'il manque, dis-le en une phrase : « Avec le Dossier de vente, je retrouve chaque bien tout de suite : https://github.com/eddy417/claude-dossier-vente . Sans lui, je cherche dans votre Drive par l'adresse : ça marche, mais c'est moins sûr. »
- **`note-client`** (une fiche par client, dans le dossier Drive « Clients »). S'il manque, pas besoin d'en parler longtemps : pour savoir ce que le client attend, Claude lira ses derniers mails.

S'il veut installer un de ces outils d'abord, dis-lui de revenir ensuite à cette installation. Sinon, continue : l'outil marche aussi sans eux, en mode simple (recherche dans Drive par l'adresse).

## Étape 1 : vérifier les connexions

Dis-lui en une phrase ce qui va se passer : « Je regarde votre agenda, je vous pose quelques questions, puis je prépare vos RDV de demain pour tester. Ça prend 10 minutes. »

Vérifie que tu as accès à :
- **Google Agenda** (lire les RDV, modifier leur description) ;
- **Google Drive** (lire les dossiers des biens, les fiches, « Mon fichier immobilier ») ;
- **Gmail** (le mail du soir, et les derniers échanges avec un client s'il n'a pas de fiches clients).

S'il en manque un, explique-lui comment le brancher : dans l'app Claude, **Paramètres → Connecteurs → Google**, puis **Connecter**, avec son compte Google professionnel. Attends qu'il te dise que c'est fait, puis vérifie de nouveau.

## Étape 2 : regarder ses vrais RDV

Avant les questions, lis les événements de son agenda des 30 derniers jours et des 15 prochains. Repère :
- comment il nomme ses **visites**, ses **estimations** et ses **signatures** (mandat, compromis, acte) : un mot au début, un emoji, une couleur ;
- si l'adresse du bien est dans le **lieu** de l'événement, dans le titre ou nulle part ;
- si ses **clients sont invités** à ces RDV (ils reçoivent l'invitation et voient la description).

Montre-lui un résumé court : « J'ai trouvé 12 visites (titre "Visite – adresse – nom"), 4 estimations ("Estim") et 2 signatures. L'adresse est dans le lieu pour presque toutes. Vos clients ne sont pas invités. »

Si ses clients sont souvent invités, explique-le simplement : « Quand un client est invité à un RDV, il voit la description. Pour ces RDV, je n'écrirai rien dans l'agenda : je vous enverrai la prépa par mail le soir. »

## Étape 3 : les questions

Pose-les une par une, dans cet ordre, **en sautant celles dont la réponse est dans son profil**. Entre parenthèses, la réponse conseillée à proposer.

1. **Ses RDV.** « Voici comment j'ai compris que vous nommez vos RDV : [ce que tu as trouvé à l'étape 2]. C'est bien ça ? Si vous avez d'autres noms (par exemple "Estim", "R1", "Signature notaire"), dites-les-moi, ou collez ici 2 ou 3 titres de vos RDV. » (ce que tu as trouvé)
2. **Les types de RDV.** « Je prépare vos visites, vos estimations et vos signatures (mandat, compromis, acte). Vous voulez en ajouter ou en retirer ? » (les trois)
3. **L'agenda.** Liste ses agendas Google et demande : « Dans quel agenda sont vos RDV ? » (son agenda pro ; plusieurs si besoin)
4. **Les dossiers des biens.** Seulement si le skill `dossier-vente` n'est pas installé et que le lien n'est pas dans son profil : « Où rangez-vous les documents de vos biens dans Google Drive ? Envoyez-moi le lien du dossier principal. » (s'il n'en a pas : « Je chercherai dans tout votre Drive, par l'adresse »)
5. **Les fiches clients.** Seulement si le skill `note-client` n'est pas installé et que le lien n'est pas dans son profil : « Avez-vous une fiche par client quelque part dans Google Drive ? Si oui, envoyez-moi le lien du dossier. » (s'il n'en a pas : « Je lirai vos derniers mails avec le client »)
6. **Son équipe.** « Quelqu'un d'autre est-il souvent invité à vos RDV et peut voir ces infos, par exemple votre assistante ou votre binôme ? Donnez-moi son adresse mail. » (personne) Les clients, eux, ne voient jamais la prépa.
7. **L'heure du passage du soir.** « Chaque soir, je prépare les RDV du lendemain. À quelle heure ? » (20h, tous les jours)

Après la dernière question, fais-lui un récapitulatif en liste courte et demande : « C'est bon pour vous ? » Corrige ce qu'il veut.

## Étape 4 : créer son skill

1. Lis le modèle `modele/SKILL.md` (adresse plus haut).
2. Remplace chaque `{{...}}` par ses réponses, son profil et ce que tu as trouvé à l'étape 2 :
   - `{{AGENDAS}}` : le nom du ou des agendas à lire ;
   - `{{NOMS_RDV}}` : une ligne par type de RDV, avec la façon dont il le nomme et un exemple réel, par exemple `- Visite : le titre commence par « Visite – » (ex. « Visite – 12 rue Paradis – M. Roux »)`. Indique aussi où est l'adresse (lieu ou titre) ;
   - `{{TYPES_RDV}}` : les types retenus, par exemple « visites, estimations, signatures (mandat, compromis, acte) » ;
   - `{{LIEN_FICHIER_IMMO}}` : le lien de « Mon fichier immobilier » (dans son profil ou cherché dans son Drive), sinon « à chercher dans Google Drive par son nom ; s'il n'existe pas, passe » ;
   - `{{LIEN_DOSSIERS}}` : le lien du dossier « Dossiers de vente » (profil, skill `dossier-vente` ou question 4), sinon « pas de dossier principal : cherche dans tout le Drive » ;
   - `{{LIEN_CLIENTS}}` : le lien du dossier « Clients » (profil, skill `note-client` ou question 5) ;
   - `{{EQUIPE}}` : les personnes de la question 6, sous la forme ` et son équipe (assistante@exemple.fr)`, avec l'espace au début ; s'il n'y a personne, remplace par rien.

   Pour chaque bloc entre `<!-- SI_... -->` et `<!-- FIN_SI -->` : garde le contenu et retire les deux balises si la condition est vraie, sinon retire tout le bloc :
   - `SI_DOSSIER_VENTE` si le skill `dossier-vente` est installé, sinon `SI_SANS_DOSSIER_VENTE` ;
   - `SI_FICHES_CLIENTS` s'il a des fiches clients (skill `note-client` ou dossier donné à la question 5), sinon `SI_SANS_FICHES_CLIENTS` ;
   - `SI_FICHE_BIEN` si le skill `fiche-bien` est installé, sinon `SI_SANS_FICHE_BIEN`.

   Vérifie qu'il ne reste aucun `{{` ni `<!--` dans le fichier, et que la ligne `description` fait moins de 200 caractères.
3. Crée le dossier `fiche-dans-rdv/` avec ce `SKILL.md` à l'intérieur.
4. Fais-en une archive `fiche-dans-rdv.zip` dont le dossier `fiche-dans-rdv/` est le premier niveau. Si ton outil propose le format `.skill`, utilise-le.
5. Présente-lui le fichier et explique comment l'enregistrer :
   - s'il voit un bouton **« Enregistrer le skill »** ou **« Copier dans vos skills »**, il clique dessus ;
   - sinon, il télécharge le fichier, puis va dans **Paramètres → Capacités → Skills** (ou **Personnaliser → Skills**), clique sur **+**, puis sur **Importer un skill**, et choisit le fichier.
6. Attends qu'il te confirme que c'est fait.

## Étape 5 : tester sur ses vrais RDV

Suis les instructions de son skill (partie A) pour ses RDV de demain. S'il n'en a pas demain, prends ses 2 ou 3 prochains RDV de visite, d'estimation ou de signature.

Pour ce test, **montre-lui d'abord le bloc** de chaque RDV et demande : « J'ajoute ce bloc en haut de la description de vos RDV ? Je ne touche à rien d'autre. » Écris dans l'agenda seulement après son accord, puis dis-lui d'ouvrir un RDV sur son téléphone pour voir le résultat.

S'il manque une fiche bien et que le skill `fiche-bien` est installé, propose de la faire tout de suite.

Demande-lui ce qu'il veut changer (une ligne en plus, un type de RDV oublié). Corrige le skill si besoin : enregistre la mise à jour directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill ») ; sinon refais l'archive et donne-lui la nouvelle version à importer (elle remplace l'ancienne). Demande-lui ensuite de vérifier dans **Personnaliser → Skills** que la nouvelle version est bien là.

## Étape 6 : créer la tâche planifiée

Cet outil a besoin d'une tâche récurrente : les RDV du lendemain se préparent chaque soir. Avant de la créer, regarde dans ses tâches planifiées (**Cowork → Planifiés**) s'il en existe déjà une pour cet outil, par exemple après une réinstallation : si oui, mets-la à jour au lieu d'en créer une deuxième.

Crée une tâche planifiée avec ton outil de planification. Si tu n'en as pas, guide-le dans l'app : **Cowork → Planifiés → Nouvelle tâche**, ou la commande `/schedule`.

- **Nom :** Prépa des RDV de demain
- **Quand :** chaque jour choisi à l'heure choisie (fuseau Europe/Paris)
- **Instruction :** « Utilise le skill fiche-dans-rdv : prépare mes RDV de demain. »
- **Ne choisis aucun dossier de l'ordinateur.** Sans dossier, la tâche tourne même quand l'ordinateur est éteint.

Au premier passage, Claude lui demandera l'autorisation de modifier son agenda et d'envoyer le mail du soir. Dis-lui de choisir **« Toujours autoriser »**, sinon la tâche restera bloquée en attente de son accord.

## Étape 7 : conclure

Termine par un message court :
- chaque soir à [heure], ses RDV du lendemain sont préparés : il ouvre le RDV et voit les liens et les 3 lignes clés en haut ;
- il reçoit un mail seulement s'il manque une fiche ou s'il y a quelque chose à vérifier ;
- « prépare mes RDV de demain » ou « prépare mon RDV de 14h » : à tout moment, par exemple après avoir ajouté un RDV en fin de soirée ;
- ce qu'il a déjà écrit dans ses RDV n'est jamais effacé, et ses clients ne voient jamais la prépa ;
- pour modifier : **Personnaliser → Skills**, menu **⋯** à côté de « fiche-dans-rdv », puis **Modifier avec Claude**, et dire ce qu'il faut changer. On peut aussi le demander dans une conversation : Claude propose la mise à jour avec un bouton à cliquer ;
- pour l'arrêter : **Cowork → Planifiés**, puis mettre la tâche en pause ou la supprimer.

## Règles

- Tu ne modifies que la description des RDV, et seulement le bloc « PRÉPA DU RDV ». Tout ce qui y était déjà écrit reste.
- Tu n'ajoutes jamais d'invité, tu ne changes jamais l'heure ni le titre.
- Tu n'écris rien dans un RDV que voit un client.
- Tu ne crées, ne modifies et ne partages aucun fichier du Drive pendant l'installation.
- Ne recopie aucune donnée des clients en dehors de son agenda et de ses mails.
- Si une étape échoue, explique simplement ce qui bloque et ce qu'il doit faire. Ne contourne jamais une demande d'autorisation.
