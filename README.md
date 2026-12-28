Analyse FAIR

Analyse FAIR
F — Findable (Facile à trouver)

Les fichiers sont organisés dans des dossiers distincts (images/, results/) et portent des noms descriptifs. Le fichier measurements_raw.csv contient des colonnes permettant d'identifier les données. Cependant, le jeu de données ne possède pas d'identifiant persistant, ce qui limite sa découverte.

A — Accessible (Accessible)

Le projet est hébergé dans un dépôt GitHub initialement privé. Les fichiers utilisent des formats ouverts (CSV, TIFF, Markdown), mais leur consultation publique nécessite de rendre le dépôt accessible. Le fichier confidentiel INTERNAL_NOTE.txt est exclu grâce au .gitignore.

I — Interopérable

Les formats utilisés facilitent l'exploitation des données avec différents logiciels. Toutefois, certaines métriques ne sont pas harmonisées : les groupes n'ont pas toujours mesuré les mêmes composantes en IHC et en immunofluorescence. Cela limite les comparaisons directes.

R — Réutilisable

Les rapports et le notebook Python décrivent les méthodes et permettent de reproduire une partie de l'analyse. La réutilisation reste limitée par des données manquantes ou suspectes, ainsi que par l'absence de documentation complète des versions logicielles et de licence.

IMMUNOFLUORESCENCE

Images : IF_NEG_01, IF_POS_01, IF_TRT_01 (Fiji, ImageJ 1.54p).

Les canaux ont ete separes (Split Channels). L'intensite moyenne (0-255) a ete mesuree sur l'image entiere, sans seuil.

Rouge (EpCAM) : negatif 1.5784 ; positif 64.0450 ; traite 28.8132.

Bleu (noyaux) : 25.9858 pour les trois images.

Le rouge est plus faible sur l'image traitee que sur la positive. Le bleu ne change pas : il ne peut pas servir a mesurer EpCAM.

Sans seuil, le resultat ne depend pas d'un choix arbitraire.

COMPTAGE VIVANT/MORT

Vert = cellules vivantes, rouge = cellules mortes.

Seuil 80-255 ; taille 200-Infinity pixels carres ; circularite 0.00-1.00 ; bords exclus ; sans Watershed. Memes parametres pour les 4 comptages.

Avant : 52 vivantes, 5 mortes, viabilite apparente 91.23 %.

Apres : 28 vivantes, 27 mortes, viabilite apparente 50.91 %.

Calcul : vivantes / (vivantes + mortes) x 100.

CHOIX DES PARAMETRES (essais sur BEFORE, canal vert)

Taille 0 : 123 objets ; taille 50 : 57 ; taille 200 : 52 ; taille 200 avec Watershed : 88 (essai indicatif).

La taille 200 retire les petits points et fragments.

Watershed a ete ecarte car il decoupait des cellules uniques. Les cellules collees sont donc parfois comptees comme une seule.

Dans les premiers essais, la borne haute du seuil etait un peu sous 255 ; les comptages sans Watershed sont identiques a 80-255.

COMPARAISON

Northbridge : 91.23 % puis 50.91 %, comme nous.

Westhaven : 92.48 % puis 64.29 %, sans taille minimale.

LIMITES

Un seul champ simule par condition, sans repetition biologique. On ne peut pas conclure a l'efficacite reelle du traitement.

Analyse Python
Qualité des données
Le fichier brut contient 34 lignes. Nous avons retiré 2 doublons exacts (ca devient 32 lignes), 1 valeur vide (alors 31 lignes) et 1 pourcentage impossible de 140 % (et a la fin 30 lignes). Northbridge a mesuré le canal bleu sous le nom mean_red. Westhaven a mesuré l'hématoxyline sous le nom dab_area_pct.

Décision du groupe
Les mesures « mean_red » de Northbridge et « dab_area_pct » de Westhaven sont conservées, sans être renommées, et signalées. D'après les rapports, elles correspondent au canal bleu et à l'hématoxyline. Elles restent visibles pour la traçabilité, mais ne sont pas utilisées pour conclure sur EpCAM.

Immunohistochimie (EpCAM)
Méthode de mesure et choix du seuil
Les mesures IHC ont été réalisées avec Fiji (ImageJ 1.54p), sur une copie des images originales. La déconvolution des couleurs a été effectuée à l'aide des vecteurs « H DAB ». La composante DAB (Colour_2) a été seuillée dans l'intervalle 0–175, sans appliquer définitivement le seuil à l'image. Le pourcentage de surface (%Area) a ensuite été mesuré sur l'image entière. Le même seuil a été appliqué aux neuf images.

Quatre seuils (100, 125, 150 et 175) ont été testés sur les images NEG_01, POS_01 et TRT_01. Le seuil 175 a été retenu car le contrôle négatif reste proche de zéro (0,0194 %) et permet de mieux prendre en compte le marquage brun pâle de TRT_01 que le seuil 100.

Sur le champ 01, la diminution du marquage entre les conditions positive et traitée varie selon le seuil : 69,9 % à 100, 60,9 % à 125, 52,1 % à 150 et 43,6 % à 175.

