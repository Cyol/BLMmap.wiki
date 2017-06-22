La Carte est celle de Balt qui a été découpé en morceaux à différentes échelles.
J'utilise la bibliothèque Javascript "Leaflet"
Actuellement j'utilise un xml de ma fabrication pour stocker les informations liées aux villes.
Le format est :

`    <lieu>`
        `<nom>Markony</nom>`
        `<affiliation>Thunk</affiliation>`
        `<habitants>4000</habitants>`
        `<divers>Comptoir commercial</divers>`
        `<chagars>`
            `<chagar num="71" visibilite="mj">Visite à Markony 1/2</chagar>`
            `<chagar num="72" visibilite="mj">Visite à Markony 2/2</chagar>`
        `</chagars>`
        `<coordonnees>`
            `<lat>124</lat>`
            `<lng>61</lng>`
        `</coordonnees>`
    `</lieu>`

Vous pouvez chopper le fichier xml à l'url suivante : http://cyol.fr/blmMap/data/ville.xml
Si vous vous sentez le courage de l'étoffer, renvoyer moi la nouvelle version et je la mettrais en ligne.

Je dois pouvoir sans trop de problème taper sur une source externe qui serait plus facilement éditable, reste à se mettre d'accord sur une structure de données qui soit exploitable pour le logiciel et pas trop galère pour la renseigner.
On peut rajouter toutes sortes d'informations (genre la distance à Pôle d'une ville donnée, des références d'ouvrages et de pages), il "suffit" d'ajouter des blocs (comme <divers> ou <chagars> qui contient plusieurs <chagar>), et de mon coté il me "suffit" d'ajouter la lecture de ces nouveaux blocs et la transcription des informations supplémentaires dans la popup.
En fait à ce niveau la seule limite est le temps qu'on peut y consacrer (et la lourdeur du nombre d'informations, histoire de rester lisible ;:) ) !
Et là clair que réfléchir à stocker les infos sur une source commune éditable permettra à plus de mains de se partager le travail !
Je n'ai pas encore réfléchi à cette source externe, si vous avez des idées/suuggestions...

En ce qui concerne une fonction de calcul de distance, je n'en sais encore rien. Comme signalé, j'utilise une bibliothèque javascript (leaflet) que je ne connaissais pas du tout avant de commencer à vouloir faire ça et je tâtonne pour adapter les fonctions que je trouve aux fonctionnalités que j'imagine (ou qu'on me propose ;) ).
Je verrais à mettre mon code sur Git si d'autres développeurs veulent s'amuser. Je vous en communiquerais le lien dès que c'est fait.

Dernier truc, si vous allez sur : http://cyol.fr/blmMap/?c=1 (donc juste en rajoutant ?c=1), un clic sur la carte vous donnera les coordonnées du click. Je me suis servi de ça pour chopper tous les points correspondant aux villes.