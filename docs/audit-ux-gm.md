# Audit ergonomique du panneau MJ

29 novembre 2026 · Console web de campagne, route `/dm` · 15 rubriques, commandes communes et aperçu joueur. L’entrée depuis la campagne et les liens sortants vers les fiches sont inclus. L’extension Owlbear est un produit distinct. Analyse des composants actuels et de leurs variantes mobile et ordinateur. Les nombres de clics sont déduits des commandes, les propositions restent à tester en séance avec des MJ.

## Les trois changements à faire en premier

1. **Corriger les destinations.** Quand le MJ clique sur le nom d’un personnage, il s’attend à sa fiche. Depuis un objet, « Ouvrir le personnage propriétaire » l’envoie à une liste ne contenant que ce personnage. La recherche d’une compétence personnelle perd même le nom de la compétence en chemin. Ouvrir précisément ce qui a été choisi, avec un retour à la liste ou au brouillon d’origine.
2. **Simplifier la création d’un sort.** Même un sort simple expose une grille de 81 cases cliquables. Présenter le destinataire, le nom, l’école, le rang et les coûts en premier. Résumer la zone sur une ligne et ouvrir son dessin à la demande. Une petite zone courante devrait pouvoir se choisir en un geste.
3. **Faire du nom de chaque élément l’action principale.** Aujourd’hui le nom d’un personnage ouvre sa fiche, celui d’un objet est du texte sur ordinateur et déplie des commandes sur mobile. Adopter partout un nom activable, une seule commande de création locale et des actions secondaires dans un menu libellé « Options de [nom] ». Garder les commandes fréquentes visibles.

### Gains sur des parcours précis

Une activation de bouton, de ligne ou de confirmation vaut un clic. Point de départ indiqué, élément déjà visible, hors saisie, défilement et choix dans les sélecteurs natifs. Les cibles sont des objectifs de conception.

| Intention et point de départ | Aujourd’hui | Cible proposée |
|---|---|---|
| Modifier un objet depuis la liste mobile | 2 · déplier, puis Modifier | 1 · toucher son nom |
| Lire la fiche du propriétaire depuis l’éditeur d’un objet enregistré et intact | 2 · ouvrir le propriétaire, puis son nom | 1 · toucher « Fiche de [nom] » |
| Ouvrir les sorts d’un personnage depuis sa ligne | 2 · Actions, puis Sorts | 1 · toucher son nombre de sorts |
| Passer des compétences affichées à la vue en liste | 2 · Affichage et retouches, puis Vue en liste | 1 · onglet Liste |
| Dessiner une croix de cinq cases depuis une grille vide, éditeur ouvert | 5 · une activation par case | 1 · choisir la forme « Croix » dans le sélecteur de zone |
| Restaurer un sort depuis la page Archives sur ordinateur | 4 · Sorts archivés, Modifier, Restaurer, confirmer | 1 · Restaurer sur sa ligne, avec possibilité d’annuler |
| Créer un sort depuis les accès rapides, destinataire déjà correct | 2 · Créer un sort, puis Créer le sort | Garder ces 2 clics. Le gain porte sur la lisibilité du formulaire. |

## Commandes communes

