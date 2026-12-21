# Livre et devis

**Un kit de comptabilité et de devis pour les petites entreprises, local d'abord, sans compte, sans abonnement : documents écrits en français, anglais et espagnol, interface en 76 langues.**

**Outil en ligne :** https://oviainc.github.io/ledger-estimate/

![Flux de travail : devis, facture, livre, rapports](assets/workflow.svg)

![Aperçu de l'outil : l'éditeur de devis et la vue du compte de résultat côte à côte](assets/preview.svg)

## Ce que nous avons construit

Nous avons construit ce kit pour les deux tâches que chaque petite entreprise mène côte à côte : chiffrer le travail avant qu'il commence, et savoir ensuite ce que le travail a réellement rapporté. Les devis et le livre vivent habituellement dans des outils différents, si bien que le montant chiffré et le montant gagné s'écartent l'un de l'autre. Ici, ils partagent le même dossier.

Avec cet outil, nous :

- Créons un **devis** pour un client enregistré, avec des lignes chiffrées en quantité × taux, en quelques minutes
- Appliquons **nos propres taux de taxe** : nous définissons chaque taxe nous-mêmes, par nom et par taux, et nous l'appliquons par ligne ou une fois pour tout le document, si bien que le kit fonctionne où que nous travaillions et ne suppose jamais une juridiction
- Faisons passer chaque devis par un **flux de statuts** clair, brouillon, envoyé, accepté, refusé, si bien que la liste montre toujours ce qui attend encore une réponse
- Transformons un devis accepté en **facture en un clic**, mêmes lignes, mêmes taxes, rien à ressaisir
- Donnons à chaque facture une **date d'échéance** : un délai de paiement par défaut, enregistré sur le dossier de l'entreprise, la fixe quand un devis devient une facture, et la date de chaque facture peut être fixée ou effacée sur sa propre ligne, si bien qu'une facture n'est jamais en retard que par rapport à une date réellement convenue
- **Comptabilisons une facture au livre** quand l'argent est convenu : une écriture par groupe de taxe, si bien que la part de taxe de chaque vente est exacte sur le dossier dès le jour où elle arrive
- Tenons un **livre simple** : les entrées et les sorties d'argent, datées, face à un plan comptable que nous pouvons modifier, avec des valeurs par défaut sensées pour les produits, les charges, les actifs, les passifs et les capitaux propres, et la place d'ajouter les nôtres
- Enregistrons la **part de taxe dans chaque écriture**, la note qui l'explique et une référence de reçu, si bien que chaque ligne du livre peut être retracée jusqu'à son justificatif
- Définissons des **écritures récurrentes**, loyer, abonnements, provisions, et comptabilisons chaque échéance due en un clic, chacune à sa propre date
- Voyons le **compte de résultat par période** : nous choisissons les dates, et les produits et les charges se lisent par compte, convertis dans notre devise de base, avec la ligne de bénéfice en bas
- Voyons la **taxe collectée contre la taxe payée** pour la même période, par taxe, avec le solde encore dû, le montant dont la ligne de taxe doit répondre
- Voyons les **soldes des comptes** sur tout le plan, sur toute la période, dans la devise de base
- Gardons les **factures fournisseurs dues** sur une seule liste : chaque facture d'un fournisseur, avec sa référence, sa date, sa date d'échéance et son montant, comptabilisée au livre quand le coût est convenu et marquée payée quand l'argent part, si bien que ce que l'entreprise doit se lit dans le même dossier que ce qui lui est dû
- **Réglons une facture fournisseur en plusieurs fois** : nous enregistrons chaque paiement partiel quand il part, avec sa date, et chaque avoir fournisseur quand il est accordé, avec la référence de l'avoir, et le solde dû baisse aussitôt, si bien qu'une facture payée en partie montre ce qui reste réellement dû, jamais le total d'origine, et une facture est réglée quand ses paiements et ses avoirs la couvrent ensemble
- Voyons les **avoirs fournisseurs** dans les rapports : chaque avoir enregistré sur une facture, totalisé par devise avec le nombre d'avoirs et les factures qu'ils touchent, si bien que la liste de fin d'année des avoirs ouverts se lit dans le dossier au lieu d'être reconstruite à partir des relevés des fournisseurs
- **Vérifions chaque solde fournisseur face à son relevé** : nous enregistrons la date et le solde du relevé que chaque fournisseur a envoyé, dans la devise de ce relevé, et le kit calcule ce que les factures disent qui était dû à ce fournisseur à la même date, à partir des factures et des paiements partiels et avoirs enregistrés contre elles, et montre la différence, si bien qu'une facture manquante d'un côté, ou un paiement ou un avoir qu'un côté n'a jamais enregistré, reste visible jusqu'à ce qu'une vérification ultérieure l'efface
- **Vérifions chaque solde client face à sa confirmation** : nous enregistrons la date de la confirmation et le solde que chaque client confirme devoir à cette date, dans la devise des factures, et le kit calcule ce que les factures disent qui était dû par ce client à la même date, en comptant une facture payée après cette date comme encore due alors, et montre la différence, si bien qu'une facture manquante d'un côté, ou un paiement qu'un côté n'a jamais enregistré, reste visible jusqu'à ce qu'une vérification ultérieure l'efface. Marquer une facture payée inscrit maintenant la date de son paiement, si bien qu'un paiement ultérieur ne réécrit jamais une vérification déjà enregistrée
- Voyons l'**ancienneté des dettes fournisseurs** dans les rapports : chaque facture encore due placée selon sa date d'échéance, au solde encore dû après ses paiements partiels et ses avoirs, dans les mêmes tranches que les créances, par devise, les factures sans date d'échéance totalisées à part, et le tableau de bord compte les factures dues à côté des factures clients ouvertes
- Voyons l'**ancienneté des créances** dans les rapports : chaque facture ouverte placée selon sa date d'échéance, et non sa date de facture, dans pas encore due, 1 à 30, 31 à 60, 61 à 90 et plus de 90 jours de retard, par devise, les factures sans date d'échéance totalisées à part, et le tableau de bord compte les factures en retard à côté du total ouvert
- Voyons les **devis ouverts par âge** dans les rapports : chaque devis encore marqué envoyé, et pas encore au-delà de sa date de validité, groupé selon l’âge de sa date d’envoi (les 7 derniers jours, il y a 8 à 14 jours, il y a 15 à 30 jours, et plus de 30 jours), la plus longue attente nommée et un devis sans date d’envoi compté à part, afin que la relance due à chacun, une vérification dans les premiers jours, un mot utile sous deux semaines, un message de clôture après un mois de silence, se lise dans le registre lui-même
- Voyons les **issues des devis** dans les rapports : accepter ou refuser un devis y inscrit la date de la décision, un refus demande le motif donné par le client (prix ou budget, délai, un autre prestataire, périmètre, projet annulé, ou aucun motif donné), un devis encore marqué envoyé au-delà de sa date de validité compte comme expiré, à part d’un refus déclaré, et la vue lit les deux taux de transformation (parmi les devis décidés, et parmi tous les devis jamais envoyés), la transformation en montant par devise, le délai moyen de décision et les refus par motif, le tout à partir du registre lui-même
- Voyons la **perspective de trésorerie des 90 prochains jours** : à partir du solde comptable du jour, les factures ouvertes placées selon leur date d'échéance et chaque écriture récurrente placée à sa propre date avancent en trois périodes de 30 jours, chaque période se refermant dans la suivante, avec les factures fournisseurs encore dues placées selon leur date d'échéance, à leur solde dû, du côté des sorties, la clôture la plus serrée nommée, et les factures ou dettes sans date d'échéance fixée ou dues au-delà des 90 jours totalisées à part au lieu d'être placées sur une date qui n'a jamais été convenue
- **Rapprochons chaque compte de son relevé** : nous enregistrons la date et le solde du relevé de banque, de carte ou de processeur (dans la devise de base), et le kit calcule le solde comptable à la même date à partir des écritures du dossier et montre la différence, si bien qu'un solde qui ne correspond qu'aux livres n'est jamais pris pour un solde qui correspond au relevé, et toute différence reste visible jusqu'à ce qu'un rapprochement ultérieur l'efface
- Travaillons en **plusieurs devises** avec un tableau de taux que nous fixons nous-mêmes : chaque document et chaque écriture garde sa propre devise, et chaque total qui mélange les devises est converti avec nos taux
- Imprimons ou enregistrons tout devis ou toute facture en PDF propre depuis le navigateur
- Exportons le livre et les documents en **CSV** pour n'importe quel tableur, et exportons ou importons une **sauvegarde JSON** de tout
- **Importons le CSV de Reçu en tableau** comme écritures de charges : les en-têtes du tableau sont lus en français, en anglais ou en espagnol, la ligne de totaux est ignorée, et chaque ligne de reçu arrive comme une écriture de sortie à son total, avec ses deux colonnes de taxe conservées comme part de taxe, dans la devise nommée sur la ligne, ou dans la devise de base lorsque la ligne n'en nomme aucune, et importer le même tableau deux fois n'ajoute rien la deuxième fois
- **La réimportation d'un mois n'ajoute que les nouveaux reçus** : une ligne qui correspond déjà à une écriture par la date, le montant, la part de taxe, le magasin et la note est ignorée, donc le même mois peut revenir après l'ajout de reçus et seules les nouvelles lignes arrivent
- Ouvrons le kit pour la première fois et trouvons une **entreprise de démonstration fictive déjà chargée**, clairement marquée comme données de démonstration, pour que chaque vue montre de vrais chiffres avant le premier dossier ; un clic l'efface et elle ne revient jamais

