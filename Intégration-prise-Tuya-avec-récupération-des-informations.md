Suite à l’ajout de panneaux solaire Plug & Play de Sunology et de la prise connectée (Tuya) fournie avec le kit, j’ai voulu récupérer les informations de la prise pour les ajouter à HA afin de ne pas regarder l’application mobile à chaque fois.
Une fois la prise bien paramétrée dans la configuration Tuya Local comme le montre les captures ci-dessous, il est possible d’ajouter les quelques lignes de code dans votre fichier configurations.yaml dans la partie « sensor ».


**Première page de configuration**

![image](https://user-images.githubusercontent.com/84680846/233589493-f3988dc8-7ef9-4f80-9113-4a7a334d756a.png)

![image](https://user-images.githubusercontent.com/84680846/233589795-d339e9cd-38c4-4326-9417-21f4cd12738e.png)

Validez


**Seconde page de configuration**

![image](https://user-images.githubusercontent.com/84680846/233590148-aa19746c-1c37-45b1-8fb1-80c18dd99b62.png)

Validez



**Fichier configurations.yaml**

Pensez à modifier "prise_panneaux_solaire" par le nom de votre prise

```
  # Panneaux solaire Sunology via la prise connectée Tuya
  - platform: template
    sensors:
      tuya_switch_prise_panneaux_solaire_voltage:
        value_template: >-
          {{ states.switch.prise_panneaux_solaire.attributes["voltage"] }}
        unit_of_measurement: "V"
      tuya_switch_prise_panneaux_solaire_current:
        value_template: >-
          {{ states.switch.prise_panneaux_solaire.attributes["current"] }}
        unit_of_measurement: "mA"
      tuya_switch_prise_panneaux_solaire_consumption:
        value_template: >-
          {{ states.switch.prise_panneaux_solaire.attributes["current_consumption"] }}
        unit_of_measurement: "W"
```

Recharger votre fichier configurations.yaml et vous devriez pouvoir les ajouter via une nouvelle carte.

![image](https://user-images.githubusercontent.com/84680846/233592018-667109fd-aa44-44aa-94a6-d1729b0b629b.png)