| Commande ou sous-section | Friction constatée → modification proposée |
|---|---|
| Entrer dans Gestion GM | La roue dentée de l’accueil peut désigner les réglages personnels. Afficher « Gérer la campagne » à côté de l’icône et reprendre ce libellé dans le menu du personnage. |
| Accueil, Administration et fil d’Ariane | « Accueil » et « Administration » mènent à deux endroits. Garder un seul « Retour à la campagne » et nommer le lien interne « Tableau de bord MJ ». |
| Menu Administration mobile, réduire/déplier sur ordinateur, ouvrir/fermer un groupe | Sur mobile, recherche et actions globales se trouvent dans le menu. Garder le nom de l’écran et la recherche à portée de main, réserver le tiroir aux destinations. En barre réduite, ouvrir le groupe au clavier comme au toucher et indiquer la page active. |
| Favoris, étoile de chaque rubrique, groupe Favoris | Une étoile est proposée pour chacune des 15 destinations. Mettre « Épingler cette page » dans le titre de la page active et garder des liens directs vers les pages épinglées. |
| Densité confortable/compacte | Ce réglage personnel occupe l’en-tête de toutes les pages. Le déplacer dans les préférences d’affichage et mémoriser le choix. |
| Recherche globale, bouton Rechercher, Ctrl+K, davantage de résultats | Le bouton latéral redonne le focus au champ global. Conserver une seule entrée avec son raccourci, ouvrir le premier résultat avec Entrée et naviguer avec les flèches. Après les 40 premiers résultats, proposer de filtrer par type en plus de « Afficher davantage ». |
| Résultats de recherche | Rubriques, créations, joueurs, personnages, objets, sorts, compétences, voies et catégories sont mélangés par groupes. Conserver type, propriétaire et état visibles. Ouvrir la voie filtrée, la catégorie précise ou la fiche directement. Pour une compétence personnelle, ouvrir cette compétence chez son propriétaire. |
| Créer · objet, sort, compétence, catégorie, joueur | Les cinq mêmes destinations existent dans le menu global et les accès rapides. Garder l’action de la rubrique visible localement. Sur le tableau de bord garder les raccourcis choisis par le MJ. Appeler l’action joueur « Ajouter un joueur existant ». |
| Sauvegarde, erreurs, quitter avec des modifications | Le statut général et le bouton de sauvegarde peuvent se trouver à des extrémités opposées de l’écran. Ancrer ensemble le statut et « Enregistrer ». À la sortie d’un brouillon modifié, offrir « Enregistrer et continuer », « Abandonner » et « Rester ». |
| Retour navigateur, liens directs et filtres mémorisés | Quand un lien adapte les filtres, montrer le critère actif près des résultats et proposer un retour à la liste à la même position. Le MJ doit pouvoir retrouver ses voisins après avoir consulté une entrée. |

## 1. Vue d’ensemble

| Fonction | Modification proposée |
|---|---|
| En-tête de campagne · image, nom et description | Garder le nom comme repère permanent. Limiter la description longue à un extrait pour laisser les outils visibles sur petit écran. |
| Indicateurs Joueurs, Personnages, Compétences | Garder les trois compteurs activables. Qualifier « Compétences actives » pour expliquer le total et faire arriver sur le filtre correspondant. |
| Accès rapides · cinq créations, Ouvrir les personnages, Modifier les règles | Le compteur Personnages ouvre déjà cette liste. Retirer ce doublon, laisser épingler les créations fréquentes et proposer « Points par niveau » comme intitulé précis du raccourci de règles. |
| Modifications récentes | Les huit dernières entrées affichent une action, un auteur et une date. Ajouter « Tout l’historique » au titre et rendre le contenu concerné accessible quand sa destination est connue. |
| Personnaliser · afficher/masquer, monter/descendre les blocs | Garder ces commandes dans le volet de personnalisation. Proposer un déplacement direct à la position voulue, avec les flèches disponibles au clavier. |

## 2 et 3. Objets et armes · Sorts et magie

Les deux listes utilisent le même éditeur de bibliothèque. L’unité manipulée est un exemplaire rattaché à un personnage. Deux objets de même nom peuvent donc avoir des propriétaires et des valeurs différents.

