# Index.html
De 4 pages (Home, Vegan, Protein & Intermittent Fasting) hebben elk hun eigen section.
In elk section zit er een media-groep(**destination**) met daarin de li'tjes waar de data van de API gerenderd worden: 
![2022-03-17 (7)](https://user-images.githubusercontent.com/97689634/158811907-b4e95d04-486f-41d9-9d74-0b4ff79418ab.png)

# Script.js | eerste methode
Eerste methode om de query per page te laten functioneren. Bij deze methode query = link. Hierbij wordt de data alleen gerenderd in media-groep1 en niet bij de andere media-groepen. Voor dit heb ik gebruik gemaakt van een **routie-library** die correspondeert met de linkjes in HTML:
![2022-03-17 (9)](https://user-images.githubusercontent.com/97689634/158813977-e77a77c3-a90a-4e7f-8467-c77206444163.png)
![2022-03-17 (10)](https://user-images.githubusercontent.com/97689634/158814700-9fdbdfda-373d-4829-b0fc-cb68785dc099.png)

# Script.js | fetch & render data eerste methode
![2022-03-17 (11)](https://user-images.githubusercontent.com/97689634/158817080-9ad2b1e9-5973-4d7a-9b03-1642e34f606d.png)
![2022-03-16 (1)](https://user-images.githubusercontent.com/97689634/158823132-37d7b0c7-89b9-4528-a251-448481f6621a.png)

# Script.js | verbeterde methode
De query zit niet in module fetchData.js. Deze is eruit gehaald omdat het een variabel is. De query wordt aangeroepen in script.js. 
In index.html zijn er 3 media-groepen(1,2,3) voor het inladen van data. Om tegelijk de data te laden in de 3 verschillenden groepen is er een functie gemaakt in renderData.js. Functie **destination** zorgt hiervoor. Eerst werd de data alleen geladen in media-groep1. In plaats daarvan heb ik van de locatie een variabele gemaakt om deze aan te roepen in module fetchData.js en script.js:

![2022-03-17 (13)](https://user-images.githubusercontent.com/97689634/158818798-7bd1d726-20ec-4928-b5a4-a2c2d83347a5.png)
![2022-03-17 (15)](https://user-images.githubusercontent.com/97689634/158819541-ea00a243-820d-4c97-ad7c-56881ea4da7d.png)
![2022-03-17 (17)](https://user-images.githubusercontent.com/97689634/158820138-a090230a-8689-4b65-8284-2675ffb4892d.png)

# Script.js | resultaat verbeterde methode

![ezgif com-gif-maker (2)](https://user-images.githubusercontent.com/97689634/158824761-a31a672a-53a7-459a-ac2b-012c8e9868d3.gif)
