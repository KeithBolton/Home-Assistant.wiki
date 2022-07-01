EN COURS DE REDACTION

Suite à la demande de tutoriel depuis la publication de ma carte météo réalisée avec l'intégration Button-Card, je vais vous expliquer le principe de la structure de cette carte afin que vous puissiez la reproduire de votre coté.

<a href="https://zupimages.net/viewer.php?id=22/26/giog.png"><img src="https://zupimages.net/up/22/26/giog.png" alt="" /></a>

Dans un premier temps, vous aurez besoin de différentes intégrations listés ci-dessous. Je vous laisse le plaisir de les installer, je ne vais pas faire de tuto pour cela, vous trouverez facilement les explications sur internet.

### Intégrations
* OpenWeatherMap 
* Météo France 


Une fois les intégrations ajoutées à votre HA, vous aurez besoin des sensors suivants : 
### Sensors utilisés
* Date
* Température mini
* Température maxi
* Météo_fr (Pour la traduction des états du ciel, fait maison)
* Météo Indice UV (Aussi fait maison)
* Vent (Fait maison également)


***
Passons maintenant aux choses sérieuses, ajoutons les sensors indispensables au bon fonctionnement de cette carte météo.
Ouvrez votre fichier 'configuration.yaml' et ajoutez le premiers sensor de la liste.

### Sensor Date
Aucun mérite, j'ai trouvé le code sur le net, en vrai sur le GitHub de Aurel RV il me semble
``` # Date du jour
  - platform: template
    sensors:
      date_v2:
        entity_id: sensor.date
        friendly_name: "Date du jour"
        icon_template: mdi:calendar-today
        value_template: >
          {% set months = ["Janvier", "Février", "Mars", "Avril", "Mai", "Juin", "Juillet", "Août", "Septembre", "Octobre", "Novembre", "Décembre"] %}
          {{  now().day | string + ' ' + months[now().month-1] | string + ' ' + as_timestamp(now()) | timestamp_custom("%Y", True) }}
```

### Température min et max de la journée
Là, encore aucun mérite le code m'a été donné mais je ne sais plus par qui...
 ``` 
  # Température max prévue du jour
  - platform: template
    sensors:
      weather_temperature:
        friendly_name: Weather Température Max
        value_template: "{{ states.weather.migny.attributes.forecast[0].temperature|float|round(2) }}"
        
  # Température mini prévue du jour
  - platform: template
    sensors:
      weather_temperature_mini:
        friendly_name: Weather Température Mini
        value_template: "{{ states.weather.migny.attributes.forecast[0].templow|float|round(2) }}"
``` 

### Météo_fr (Pour la traduction des états du ciel, fait maison)
Soyez sympa, il y a surement des oublis que vous pourrez facilement ajouté 
``` 
  # Traduction fr des conditions du ciel # openweathermap 
  - platform: template
    sensors:
      meteo_fr:
        friendly_name: meteo fr
        value_template: >-
          {%if is_state("sensor.openweathermap_condition", "clear-night")  %}
            Nuit claire
          {% elif is_state("sensor.openweathermap_condition", "cloudy")  %}
            Nuageux
          {% elif is_state("sensor.openweathermap_condition", "partlycloudy") %} 
            Partiellement nuageux
          {% elif is_state("sensor.openweathermap_condition", "sunny")  %}
            Ensoleillé
          {% elif is_state("sensor.openweathermap_condition", "rainy")  %}
            Pluvieux
          {%- else -%}
            Condition non définie
          {%- endif %}
``` 

### Météo Indice UV (Aussi fait maison)
Remplacez XXX à la ligne "{% set indice_uv = states.sensor.xxx_uv.state|float|round(0) %}" par le nom de votre commune
``` 
  # Indice UV
  - platform: template
    sensors:
      meteo_indice_uv:
        friendly_name: "Météo indice UV"
        value_template: >-
          {% set indice_uv = states.sensor.xxx_uv.state|float|round(0) %}
          Indice UV 
          {%if indice_uv <= 2  %}
             {{indice_uv}} : Faible
          {% elif indice_uv >= 3 and indice_uv <= 5  %}
             {{indice_uv}} : Moyen
          {% elif indice_uv >= 6 and indice_uv <= 7  %}
             {{indice_uv}} : Elevé
          {% elif indice_uv >= 8 and indice_uv <= 10  %}
             {{indice_uv}} : Très élevé
          {% elif indice_uv >= 11 %}
             {{indice_uv}} : Extrême
          {%- else -%}
            ERROR
          {%- endif %}             

```     

### Vent (Fait maison également)
```    
  # Force du vent
  - platform: template
    sensors:
      meteo_force_du_vent:
        friendly_name: "Force du vent"
        value_template: >-
         {% set ventVitesse = states.sensor.openweathermap_wind_speed.state|float|round(2) %}
         {% if ventVitesse < 0.3 %}
           Air calme
         {% elif ventVitesse >= 0.3 and ventVitesse <= 1.5 %}
           Air léger
         {% elif ventVitesse >= 1.6 and ventVitesse <= 3.3 %}
           Légère brise
         {% elif ventVitesse >= 3.4 and ventVitesse <= 5.4 %}
           Brise légère
         {% elif ventVitesse >= 5.5 and ventVitesse <= 7.9 %}
           Vent modéré
         {% elif ventVitesse >= 8 and ventVitesse <= 10.7 %}
           Brise fraîche
         {% elif ventVitesse >= 10.8 and ventVitesse <= 13.8 %}
            	Forte brise
         {% elif ventVitesse >= 13.9 and ventVitesse <= 17.1 %}
           Vent fort
         {% elif ventVitesse >= 17.2 and ventVitesse <= 20.7 %}
           Coup de vent
         {% elif ventVitesse >= 20.8 and ventVitesse <= 24.4 %}
           Coup de vent de ficelle
         {% elif ventVitesse >= 24.5 and ventVitesse <= 28.4 %}
           Tempête
         {% elif ventVitesse >= 28.5 and ventVitesse <= 32.6 %}
          Tempête violente
         {% elif ventVitesse >= 32.7 %}
           Ouragan
         {% else %}
          Pas de vent         
         {%- endif %}
```      