| Fonction commune aux deux rubriques | Modification proposée |
|---|---|
| Personnage destinataire, Créer un objet/sort, bibliothèque vide | Le destinataire est présent même pendant la consultation, à côté d’un second sélecteur qui filtre la liste par propriétaire. Garder le filtre dans la liste, déplacer « Attribuer à » dans le formulaire et le préremplir depuis le filtre. Sans personnage, proposer directement « Créer le premier personnage ». |
| Recherche, filtre propriétaire, filtre catégorie/école | Conserver la recherche immédiate et afficher les filtres actifs en clair, surtout sur mobile. Un geste sur un filtre actif le retire. |
| Liste active/Archives, détail mobile, tableau ordinateur | Utiliser un filtre d’état stable « Actifs / Archivés ». Le nom ouvre l’éditeur sur les deux formats. Montrer propriétaire et donnée décisive sur la ligne, par exemple rang et FP pour un sort. |
| Modifier, Dupliquer, lien propriétaire | Remplacer le bouton Modifier répété par le nom activable. Mettre Dupliquer dans les options de la ligne, sélectionner le nom de la copie pour le renommer, et ouvrir la vraie fiche via le nom du propriétaire. |
| Configurer le catalogue · catégories d’armes et d’objets, écoles et voies magiques | Le lien armes/objets arrive sur le type « arme ». Placer « Gérer ces catégories » à côté du champ concerné avec le bon type. Depuis la magie, proposer les voies sur l’école sélectionnée. |
| Gérer la catégorie/l’école depuis l’éditeur | Une sortie de rubrique risque de faire abandonner le brouillon. Ouvrir l’identité de la catégorie dans un panneau puis revenir sur le même champ. |
| Prévisualiser côté joueur, revenir à l’édition | Le bouton de bascule conserve son intitulé pendant l’aperçu. L’appeler « Voir le rendu » à l’aller et « Revenir à l’édition » au retour. Afficher « Aperçu du brouillon » à côté du nom. |
| Enregistrer, créer, annuler, archiver et restaurer | Garder un pied de formulaire avec une validation principale indiquant le destinataire. Mettre Archiver dans les options. Depuis les archives, rendre Restaurer directement accessible et préciser que l’objet restauré sera déséquipé ou le sort démémorisé. |
| Navigation interne · général, statistiques et équipement, bonus, effets, cendre | Les raccourcis doublent des titres et accordéons. Garder les titres dans la page et un seul sommaire compact pour les formulaires longs, avec les termes propres au type édité. |

| Éditeur d’objet | Modification proposée |
|---|---|
| Type d’objet, nom, description, catégorie, catalyseur/instrument | Garder un seul sélecteur de type compact. Préremplir la catégorie depuis le contexte. Un changement de type réinitialise plusieurs valeurs : indiquer lesquelles avant d’effacer des données déjà saisies. |
| Statistiques · classe d’armure, poids du bouclier ou de l’objet, poids calculé, dégâts | Conserver les champs conditionnels. Afficher le poids calculé comme résultat à côté de la classe ou du type et inscrire l’unité dans chaque libellé. |
| Équiper maintenant | Nommer la case « Équiper sur [personnage] » à côté du destinataire. Le MJ voit immédiatement qui subit le changement. |
| Bonus d’équipement · choisir, ajouter, régler, retirer | Aujourd’hui il faut choisir la caractéristique puis appuyer sur Ajouter. Insérer la ligne dès le choix, avec le focus sur la valeur. Garder « Retirer [bonus] » sur la ligne et résumer les bonus dans le titre replié. |
| Effets et propriétés | Afficher l’effet renseigné dans le résumé et ouvrir directement le champ en touchant le texte. Garder cette partie repliée pour un objet simple. |
| Cendre de guerre · ouvrir, associer/dissocier, nom, coût FP, dégâts, affinité, effet spécial | Fusionner l’ouverture du volet vide et la case d’association en « Ajouter une cendre de guerre ». Pour une cendre existante, montrer nom et coût en résumé, puis « Modifier » et « Retirer » dans son contexte. |
| Cendre de guerre · portée, origine porteur/cible, cases, effacer, alliés | Garder portée et origine côte à côte. Donner un aperçu miniature de la forme et appliquer le même éditeur de zone que pour les sorts. Afficher « Alliés affectés » dans le résumé quand la case est cochée. |

