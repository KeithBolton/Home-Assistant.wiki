
###  **Merci d'indiquer l'url de cette page pour tout partage**

> N'hésitez pas à laisser un commentaire, c'est comme ça que les choses peuvent avancer et s'améliorer.
> Si vous aimez ce tutoriel, cliquez sur _**Star**_ en haut à droite de l'écran pour dire que vous avez appréciez 
> Plus j'aurai d'étoile et plus je serai heureux de partager mes autres codes avec vous 😉

Vous cherchez un comparateur de stations service afin de connaitre la station la moins cher en fonction du carburant alors ce petit Wiki est là pour vous ;) Bien évidement, ceci est utile si vous avez plusieurs stations service regroupées dans une petite zone, par exemple j'en ai 3 dans un rayon d'un kilomètre.

Ce que je vous propose donc c'est de passer de l'image de gauche à celle de droite. 

<table>
<tr>
<td><a href="https://zupimages.net/viewer.php?id=22/27/vr07.png"><img src="https://zupimages.net/up/22/27/vr07.png" alt="" /></a></td>
<td><a href="https://zupimages.net/viewer.php?id=22/27/kyui.png"><img src="https://zupimages.net/up/22/27/kyui.png" alt="" /></a></td>
</tr>
</table>

Pour commencer, vous devez ajouter et configurer l'intégration [PrixCarburant](https://github.com/ryann72/prixCarburant-home-assistant) sur votre HA, pas de panique, tout est très bien expliqué sur la page du dépot.

Une fois ceci fait, il ne vous reste plus qu'à ajouter une carte **Markdown** pour récupérer les informations dans des variables et créer les conditions.

Dans cette fenêtre, nous allons commencer par créer les différents variables en fonction des carburents et des stations service.
Exemple : Pour du gasoil, je vais récupérer dans une variable le prix au litre de chaque sations afin des les comparer entre elles et d'en ressortir la plus intéressante niveau prix au litre.


```
{% set Gasoil_Leclerc = state_attr("sensor.prixcarburant_XXX1", "Gasoil") %}
{% set Gasoil_Intermarche = state_attr("sensor.prixcarburant_XXX2", "Gasoil") %}
{% set Gasoil_Carrefour = state_attr("sensor.prixcarburant_XXX3", "Gasoil") %}

{% set E10_Leclerc = state_attr("sensor.prixcarburant_XXX1", "E10") %}
{% set E10_Intermarche = state_attr("sensor.prixcarburant_XXX2", "E10") %}
{% set E10_Carrefour = state_attr("sensor.prixcarburant_XXX3", "E10") %}

{% set E95_Leclerc = state_attr("sensor.prixcarburant_XXX1", "E95") %}
{% set E95_Intermarche = state_attr("sensor.prixcarburant_XXX2", "E95") %}
{% set E95_Carrefour = state_attr("sensor.prixcarburant_XXX3", "E95") %}

{% set E98_Leclerc = state_attr("sensor.prixcarburant_XXX1", "E98") %}
{% set E98_Intermarche = state_attr("sensor.prixcarburant_XXX2", "E98") %}
{% set E98_Carrefour = state_attr("sensor.prixcarburant_XXX3", "E98") %}
```

Une fois ceci terminé, il faut maintenant comparer les stations entre elles. Pour cela, rien de plus simple que de déterminer la sation la moins en utilisant des conditions basiques. J'ai aussi ajouté la date de la dernière mise à jour des stations afin de s'assurer que les tarifs soient les bons. Je vous montre l'exemple pour le gasoil mais les conditions sont exactement les mêmes pour les autre carburants. Remplacez simplement le nom du carburant présent dans les variables pour comparer un autre carburant (exemple : Station_Gasoil_Nom -> Station_E10_Nom -> Station_SP98_Nom...).