## Pour qui nous l'avons construit

Les indépendants, les artisans, les consultants, les studios et les petites équipes de service qui chiffrent leur travail et tiennent leurs propres comptes, surtout les équipes qui travaillent avec des clients dans plus d'une langue et qui en ont assez de garder le devis, la facture et les comptes à trois endroits différents.

## Les langues, vraiment

L'interface porte un **sélecteur de 76 langues** : l'anglais est la source, le français et l'espagnol sont écrits à la main en entier, et les autres langues passent par le même flux de traduction que notre site. Les documents eux-mêmes restent écrits en **English, Français et Español**. Chaque devis et chaque facture porte aussi sa propre langue de document : un client qui reçoit des documents en français reçoit un devis en français, même si nous tenons les livres en anglais au quotidien. L'interface et le libellé des documents sont écrits dans chaque langue, et non passés par une traduction automatique mot à mot.

## Comment l'avantage fonctionne

- **Vos données s'accumulent ici.** Chaque client que nous enregistrons, chaque devis que nous envoyons et chaque écriture que nous comptabilisons rend la fin du mois suivant plus rapide. Cet historique croissant et structuré est un coût de changement qu'aucun tableur vierge ne peut égaler.
- **La profondeur des langues est la niche.** Les outils comptables mondiaux ajoutent souvent les langues comme une mince couche de traduction. Nous avons écrit tout le flux et les documents, en anglais, en français et en espagnol dès le départ, et l'interface porte 76 langues.
- **Le devis et les livres partagent le même dossier.** Un devis qui se convertit en un clic, et se comptabilise au livre groupé par ses propres taxes, relie le prix promis à l'argent gagné, un lien que des outils séparés ne font jamais.
- **Le dossier de taxe se compose.** Chaque écriture porte sa part de taxe, si bien que le tableau collecté contre payé se construit tout seul au fil de l'année au lieu d'être reconstruit à l'échéance.
- **Les dates d'échéance se composent aussi.** Chaque facture porte la date à laquelle son argent a été convenu, si bien que la vue d'ancienneté lit le retard dans le dossier lui-même : quel client dérive, et de combien, se voit avant que l'argent ne se fige, et non reconstruit de mémoire en fin de mois.
- **Les factures fournisseurs dues se composent aussi.** Chaque facture enregistrée reste sur la liste avec sa date d'échéance, si bien que l'ancienneté des dettes et le côté sorties de la perspective lisent le retard et le calendrier dans le dossier lui-même : quel fournisseur attend, et depuis combien de temps, se voit avant qu'un blocage ou des frais de retard n'arrivent, et non reconstruit à partir des boîtes de réception et des relevés en fin d'année.
- **Les règlements se composent aussi.** Chaque paiement partiel et chaque avoir fournisseur reste sur la facture qu'il a réglée, si bien que le solde encore dû se lit dans le dossier lui-même : quel fournisseur a été payé en partie, quel avoir a été accordé, et ce qui reste vraiment à payer se voit avant le nettoyage de fin d'année, et non reconstruit à partir des lignes bancaires et des avoirs dans un dossier.
- **Les vérifications fournisseurs se composent aussi.** Chaque solde de relevé enregistré reste à côté des factures contre lesquelles il a été vérifié, par fournisseur et par devise, si bien que la vérification fournisseur de fin d'année part du dernier solde convenu au lieu d'un tas de relevés, et une différence à laquelle un côté doit encore une réponse est reportée en pleine vue jusqu'à ce qu'elle soit trouvée.
- **Les vérifications clients se composent aussi.** Chaque solde confirmé enregistré reste à côté des factures contre lesquelles il a été vérifié, par client et par devise, si bien que la vérification client de fin d'année part du dernier solde convenu au lieu d'un tas de relevés et de réponses, et une différence à laquelle un côté doit encore une réponse est reportée en pleine vue jusqu'à ce qu'elle soit trouvée.
- **Les attentes ouvertes se composent aussi.** Chaque devis encore en attente garde sa date d’envoi au registre, si bien que la vue par âge lit depuis combien de temps chacun attend dans le dossier lui-même : quel devis attend une première vérification, lequel un mot utile, et lequel un message de clôture se voit avant que le travail ne soit gagné par quelqu’un d’autre, et non reconstruit à partir des boîtes de réception en fin de mois.
- **Les issues se composent aussi.** Chaque devis qui se termine laisse sa fin au registre, la date de la décision et, sur un refus, le motif donné par le client, si bien que le tableau de transformation s’affine à chaque devis envoyé au lieu d’être reconstruit de mémoire en fin d’année, et un refus sans motif enregistré reste visible comme exactement cela.
- **La perspective se compose aussi.** La perspective se lit à partir des dates d'échéance et des écritures récurrentes déjà au dossier, si bien que la période serrée à venir se voit dans les chiffres mêmes de l'entreprise, et elle s'affine chaque fois qu'une facture est datée ou qu'une écriture récurrente est fixée, au lieu d'être reconstruite à partir de suppositions au moment où la trésorerie vient à manquer.
- **Les rapprochements se composent aussi.** Chaque solde de relevé enregistré reste sur le dossier du compte à côté des écritures contre lesquelles il a été vérifié, si bien que le pointage de fin de mois part du dernier solde convenu au lieu de la mémoire, et une différence non effacée est reportée en pleine vue jusqu'à ce qu'elle soit trouvée.
- **Il s'ancre dans le flux mensuel.** Chiffrer, facturer, comptabiliser et lire le mois ne sont pas des tâches uniques ; c'est le rythme de l'entreprise. Un outil qui siège dans ce rythme reste.
- **Les clients le voient.** Chaque devis et chaque facture qu'un client reçoit vient d'ici ; les contreparties découvrent le kit par les documents eux-mêmes.

## Local d'abord et privé

Il n'y a ni compte ni serveur. Tout est stocké uniquement dans le stockage local du navigateur, sur l'appareil où il est utilisé. Rien n'est envoyé nulle part. Exportez une sauvegarde régulièrement, et importez-la sur un autre appareil chaque fois que nécessaire.

Multi-devise (USD, EUR, GBP, CAD, MXN, CHF, AUD) avec un tableau de taux et des taux de taxe que nous fixons nous-mêmes, nous définissons nos propres chiffres, si bien que le kit fonctionne où que nous travaillions.

## L'utiliser

Ouvrez l'outil, ajoutez les coordonnées de l'entreprise et nos propres taux de taxe une fois, enregistrez le premier client, et envoyez le premier devis. Aucune inscription ne se dresse sur le chemin.

## Licence

MIT, voir `LICENSE`.