| Éditeur de sort | Modification proposée |
|---|---|
| Nom, famille magique, description | Employer « École de magie » dans la liste, le formulaire et le lien de gestion. Préremplir l’école choisie dans la liste. |
| Rang, dégâts, coûts FP et END | Regrouper rang et coûts sur une ligne lisible. Afficher les valeurs en contexte dans l’aperçu, par exemple « Rang 2 · 3 FP · 1 END ». |
| Préparation · Connu, Mémorisé, coût de mémoire | Présenter les trois états valides « Inconnu / Connu / Mémorisé ». Choisir Mémorisé établit aussi Connu si la mémoire le permet. Expliquer l’indisponibilité à côté de l’option. |
| Effets, cible et portée | Rapprocher la portée de l’origine de la zone. Distinguer le texte narratif de l’effet en donnant à chaque champ un exemple bref. |
| Zone · origine lanceur/cible, 81 cases, effacer, affecter les alliés | Montrer d’abord « Zone personnalisée · N cases » ou l’état vide. Proposer des formes usuelles directement, puis un éditeur dépliable pour les exceptions. Conserver l’effacement, le réglage précis au clavier et l’option alliés. |

## 4. Compétences et voies

| Fonction | Modification proposée |
|---|---|
| Créer une compétence, choisir un modèle | Garder une seule entrée « Créer une compétence ». Présélectionner famille et voie courantes. Présenter les modèles par effet concret et signaler les valeurs remplacées en cas de changement de modèle. |
| Affichage et retouches · progression par voies/cartes ou liste | Exposer directement « Progression / Liste ». Dans l’arbre, garder la branche dépliable et le nom de la carte activable. Dans la liste, montrer nom, coût, niveau et état avant les commandes. |
| Aperçu publié | Cette bascule filtre les compétences publiées et coexiste avec le filtre Publication. La remplacer par la valeur « Publiées » de ce filtre. Réserver « Aperçu joueur » au rendu pour un personnage précis. |
| Recherche, famille, publication, race/classe, effacer le filtre de contexte | Garder recherche et famille visibles. Afficher chaque autre critère actif sous forme de libellé retirable, y compris le personnage ciblé. Indiquer le nombre de résultats. |
| Filtres avancés · voie, niveau exact, coût exact | Regrouper dans « Plus de filtres (N) », ouvrir sur le dernier critère utilisé et permettre « Tout effacer » lorsque la combinaison ne renvoie rien. |
| Retouches rapides · nom, coût, niveau, enregistrer | Nommer le mode « Modifier plusieurs lignes ». Passer directement à la liste éditable et garder « Enregistrer les N modifications » près des valeurs. |
| Ordre · flèches monter/descendre | Deux flèches par compétence encombrent la lecture. Les afficher seulement en mode « Réordonner », avec déplacement direct et position accessible au clavier. |
| Cases de ligne, tout sélectionner, publier, archiver, appliquer un coût | Garder la barre contextuelle au moment de la sélection. Écrire « Publier les N compétences », « Archiver les N » et « Appliquer N points ». Rappeler que « Tout sélectionner » porte sur les résultats filtrés et préciser quand l’action sera enregistrée immédiatement. |
| Identité, description/effets, caractéristique et bonus, coût, niveau, famille, race/classe/personnage | Regrouper en « Ce que la compétence accorde » et « Qui peut l’acquérir ». Préremplir la portée depuis la race, la classe ou la voie d’origine. Montrer le bénéficiaire près du nom avant validation. |
| Publication · brouillon, publiée, archivée | Garder un seul réglage d’état à côté de la validation. Pour une origine archivée, lier directement sa fiche depuis l’explication du blocage. |
| Prérequis · déplier, rechercher, cocher/décocher | Montrer les prérequis retenus sous le nom et permettre leur retrait direct. Garder la recherche et la sélection multiple dans « Ajouter un prérequis ». Expliquer les options indisponibles. |
| Réglages avancés · nature, voie, ordre | Préremplir la nature selon le modèle. Garder l’ordre dans la vue de réorganisation et laisser le réglage numérique dans le volet avancé pour les déplacements longs. |
| Impact sur les personnages et acquis | Placer le nombre de bénéficiaires et les effets sur les acquisitions passées ou futures près d’Enregistrer, pour que le MJ puisse décider avant de valider. |
| Enregistrer, Fermer, Dupliquer, Ajouter une évolution, Ouvrir la fiche de race/classe | Garder Enregistrer et Fermer près du formulaire. Présenter « Ajouter une évolution » au bout de la branche avec le prérequis prérempli. Déplacer Dupliquer dans les options et rendre le nom de la race/classe directement activable. |