```
{% if (Gasoil_Leclerc <= Gasoil_Intermarche and Gasoil_Leclerc <= Gasoil_Carrefour)  %}
{% set Station_Gasoil_Nom = "Leclerc"%}
{% set Station_Gasoil_Prix =  Gasoil_Leclerc %}
{% set Station_Gasoil_Last_update =  state_attr("sensor.prixcarburant_XXX1", "Last update") %}
{% elif (Gasoil_Intermarche <= Gasoil_Leclerc and Gasoil_Intermarche <= Gasoil_Carrefour)  %}
{% set Station_Gasoil_Nom = "Intermarché"%}
{% set Station_Gasoil_Prix =  Gasoil_Intermarche %}
{% set Station_Gasoil_Last_update =  state_attr("sensor.prixcarburant_XXX2", "Last update") %}
{% elif (Gasoil_Carrefour <= Gasoil_Leclerc and Gasoil_Carrefour <= Gasoil_Intermarche)  %}
{% set Station_Gasoil_Nom = "Carrefour"%}
{% set Station_Gasoil_Prix =  Gasoil_Carrefour %}
{% set Station_Gasoil_Last_update =  state_attr("sensor.prixcarburant_XXX3", "Last update") %}
{%- endif %}
```
Je ne vous donne pas toutes mes lignes avec mes conditions, car je ne sais pas si vous allez comparer 2, 3 ou plus de stations service, libre à vous de modifier les comparaisons en fonction du nombre de stations que vous allez analyser. Ceci n'est que pour l'exemple.

Une fois vos comparaisons terminées, il ne vous reste plus qu'à ajouter les résultats dans un tableau (HTML).

```
    <table>
        <tr>
            <td>Carburant</td>
            <td>   </td>
            <td>Station</td>
            <td>   </td>
            <td>Prix L</td>
            <td>   </td>
            <td>Mise à jour</td>
            <td>   </td>
            <td>Tarif Plein</td>
        </tr> 
        <tr>
            <td>Gasoil</td>
            <td>   </td>
            <td>{{ Station_Gasoil_Nom }}</td>
            <td>   </td>
            <td>{{ Station_Gasoil_Prix }} €</td>
            <td>   </td>
            <td>{{Station_Gasoil_Last_update}}</td>
            <td>   </td>
            <td>{{(Gasoil_Leclerc | float * 71)|round(2) }} €</td>
        </tr> 
        <tr>
            <td>E10</td>
            <td>   </td>
            <td>{{ Station_E10_Nom }}</td>
            <td>   </td>
            <td>{{ Station_E10_Prix }} €</td>
            <td>   </td>
            <td>{{Station_E10_Last_update}}</td>
            <td>   </td>
            <td>{{(Station_E10_Prix | float * 50)|round(2) }}  €</td>
        </tr> 
        <tr>
            <td>SP95</td>
            <td>   </td>
            <td>{{ Station_E95_Nom }}</td>
            <td>   </td>
            <td>{{ Station_E95_Prix }} €</td>
            <td>   </td>
            <td>{{Station_E95_Last_update}}</td>
            <td>   </td>
            <td>{{(Station_E95_Prix | float * 50)|round(2) }}  €</td>
        </tr>
        <tr>
            <td>SP98</td>
            <td>   </td>
            <td>{{ Station_E98_Nom }}</td>
            <td>   </td>
            <td>{{ Station_E98_Prix }} €</td>
            <td>   </td>
            <td>{{Station_E98_Last_update}}</td>
            <td>   </td>
            <td>{{(Station_E98_Prix | float * 50)|round(2) }}  €</td>
        </tr>  
    </table> 
```

Ah, j'allais oublier, la dernière colonne de ce tableau calcule le tarif du plein de mes voitures. Attention, ce tarif n'est que théorique car il est basé sur le volume total des réservoirs. Je pense que comme beaucoup, votre diesel est pour les grands trajets et que l'essence est pour la petite voiture. Dans ce cas, j'ai repris les fiches techniques de mes 2 voitures pour calculer le plein théorique. Vous pouvez bien sûr adapter le coût du plein théorique à vos voitures en modifiant le nombre 71 (litres pour mon diesel) et 50 (litres pour mon essence) aux variables : 
```
            <td>{{(Gasoil_Leclerc | float * 71)|round(2) }} €</td>
```
Une fois toutes ces étapes réalisées, vous devriez avoir ce résultat : 

<a href="https://zupimages.net/viewer.php?id=22/27/kyui.png"><img src="https://zupimages.net/up/22/27/kyui.png" alt="" /></a>

### Vidéo pour débutant => [https://youtu.be/bV-9juJ-v4Y](https://youtu.be/bV-9juJ-v4Y)

Je vous explique comment ajouter/modifier des variables dans le code pour l'adapter à vos besoins 😉
