# KIT_Box

# Guide d'utilisation


![](https://github.com/Methyx/Visioconf-rence-pour-EHPAD/blob/KIT_Box_WIKI/Guide%20Utilisation%20KIT_Box_html_9584ce8.gif)


La KIT_Box ("Keep In Touch" Box) est une box de visioconférence qui est destinée à être installée sur une télé, en EHPAD ou chez des personnes agées dépendantes incapables d'utiliser correctement une tablette ou un Google Home pour communiquer avec leurs proches.

En effet, le but est que la personne n'ait rien à faire pour allumer l'écran, décrocher, ni même penser à charger l'équipement.

Pour l'instant, il n'est pas possible de passer des appels depuis la KIT_Box, mais seulement d'en recevoir. Cela viendra dans une future version, à l'aide d'une simple télécommande.

Tous les éléments pour réaliser votre KIT_Box (matériel, fichiers 3D du boitier, instructions de montage, fichiers et instructions d'installation logicielle) sont disponibles dans la page principale du Git : 
https://github.com/Methyx/Visioconf-rence-pour-EHPAD

Cette page constitue une guide d'utilisation.

## **1) Installation**

C'est très simple : Il suffit d'installer une webcam USB sur la Box, et de brancher la Box à une télé en HDMI.

Bien sûr, il faut également que la Box soit connectée à un réseau Wifi.

Il faut absolument que la télé sur laquelle est branchée la Box soit compatible avec le "CEC". C'est indiqué sur la notice de la télé, mais cela porte un nom différent pour chaque marque : BRAVIA Sync pour SONY, Viera Link pour Panasonic, Anynet+ pour Samsung, EasyLink pour Philips, ... Vérifiez bien ce point, et activez le service via les menus de la télévision si besoin.

![](https://github.com/Methyx/Visioconf-rence-pour-EHPAD/blob/KIT_Box_WIKI/Guide%20Utilisation%20KIT_Box_html_m29917fa6.gif)

_Branchement en mode "TV" : la Box est directement branchée sur la télé de la personne. Activez le CEC_ 



Si la TV de la personne n'est pas compatible HDMI-CEC, ou que vous souhaitez bénéficier de la fonctionnalité de Cadre Photos de la Box, vous pouvez l'installer sur une petite télé dédiée (on trouve des télés 20" compatibles pour une centaine d'euros). Attention, il faut bien une télé (et pas un écran) pour bénéficier du son lors des visios ;-)

Rem. : Il faut penser à activer le "CEC" sur la petite télé dans ce cas.

![](https://github.com/Methyx/Visioconf-rence-pour-EHPAD/blob/KIT_Box_WIKI/Guide%20Utilisation%20KIT_Box_html_843e901.gif)

_Branchement en Mode "Ecran" : la petite télé en bas sert uniquement d'écran à la Box._
_On peut bénéficier de la fonction Cadre Photos de la Box_



## **2) Réception d'un appel**

Alors d'abord, pour appeler votre proche, il suffit d'installer l'application GoogleDuo sur votre mobile, et de lancer un appel vidéo via l'adresse mail parametrée dans la Box lors de l'installation logicielle (cf "Installation Logicielle.rtf").

![](https://github.com/Methyx/Visioconf-rence-pour-EHPAD/blob/KIT_Box_WIKI/Guide%20Utilisation%20KIT_Box_html_m5d4f400.gif)

_Passer un appel depuis un téléphone avec l'appli GoogleDuo_



Dès que l'appel est détecté par la Box, elle prend automatiquement la main sur l'affichage (même si la télé était eteinte, elle sera rallumée, et basculée sur l'entrée HDMI de la Box), la sonnerie GoogleDuo retentit, le bouton rouge d'allume, et on voit apparaitre l'écran suivant :

![](https://github.com/Methyx/Visioconf-rence-pour-EHPAD/blob/KIT_Box_WIKI/Guide%20Utilisation%20KIT_Box_html_m728ba998.gif)

_Réception d'un appel : un soignant a 15 secondes pour refuser_

Pendant 15 secondes, un soignant présent dans la chambre peut appuyer (et maintenir) le bouton rouge afin de refuser l'appel.

Au bout de ce temps, l'appel est automatiquement accepté.

Et la viso conférence commence ! ;-)

![](https://github.com/Methyx/Visioconf-rence-pour-EHPAD/blob/KIT_Box_WIKI/Guide%20Utilisation%20KIT_Box_html_m1e40f5f6.gif)

_Copie de l'écran de la Box_

![](https://github.com/Methyx/Visioconf-rence-pour-EHPAD/blob/KIT_Box_WIKI/Guide%20Utilisation%20KIT_Box_html_100ca90f.gif)

_Copie d'écran de mon téléphone_

A la fin de la conférence (c'est forcément "l'appelant" qui raccorche), la Box se remet en mode "veille", c'est à dire :

* Retour au diaporama de photos dans le cas où on est en Mode "Ecran" (Box branchée sur un écran télé dédié)

* Basculement de la télé sur l'entrée TV dans le cas où on est en mode "TV" (Box branchée sur la TV de la personne)



## 3) Mise en sommeil programmée / ponctuelle

**Mise en sommeil programmée :**

Dans le fichier "Parametres.txt", il faut régler une heure de mise en sommeil, et une heure de réveil quotidiennes de la KIT_Box. Ainsi, pendant la nuit, plus aucun appel n'est accepté. De plus, si elle est branchée en mode "Ecran" (sur une télé dédiée), la KIT_Box éteint sa télé pendant la nuit.

**Mise en sommeil ponctuelle :**

Pendant la journée, il est possible de "bloquer" les appels pendant 15 à 60 minutes, ceci afin de permettre à un soignant d'intervenir en toute tranquillité pendant cette période.

Pour cela, il suffit d'appuyer sur le Bouton Rouge de la box.

Comme pour un appel, la KIT_Box "prend la main" sur la télé sur laquelle elle est branchée (allumage si besoin, basculement sur l'entrée HDMI), et fait apparaitre le menu suivant :

![](https://github.com/Methyx/Visioconf-rence-pour-EHPAD/blob/KIT_Box_WIKI/Guide%20Utilisation%20KIT_Box_html_17f1e34e.gif)

_Menu de demande de Blocage des appels_

A l'aide du bouton Bleu, on peut choisir la durée du blocage (ou annuler un blocage en cours).

Validez en appuyant sur le bouton Jaune.

Remarque : si aucune action n'a lieu pendant 20 secondes, le menu est quitté, et la demande annulée

Un fenêtre de confirmation apparait pendant quelques secondes :

![](https://github.com/Methyx/Visioconf-rence-pour-EHPAD/blob/KIT_Box_WIKI/Guide%20Utilisation%20KIT_Box_html_72269a84.gif)

_Confirmation de prise en compte du blocage_

Le bouton Rouge restera allumé pendant toute la durée du blocage.

Puis la KIT_Box "rend la main" à la télé :

![](https://github.com/Methyx/Visioconf-rence-pour-EHPAD/blob/KIT_Box_WIKI/Guide%20Utilisation%20KIT_Box_html_15e70922.gif)

_Retour automatique de la télé sur l'entrée "TV" (Deconnexion d'Anynet pour SAMSUNG)_



## 4) Chargement de photos pour le Cadre Photos

Le dossier qui contient les photos utilisées par le cadre photo est à indiquer dans le fichier "Parametres.txt". Vous pouvez, bien sûr, charger des photos dans ce dossier à l'aides des utilitaires fichiers du Raspberry.

Il est toutefois possible d'ajouter des photos directement depuis la KIT_Box (par exemple de la famille qui rend visite votre proche et souhaite ajouter quelques photos au diaporama)

Pour cela, il suffit d'insérer une clé USB dans l'un des ports USB libres de la KIT_Box, puis de choisir le dossier contenant les photos à copier.

Attention : Ne pas enlever la clé USB avant d'y avoir été invité.

Le menu suivant apparait à l'insertion d'une clé USB :

![](https://github.com/Methyx/Visioconf-rence-pour-EHPAD/blob/KIT_Box_WIKI/Guide%20Utilisation%20KIT_Box_html_m5472e7a9.gif)

_Interface de chargement de photos par clé USB_

Le titre en bleu indique le nombre de photos trouvées dans le dossier en cours.

Le menu en noir permet de choisir parmi les options suivantes :

* Charger les photos du dossier en cours

* Annuler

* Descendre dans l'arborescence des dossiers de la clé

Choisissez l'action voulue à l'aide du bouton Bleu.

Validez à l'aide du bouton Jaune

Une fois que vous avez choisi "Charger ce dossier" (ou "Annuler", ou encore si aucune action n'est affectuée en 15 secondes), vous obtenez la fenêtre de confirmation suivante :

![](https://github.com/Methyx/Visioconf-rence-pour-EHPAD/blob/KIT_Box_WIKI/Guide%20Utilisation%20KIT_Box_html_m28661bf4.gif)

Vous pouvez ( et même ... devez ... ;-) ) retirer la clé USB de la Box.

Le nombre de photos qui ont été trouvées et copiées est indiqué.

Au bout de quelques secondes, la KIT_Box reprend son mode précédent (surveillance des appels avec passage sur l'entrée TV ou reprise du diaporama photos)



## 5) Menu Systeme

Il existe un petit menu systeme dans la KIT_Box, qui permet de faire quelques opérations utiles. Pour y accéder, il faut appuyer sur le bouton Bleu

![](https://github.com/Methyx/Visioconf-rence-pour-EHPAD/blob/KIT_Box_WIKI/Guide%20Utilisation%20KIT_Box_html_2106e1b5.gif)

_Apparition du menu Systeme_

Toujours sur le même principe : On navigue dans le menu avec le bouton Bleu, et on valide avec le bouton Jaune.

Comme indiqué, il est possible de :

* Eteindre la télé (cela peut être utile lorsque que l'on fait des manips à distance le soir, et que l'on souhaite s'assurer que la télé est bien éteinte ;-))

* Passer la télé sur l'entrée "TV" (idem, utile lors de manipulations à distance)

* Quitter le programme (retour au systeme Raspberry)

* Reboot de la Box (Attention, en cas de reboot, la télé est parfois automatiquement allumée ... d'où l'utilité de la première option)



## 6) Et les capteurs infrarouges, ils servent à quoi alors ?

Effectivement, jusque là, on n'en a pas vu l'utilité ... ;-)

L'émetteur IR est situé à l'arrière de la KIT_Box.

Pour envoyer les signaux à la télévision, il faut donc placer la Box DEVANT la télévision ;-)

Le récepteur IR est placé à l'avant de la KIT_Box, pour recevoir les commande d'une éventuelle télécommande ...

 ![](https://github.com/Methyx/Visioconf-rence-pour-EHPAD/blob/KIT_Box_WIKI/Guide%20Utilisation%20KIT_Box_html_m5c63470b.gif)
![](https://github.com/Methyx/Visioconf-rence-pour-EHPAD/blob/KIT_Box_WIKI/Guide%20Utilisation%20KIT_Box_html_5699dd7a.gif)


J'ai ajouté les fonctionnalités IR récemment, pour 3 raisons :

**1-** En mode "Ecran", la télé de la personne est indépendante de la KIT_Box. Et elle est souvent allumée avec un volume assez fort ... Donc pendant les visios, c'est parfois pénible, car le volume de cette télé nuit à la bonne compréhension de chacun.

Il est donc possible, dans ce mode, d'envoyer un signal IR de MUTE à la télé principale.

Evidemment le même signal est envoyé à la fin de la visio pour "rendre" le son de sa télé à la personne.

**2-** En mode "TV", on n'a pas le problème précédent puisque que l'on bascule la visio a lieu avec la télé principale que l'on bascule sur HDMI.

Par contre, j'ai pu remarquer que les commandes CEC de bascule sur les entrées HDMI ou TV ne sont pas toujours bien interprétées par toutes les télé ... c'est le problème, j'imagine, d'une norme que chaque marque s'approprie et renomme ... :-(

Du coup, j'ai prévu de pouvoir envoyer des commandes IR pour ces actions de changement de source. Pour les commandes ON / OFF, je n'ai pas eu de souci, donc j'ai conservé les commandes CEC, car comme on peut envoyer différement ON ou OFF, c'est beaucoup plus pratique que l'IR qui est une bascule (donc on doit connaitre l'état précédent ... ce qui est impossible si quelqu'un utilise la télécommande de la télé).

Il est donc possible de choisir, via le fichier "Parametres.txt" si on veut utiliser des commandes IR pour les bascules de sources de la télé. Il sera alors nécessaire d'enregistrer les commandes nécessaires (avec la télécommande de la télé) par les fonctions "irrecord" (voir chapitre "enregister une télécommande").

**3-** J'envisage un évolution du système qui permettra à la personne de lancer des appels GoogleDuo, mais de façon très simple, à l'aide d'une petite télécommande : genre "Appel", "choisir une personne (pré-définie)", "Lancer" ;-)



## 7) Le fichier "Parametres.txt"

Il est important de bien comprendre et régler les options disponibles via ce fichier.

Ce fichier est stocké dans le répertoire /home/pi/Documents/ du Raspberry.

C'est un simple fichier texte. Pour l'éditer, vous pouvez utiliser l'éditeur texte du Raspberry.

Les différentes lignes de ce fichiers sont structurées ainsi :

Les lignes qui commencent par # sont des commentaires. Ils sont ignorés par le programme

NOM_DU_PARAMETRE : il ne doit PAS être modifié !

VALEUR_DU_PARAMETRE : la valeur est précédée de plusieurs espaces pour plus de lisibilité. Tous les espaces sont ignorées par le programme. Les valeurs possibles sont expliquées dans les commentaires qui précèdent le nom.

Les différents paramètres :

**Demarrage** : règle la façon de démarrer le programme

- Raspberry : Le programme se quitte immédiatement (utile uniquement dans le cas où le programme est lancé au démarrage du Raspberry)

- Photos : Activation de la fonctionnalité de Cadre Photo

- Visio : Désactivation du Cadre Photo

**Heure_Reveil** : Début de la plage d'activité quotidienne de la KIT_Box

Pour régler, par exemple 10h00, il faut mettre la valeur 1000

**Heure_Sommeil** : Fin de la plage d'activité quotidienne de la KIT_Box

Pour régler, par exemple 19h00, il faut mettre la valeur 1900

**Duree_Diapo** : Durée (en secondes) entre 2 photos du Cadre Photo

**Plein_Ecran** : Utile pour le Cadre Photo

OUI : le diaporama sera en plein écran

NON : le diaporama sera en mode fenêtré (accès aux fonctionnalités du Raspberry possible)

**Dossier_Photos** : chemin (absolu) du dossier contenant les photos du Cadre Photo

**Duree_Refus_Appel** : Durée (en secondes) de la boîte de dialogue de refus d'un appel

**HDMI_Raspberry** : Numéro de la prise HDMI de la télé sur laquelle est branché la KIT_Box

**Mode_TV** : Type de la télé branchée à la KIT_Box

Ecran : La KIT_Box est raccordée à une télé dédiée à la visioconférence (et au cadre photo)

TV : La KIT_Box est raccordée à la télévision principale de la personne

**Commande_tele** : Type de commandes envoyées à la télé pour changer de source

CEC : Envoi de commandes CEC (via cable HDMI)

IR : Envoi de commandes infrarouges. Dans ce cas, il est nécessaire d'enregistrer une télécommande, ainsi que les commandes nécessaires aux changement de source d'image (HDMI, TV)

**Telecommande_tele** : Nom de la télécommande enregistrée (à l'aide de l'instruction "irrecord") et à utiliser pour envoyer des ordres à la télévision.

**CommandeIR_tele_HDMI** : Nom de la, ou des, commandes (enregistrées avec l'instruction "irrecord") pour passer la télé sur l'entrée HDMI de la KIT_Box. Si plusieurs commandes sont nécessaire, il suffit de les séparer par une virgule, exemple :

KEY_COMPUTER,KEY_UP,KEY_OK pour envoyer les 3 commandes "Source", "Fleche vers le haut", "OK".

Chaque commande sera séparée d'une seconde de la précédente

**CommandeIR_tele_TV** : Nom de la, ou des, commandes (enregistrées avec l'instruction "irrecord") pour passer la télé sur l'entrée TV. Si plusieurs commandes sont nécessaire, il suffit de les séparer par une virgule (cf parametre précédent)

**CommandeIR_tele_MUTE** : Nom de la commande (enregistrée avec l'instruction "irrecord") de la touche MUTE de la télévision principale. Utile uniquement dans le cas du Mode_TV "Ecran"

**Telecommande_Rasp** : Inutile pour le moment (future version avec possibilité de lancer des appels)

**Journal_Appel** : chemin (absolu) du fichier texte qui historise tous les appels reçus, refusés, manqués

**Journal_Systeme** : chemin (absolu) du fichier texte de log de déroulement du programme. Ce fichier est ré-initialisé à chaque démarrage du programme.



## 8) Enregistrer une télécommande infrarouge avec "irrecord"

Pour bénéficier des commandes IR de la KIT_Box, il faut avoir installé LIRC (cf Guide d'installation logicielle), et il faut enregistrer sa télécommande (et les touches qui nous interessent) avec l'utilitaire "irrecord".

Avant un enregistrement, lancer d'abord la commande suivante :

sudo /etc/init.d/lircd stop

Puis lancer :

sudo irrecord -d /dev/lirc1

Ensuite, suivez bien les instructions qui s'affichent.

A savoir :

Le nom de la télécommande est libre : Entrez ce que vous voulez. C'est ce nom qu'il faudra mettre dans le fichier "Parametres.txt" (cf chapitre précédent)

Le nom des boutons n'est pas libre : Il faut entrer un des (nombreux !) noms intégrés dans LIRC à consulter ici :

https://gist.github.com/unforgiven512/0c232f4112b63021a8e0df6eedfb2ff3

Une fois la télécommande enregistrée, copiez le fichier créé par irrecord dans le répertoire de LIRC :

sudo cp NOM_DE_MA_TELECOMMANDE.lircd.conf /etc/lirc/lircd.conf.d/

Enfin, réactivez LIRC :

sudo /etc/init.d/lircd start

Voilà, c'est fait !

Vous pouvez alors modifier le fichier "Parametres.txt" pour indiquer le nom de la télécommande, et les commandes (noms des boutons) pour basculer la télévision en entrée HDMI ou en entrée TV.

Rebootez pour pise en compte des modifications.