## 5 et 6. Races et classes · Catégories et écoles

| Fonction | Modification proposée |
|---|---|
| Choisir Races/Classes ou le type de catalogue · armes, objets, écoles, familles de compétences | Garder ces choix comme onglets persistants. Faire suivre le bouton de création du nom exact du type actif, par exemple « Ajouter une école ». Dans les archives, conserver « Tous les types ». |
| Recherche, actifs/archives, tableau ou détails mobiles | Garder la recherche locale. Montrer sur chaque ligne nom, disponibilité et nombre d’associations. Mettre le type dans la ligne uniquement lorsque plusieurs types sont affichés. |
| Ajouter, Configurer, Dupliquer, retour au catalogue | Ouvrir l’éditeur en touchant le nom sur les deux formats. Garder Dupliquer dans les options, conserver le type lors de la création et revenir au même endroit après modification. |
| Identité · nom, type, parent, description, ordre | Montrer d’abord nom et description. Déduire le type de l’onglet. Garder parent et ordre dans « Classement », avec leur valeur visible une fois renseignés. |
| Icône, couleur, aperçu de la catégorie | Rendre l’icône de l’aperçu activable pour ouvrir le choix visuel. Regrouper couleur et icône dans le même volet et rendre l’effet visible dès le choix. |
| Icônes d’armes et de magie · automatique, intégrée, importer et retirer | Commencer par la vignette actuelle et « Changer ». Offrir intégrées et import dans le même sélecteur, puis « Revenir à l’icône automatique ». Après import, le message demande deux validations alors que le formulaire propose « Enregistrer l’identité » : reprendre ce libellé exact. |
| Référence mécanique, famille de compétences d’arme, style d’école | Distinguer le nom affiché de la référence stable. Afficher la valeur verrouillée comme du texte. Laisser la famille et le style sur leurs seuls types, avec un aperçu du style hérité. |
| Disponibilité à la création, Archivée, aperçu | Les cases expriment deux notions dépendantes. Présenter trois états compréhensibles, « Disponible à la création », « Masquée à la création », « Archivée », et afficher le nombre d’associations avant l’archivage. |
| Voir les compétences liées | Rendre le nombre d’associations explicite par type et proposer le lien « Compétences de [nom] » au bon endroit. Revenir ensuite à cette catégorie avec les filtres conservés. |
| Enregistrer l’identité, Annuler, Retour au catalogue | Retour et Annuler ferment l’éditeur. Garder un seul retour pour une fiche intacte et afficher « Abandonner les modifications » uniquement après changement. |
| Race/classe · identité et disponibilité, traits, faiblesses, compétences intégrées | La fiche réunit deux éditeurs qui se verrouillent mutuellement. Présenter « Identité » et « Compétences de [nom] » avec l’état de sauvegarde local. Au premier ajout d’une compétence, proposer « Enregistrer l’identité et ajouter » en une étape. Désigner clairement où modifier un trait racial. |

## 7 et 8. Personnages · Joueurs

