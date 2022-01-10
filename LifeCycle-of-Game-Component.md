# Gros refacto du cycle de vie de notre jeu 

![image](https://user-images.githubusercontent.com/43964335/148739433-ddc1060d-f162-437f-8afb-a75a7eeb3ed3.png)

Le cycle de vie est géré uniquement par le GameManager avec l'appel des fonctions "FinishLevel" et "FinishGame". Mettre fin au jeu met également fin au niveau.

La deux fonctions vont venir trigger les Events StopGame et StopLevel. Il est nécéssaire de s'abonner à l'un et l'autre dans les différents manager pour reset le jeu correctement.

Par exemple : 
- Le TilesManager doit se reset entre chaque level --> StopLevel 
- L'inventaire lui ne doit reset qu'à la fin de la partie --> StopGame