# Données personnelles exposées : par où commencer

Presque tout le monde a une vieille base de données compromise à son nom. La vraie question n'est pas « est-ce que ça a fuité », mais « qu'est-ce qui est encore utilisable, et par qui ».

Ce dépôt décrit la démarche que je suis pour faire le tri, sans service payant et sans compte à créer.

## Pourquoi une simple recherche de nom ne suffit pas

Taper son nom dans un moteur renvoie beaucoup de bruit : homonymes, archives, annuaires obsolètes. Un résultat n'est une vraie fuite que si au moins deux identifiants concordent — nom + numéro, adresse + mois de naissance, pseudo + ancienne adresse e-mail.

Le reste est du bruit, ou une donnée publique que personne ne peut faire retirer.

## Les quatre endroits où ça se joue

| Type | D'où ça vient | Ce qu'on peut faire |
|---|---|---|
| Identifiants de connexion | Base d'un site piraté | Changer le mot de passe s'il est réutilisé quelque part |
| Registre public | Annuaire, registre du commerce, permis | Peu de prise ; limiter les recoupements |
| Courtiers de données | Revente et recoupement de fichiers | Demander le retrait ; obligatoire dans certains pays, volontaire ailleurs |
| Ce qu'on publie soi-même | Profils, forums, CV, dépôts Git, photos | Seule partie entièrement sous notre contrôle |

Les deux premières lignes ne dépendent pas de nous. On ne « dé-fuit » pas une table copiée il y a dix ans : on peut seulement faire que ce qui en sort ne serve plus à rien.

## La liste de contrôle, dans l'ordre

- [ ] Écrire ses identifiants : nom complet, toutes les adresses e-mail utilisées, numéros actuels et anciens, adresses postales.
- [ ] Passer chaque adresse dans un service de notification de fuite (Have I Been Pwned fait référence). Noter les sites et les types de données concernés.
- [ ] Chercher son nom + sa ville dans un moteur, puis refaire la recherche en images.
- [ ] Chercher son numéro entre guillemets, au format local et au format international.
- [ ] Vérifier son adresse e-mail sur GitHub, GitLab et npm : le champ « author » des commits est public et indexé.
- [ ] Relire ses propres publications : photos de documents, de clés, de badges, d'écrans, de cartes d'embarquement.
- [ ] Lancer l'audit du gestionnaire de mots de passe et lister les sites qui partagent un même mot de passe.

La dernière ligne est celle qui rapporte le plus, de loin.

## Trois questions avant de s'inquiéter

1. **Combien d'identifiants concordent ?** Un seul champ commun ne prouve rien.
2. **La donnée est-elle actuelle ?** Un annuaire qui affiche une adresse quittée en 2018 montre surtout qu'il n'a pas été mis à jour.
3. **Est-ce que j'ai publié ça moi-même ?** Un vieux profil de forum oublié ressemble de l'extérieur exactement à une fuite.

## Ce qui vaut la peine, par ordre de rentabilité

**Cinq minutes.** Activer la double authentification sur la messagerie principale, la banque et GitHub. La boîte mail est le chemin de récupération de tout le reste.

**Une heure.** Arrêter la réutilisation des mots de passe. Commencer par la messagerie, puis la banque, puis tout service qui contient un moyen de paiement.

**Une heure.** Demander le retrait de ses coordonnées aux principaux courtiers de données qui les affichent. À refaire chaque année : de nouvelles fiches se créent.

**En continu, mais gratuit.** Ne plus publier de métadonnées. Retirer l'EXIF des photos avant de les mettre en ligne, éviter les captures d'écran de documents, garder une adresse jetable pour les boutiques et les infolettres.

## Et les vieux comptes ?

Fermer ce qu'on n'utilise plus est utile, mais moins qu'on ne le croit : un forum de 2011 oublié est surtout une future notification de fuite avec un mot de passe dedans. Le tri par adresse e-mail est plus efficace que la chasse compte par compte — on commence par l'adresse la plus ancienne, et on ferme tout ce qui n'a plus servi depuis deux ans.

## Ce qui ne sert à rien

- Payer un service « réputation » qui promet de tout effacer : il envoie les mêmes demandes de retrait que vous pouvez envoyer vous-même.
- Supprimer un message publié : les copies, les caches et les robots d'indexation existent déjà.
- Empiler les antivirus sur un téléphone : ce n'est pas là que se situe le risque principal.

## En résumé

Trois réflexes suffisent la plupart du temps : un mot de passe unique pour la messagerie, la double authentification partout où elle est proposée, et l'habitude de se demander ce qu'une photo ou un commentaire laisse deviner.

Le reste — annuaires, archives, anciennes fuites — se traite une fois par an, posément.