| Fonction | Modification proposée |
|---|---|
| Personnages · rechercher, filtrer par joueur, classe et race, afficher tous | Garder la recherche par nom en évidence. Regrouper les critères facultatifs sur mobile. Après une arrivée depuis la recherche globale, montrer « Personnage = [nom] × » pour élargir la liste en un geste. |
| Colonnes · classe, race, niveau, joueur | Conserver le réglage mémorisé dans « Affichage ». Sur mobile, présenter joueur et niveau sous le nom et laisser race et classe dans le détail. |
| Portrait, nom, fiche et ajustements MJ | Le nom ouvre déjà la fiche en un clic. Conserver ce trajet. Ajouter à sa destination un retour explicite à la liste MJ. Pour les ajustements de niveau, caractéristiques ou ressources, lier la section correspondante depuis le détail du personnage. |
| Actions · Voir comme un joueur, Objets, Sorts | Mettre les nombres d’objets et de sorts sur la ligne comme liens vers leurs listes filtrées. Garder l’aperçu contextuel dans les options, avec le nom du personnage déjà sélectionné. |
| Personnages actifs, Archives des personnages, Restaurer | Utiliser le même filtre d’état que dans les bibliothèques. Garder Restaurer sur la ligne et indiquer où retrouver le personnage dès la réussite. |
| Joueurs · ajouter par pseudo | Libeller le champ « Pseudo d’un compte existant ». Conserver la validation par Entrée et afficher le résultat près du champ. Si le pseudo est introuvable, garder la saisie pour la corriger. |
| Rechercher un joueur, tri A–Z/Z–A/nombre de personnages, afficher tous | Utiliser les en-têtes Pseudo et Personnages pour le tri sur ordinateur. Garder un sélecteur compact sur mobile. Un filtre retirable doit expliquer pourquoi un seul joueur apparaît. |
| Noms des personnages et Voir les personnages | Pour un seul personnage, garder son nom cliquable. Pour plusieurs, proposer le nombre comme lien vers la liste de ce joueur, avec accès aux noms dans le détail. Éviter une rangée de boutons par joueur. |
| Retirer un joueur | Placer « Retirer de la campagne » dans les options de la ligne. Conserver dans la confirmation le pseudo et le fait que les personnages seront conservés. Expliquer la protection du MJ sur sa propre ligne. |

## 9 à 11. Informations générales · Règles et progression · Apparence

| Fonction | Modification proposée |
|---|---|
| Informations générales · nom, couverture par URL, description, enregistrer | Rendre ces trois champs éditables depuis le résumé de la campagne. Afficher une miniature de l’URL saisie et placer « Enregistrer » près du changement. Éviter un passage par les réglages pour corriger le nom. |
| Règles et progression · points par niveau, version, enregistrer et confirmer | Intituler le bloc « Points gagnés par niveau ». Afficher le passage de l’ancienne valeur à la nouvelle et le nombre de personnages concernés avant la confirmation. Garder la version en information secondaire. |
| Restaurer la valeur par défaut | Le bouton prépare la valeur 2 et demande encore un enregistrement. L’appeler « Utiliser 2 points » et le masquer quand 2 est déjà saisi. |
| Apparence · palettes, aperçu campagne/magie/arme/bouton | Garder le choix d’une palette en un clic et son aperçu immédiat. Présenter « Exemple de bouton » comme un échantillon hors du parcours clavier pour éviter qu’un MJ tente de l’activer. |
| Couleurs et ornements · accent, surfaces, fond, séparateurs, style de magie et d’armes | Garder les six réglages sous « Personnaliser la palette ». Signaler un contraste insuffisant pendant l’édition sur les éléments concernés pour éviter un aller-retour après validation. |
| Enregistrer l’apparence, restaurer le thème par défaut | Afficher « Appliquer à la campagne » près de l’aperçu dès une modification. Présenter le thème par défaut parmi les palettes et préciser qu’il rétablit aussi les styles de magie et d’armes. |

## 12 à 15. Import / Export · Archives · Historique · Paramètres avancés