Comparaison des résultats entre les groupes
La variation négative correspond à une diminution du marquage entre les conditions positive et traitée. Les diminutions observées sont de 35,7 % pour notre groupe (Independent), 44,7 % pour Northbridge et 23,8 % pour Westhaven.

Notre groupe et Northbridge présentent une tendance similaire, avec des contrôles négatifs proches de zéro. Un faible signal dans le contrôle négatif indique une faible coloration non spécifique et un bruit de fond limité. La différence d'ampleur entre les deux groupes peut notamment être liée aux seuils utilisés : 0–175 pour notre groupe et 0–150 pour Northbridge.

Westhaven présente un résultat différent, avec notamment un signal de 35,6 % dans le contrôle négatif. Ce résultat est particulièrement problématique, car le contrôle négatif, réalisé sans anticorps primaire, devrait présenter un signal spécifique proche de zéro. D'après son rapport, Westhaven a mesuré la composante hématoxyline (Colour_1), qui colore les noyaux, au lieu de la composante DAB associée au marquage EpCAM.

Vérification de la composante mesurée
Afin d'évaluer ce choix méthodologique, les deux composantes ont été comparées sur les images POS_01 et NEG_01 avec notre intervalle de mesure 0–175.

Composante	POS_01 (%)	NEG_01 (%)
DAB (Colour_2)	60,5420	0,0194
Hématoxyline (Colour_1)	18,1475	33,8132
La composante hématoxyline présente un signal élevé dans le contrôle négatif, contrairement à la composante DAB. Elle ne constitue donc pas une mesure valide du marquage EpCAM dans cette analyse. Les résultats de Westhaven ne peuvent ainsi pas être directement interprétés comme une mesure de l'expression d'EpCAM.

Pour Westhaven, notre recalcul donne une diminution de 23,8 %, alors que son rapport initial indique une légère augmentation. Cette différence s'explique notamment par le retrait d'une valeur impossible de 140 % : la moyenne de la condition traitée repose donc sur deux images au lieu de trois.

Interprétation et limites
Le pourcentage de surface (%Area) représente la proportion de l'image dépassant le seuil de détection. Il ne mesure directement ni l'intensité du marquage ni la quantité de protéine EpCAM.

La comparaison entre les groupes nécessite des protocoles, des acquisitions, des seuils et des champs d'observation comparables. Les images étant simulées, les trois images par condition ne représentent pas trois répétitions biologiques indépendantes. Les résultats montrent des différences de marquage, mais ne permettent pas de conclure à une efficacité réelle du traitement.

Immunofluorescence
Notre groupe et Westhaven detecte le canal rouge (EpCAM), on observe une différence entre les conditions : négatif 1,58, positif 64,05 et traité 28,81. Le signal rouge est donc plus faible sur l'image traitée que sur l'image positive (peut etre l'effect du traitement car differents conditions = different resultats etre traité et non traité). Northbridge obtient la même valeur (25,99) dans les trois conditions (negative, positive et traité), car il a mesuré le canal bleu (correspond aux noyaux). Sa mesure n'est donc pas pertinente pour EpCAM (non valide car ne mesure pas ce qu'il faut mesurer), et avec une seule image par condition, nous ne pouvons pas conclure à un effet réel du traitement (une limite).

Viabilité apparente
Viabilité apparente (%) = cellules vivantes / (cellules vivantes + cellules mortes) × 100. Elle est applee « apparente » car elle repose sur le comptage d'objets colorés dans une image (cellule detectee par comptage et pas une vrais proportion de cellule vivante) : ca veut dire des cellules collées ou des fragments peuvent fausser le nombre. Avant / après: La viabilité passe de 91,23 % à 50,91 % pour notre groupe et pour Northbridge, et de 92,48 % à 64,29 % pour Westhaven. Une baisse pour les trois. Westhaven n'a pas fixé de taille minimale (0 px²), mais 200 px² pour Northbridge et nous. Il compte donc aussi de petits stuctures et fragments : sur l'image « avant », notre manipulation sur Fiji sur le canal vert donne 123 objets sans taille minimale, contre 52 avec 200 px²(ca signifie que la taille minimale change reelement les resultats de comptage). Limites : La presence de seulement d'une image simulée avant et d'une après, sans répétition. On ne peut pas conclure à l'efficacité réelle du traitement.

Utilisation de l'IA
L'assistance de **Claude** a été utilisée ponctuellement, le 25/12/2026, comme outil d'appui à certaines étapes du projet, notamment pour faciliter la consolidation de certains exports Fiji, apporter une aide à la rédaction et à l'amélioration du notebook Python, ainsi que pour la reformulation de quelques passages rédactionnels.

L'utilisation de cet outil n'a pas concerné l'ensemble du travail. Les analyses, les manipulations expérimentales, les choix méthodologiques et les décisions scientifiques ont été réalisés et/ou examinés par les membres de l'équipe. Les paramètres d'imagerie (Fiji/ImageJ 1.54p), les contrôles qualité, les éventuelles exclusions et l'interprétation biologique ont fait l'objet d'une vérification humaine.
