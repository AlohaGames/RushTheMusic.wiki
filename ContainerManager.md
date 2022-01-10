# ContenairManager

**Tout les GameObject instanciés dynamiquement doivent se voir attribué un conteneur** pour rendre la scene claire et propre.
Il est possible d'utiliser le ContenairManager pour ajouter les objets aux conteneurs en une ligne. 

![image](https://user-images.githubusercontent.com/43964335/148740220-f10db984-ecc2-4143-8ffc-afd20aee097a.png)

Exemple d'ajout d'une tuile au conteneur des tuiles :
```c#
ContainerManager.Instance.AddToContainer(ContainerTypes.Tile, tile);
```

⚠️ Si ça ne marche pas c'est que le game object possède sans doute déjà un autre parent ou quelque chose comme ça.