| Fonction | Modification proposée |
|---|---|
| Exporter la campagne en JSON | Garder le téléchargement en un clic. Afficher sa portée près du bouton, notamment l’exclusion des personnages archivés et des changements non enregistrés. |
| Importer un préréglage, choisir un fichier, confirmer | « Import / Export » peut laisser croire que l’import restaure tout ce que contient l’export. Nommer les deux actions séparément : « Exporter les données de campagne » et « Importer un thème et des catégories ». Après choix du fichier, afficher le thème remplacé et le nombre de catégories ajoutées ou déjà présentes avant d’appliquer. |
| Archives · personnages, objets, sorts, compétences, catégories, races/classes | Les six boutons ouvrent autant de rubriques filtrées. Lister directement les éléments archivés avec recherche, type, propriétaire et action Restaurer. Garder des liens vers la fiche lorsqu’il faut choisir un état de publication ou de disponibilité. Prévoir une annulation si la restauration est directe. |
| Historique · action, auteur, date, état vide | Indiquer que l’historique est partiel. Regrouper par jour et rendre le nom de l’entité activable quand elle est identifiable. Relier cet écran aux changements récents du tableau de bord. |
| Paramètres avancés · archiver la campagne | Garder la saisie du nom comme confirmation de cette action de portée générale. Dans une boîte de dialogue, afficher le nom, l’effet de l’archivage et un bouton explicite « Archiver cette campagne ». |
| Restaurer l’apparence et la description par défaut | La commande efface la description en même temps qu’elle restaure le thème. Séparer « Rétablir le thème » dans Apparence et « Effacer la description » près du champ Description. Le MJ peut ainsi changer les couleurs sans perdre son texte. |

## Aperçu joueur

| Fonction | Modification proposée |
|---|---|
| Voir comme un joueur, sélecteur Personnage, retour à l’administration | Ouvrir l’aperçu sur le personnage, l’onglet et le contenu d’origine. Donner au retour un libellé contextuel, par exemple « Revenir à la compétence ». Conserver la position de travail déjà restaurée à la fermeture. |
| Fiche, Inventaire, Grimoire | Garder les trois accès directs. Pour l’inventaire et le grimoire, ouvrir d’abord le détail demandé ou afficher une liste courte de noms, puis le détail au toucher. Distinguer visiblement l’aperçu des données enregistrées du rendu d’un brouillon dans l’éditeur. |
| Compétences · famille, branches, cartes, prérequis et motifs de blocage | À l’ouverture depuis une compétence, présélectionner famille, branche et carte. Mettre en tête « Accessible » ou la condition précise qui manque à ce personnage. Afficher ses prérequis acquis et manquants juste après. |
| Aucun personnage disponible | Expliquer qu’un personnage est nécessaire pour vérifier les conditions d’accès et proposer un lien vers sa création en conservant le retour à l’aperçu. |

## Vérification proposée avec des MJ

Sur ordinateur puis sur téléphone, demander à un MJ de créer un sort simple pour un personnage précis, de corriger le coût d’une compétence, d’expliquer pourquoi un personnage ne peut pas l’acquérir et de restaurer un objet archivé. Partir d’une campagne contenant deux personnages avec des contenus homonymes. Observer d’abord la destination du premier clic, les retours arrière et le choix du bon propriétaire. Mesurer ensuite les clics jusqu’au résultat enregistré. Ces observations permettront de départager les raccourcis qui méritent de rester visibles.

### Repères dans le dépôt

- [Rubriques, raccourcis et destinations de recherche](../components/admin/navigation.ts) · [Console, campagnes et administration](../components/admin/console.tsx) · [Entrée depuis la campagne et les fiches](../app/page.tsx)
- [Bibliothèques](../components/admin/library.tsx) · [Formulaire partagé des objets et des sorts](../components/item-form.tsx) · [Bonus d’équipement](../components/item-extra-fields.tsx) · [Zone de sort](../components/spell-zone-fields.tsx) · [Cendre de guerre](../components/ash-of-war-fields.tsx)
- [Catalogues et origines](../components/admin/catalog.tsx) · [Icônes intégrées et importées](../components/weapon-icon-picker.tsx) · [Compétences](../components/admin/skills.tsx) · [Branches et cartes](../components/skill-tree.tsx)
- [Apparence](../components/admin/appearance.tsx) · [Aperçu joueur](../components/admin/player-preview.tsx) · [Styles adaptatifs](../app/administration.css)
