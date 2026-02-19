# Rapport du meutre de SQL City

## Il y a eu un meurtre à SQL City, je cherche à découvrir le coupable.

```SQL 
   SELECT * FROM crime_scene_report
      ...> WHERE city = 'SQL City';
   ```

Cette commande permet d'afficher les rapports de crimes qui ont eu lieu à SQL City.

Certains crimes paraissaient suspects.

```SQL
   SELECT * FROM crime_scene_report
      ...> WHERE city = 'SQL City' AND date = '20180215'
      ...> ;  
```

| date     | type   | description                                              | city     |
|----------|--------|----------------------------------------------------------|----------|
| 20180215 | murder | REDACTED REDACTED REDACTED                               | SQL City |
| 20180215 | murder | Someone killed the guard! He took an arrow to the knee!  | SQL City |


J'ai trouvé le crime "Someone killed the guard! He took an arrow to the knee!" suspect. J'ai donc regardé s'il y avait d'autres crimes commis ce jour-là. Finalement rien de concluant.

J'ai recommencé avec un autre crime suspect, et cette ci fois le résultat était plus concluant. 

```SQL 
   SELECT * FROM crime_scene_report
      ...> WHERE city = 'SQL City' AND date = '20180115';
   ```

| date     | type    | description                                                                                                                                                                                                 | city      |
|----------|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| 20180115 | assault | Hamilton: Lee, do you yield? Burr: You shot him in the side! Yes he yields!                                                                                                                                | SQL City  |
| 20180115 | assault | Report Not Found                                                                                                                                                                                            | SQL City  |
| 20180115 | murder  | Security footage shows that there were 2 witnesses. The first witness lives at the last house on "Northwestern Dr". The second witness, named Annabel, lives somewhere on "Franklin Ave".              | SQL City  |


### Enquête sur les suspects et temoins
Je cherche donc les noms Hamilton, Lee, Burr et Annabel, ainsi que le 1er temoin vivant a Northwestern Dr. Le crime recherchait se passa donc le 15 Janvier 2018, soit 20180115.


```SQL 
   SELECT * FROM person                          
      ...> WHERE name = 'Hamilton'; // personne / Mauvaise commande
   ```

J'ai rentré une mauvaise commande, ne m'affichant rien. J'ai donc essayé une autre commande.

```SQL 
   SELECT * FROM person        
      ...> WHERE name like 'Hamilton%'; // personne
   ```

Finalement rien ne sort quand même. Hamilton est absent de la base, suspect éloigné.

Je teste alors avec Lee.

```SQL
   SELECT * FROM person
      ...> WHERE name like 'Lee%';
   ``` 

| id    | name             | license_id | address_number | address_street_name          | ssn       |
|-------|------------------|------------|----------------|----------------------|-----------|
| 55582 | Leena Fiorita    | 558157     | 40             | Brindle Way          | 125445091 |
| 63298 | Leena Karol      | 409769     | 1131           | New Market Circle    | 712269140 |
| 66639 | Leena Fahrner    | 819142     | 436            | Autotech Way         | 832694795 |
| 75057 | Leena Swadling   | 118698     | 1942           | Old Highbridge Rd    | 368578850 |

Cette fois ci plusieurs noms sortent. 

Lee, est ce un diminutif de Leena, ou bien est ce 2 personnes différentes. Dans le doute Leena est une suspecte mineur.

Je teste avec Burr.

```SQL
   SELECT * FROM person     
   ...> WHERE name like 'Burr%';
   ```
Rien. Burr est éloigné des suspects.

Maintenant, je teste avec Annabel.

```SQL
   SELECT * FROM person     
   ...> WHERE name like 'Annabel%';
   ```

| id    | name                 | license_id | address_number | address_street_name     | ssn       |
|-------|----------------------|------------|----------------|-----------------|-----------|
| 16371 | Annabel Miller       | 490173     | 103            | Franklin Ave    | 318771143 |
| 78354 | Annabell Siona       | 158932     | 978            | Whitewater Dr   | 800278294 |
| 78799 | Annabell Droneburg   | 984316     | 1944           | W Natalie Dr    | 478793500 |
| 86541 | Annabell Zwilling    | 709133     | 1859           | Patti Rd        | 332961158 |

La Annabel que nous recherchons vit à Franklin Ave. Le 2eme témoin se prénomme donc Annabel Miller.

`16371|Annabel Miller|490173|103|Franklin Ave|318771143`

### Enquête sur Annabel Miller

Après avoir récupéré son ID, je cherche dans la table des interviews.

```SQL
   SELECT * FROM interview 
      ...> WHERE person_id = '16371';  
   ```

| person_id | transcript                                                                                                                         |
|-----------|-----------------------------------------------------------------------------------------------------------------------------------|
| 16371     | I saw the murder happen, and I recognized the killer from my gym when I was working out last week on January the 9th.           |

Annabel, témoigne avoir vu le meurtrier le 9 Janvier 2018, soit le 20180109, à la salle de gym.

### A la recherche du meurtrier

Je regarde alors sur les postes Facebook, appelés Facebook events, si il n'y aurait pas des indices.

```SQL
   SELECT * FROM facebook_event_checkin
      ...> WHERE date = '20180109'
      ...> ;
   ```

Enormément de postes en ressortent, quelques pistes vaguement intéressant, mais rien de concrets. 

Dans le doute je teste quand même certaines pistes pour être sur.

```SQL 
   SELECT * FROM facebook_event_checkin
      ...> WHERE person_id = '40704'                         
      ...> ;
   ```

| person_id    | event_id | event_name                                                                 | date     |
|-------|-----------|-------------------------------------------------------------------------|----------|
| 40704 | 9177      | Avoid reality at all costs.                                            | 20180109 |
| 40704 | 5810      | Dealing with failure is easy: Work hard to improve. Success is also    | 20180312 |

Le poste `"Avoid reality at all"` semblait suspect, j'ai donc regardé si la personne n'avait pas posté autres choses. Finalement, rien de concluant.

```SQL
   SELECT * FROM facebook_event_checkin
      ...> WHERE person_id = '77106' 
      ...> ;
   ```

| person_id    | event_id | event_name                                                                 | date     |
|-------|-----------|-------------------------------------------------------------------------|----------|
| 77106 | 6656      | The mouse dissolved                                                    | 20170715 |
| 77106 | 7459      | poor, to sleep under the bridges, to beg in the streets, and to steal  | 20180109 |

De même pour le poste `"poor, to sleep under the bridges, to beg in the streets, and to steal"`, mais toujours rien de concluant.

J'ai enfin vu que dans la table `"get_fit_now_check_in"`, il y avait la date des checks_in de disponible.

J'ai donc cherché qui était présent à la salle, le 9 Janvier 2018.

```SQL
   SELECT * FROM get_fit_now_check_in  
      ...> WHERE check_in_date = '20180109';
   ```
| membership_id | check_in_date     | check_in_time | check_out_time |
|---------------|----------|---------------|-----------------|
| X0643        | 20180109 | 957           | 1164            |
| UK1F2        | 20180109 | 344           | 518             |
| XTE42        | 20180109 | 486           | 1124            |
| 1AE2H        | 20180109 | 461           | 944             |
| 6LSTG        | 20180109 | 399           | 515             |
| 7MWHJ        | 20180109 | 273           | 885             |
| GE5Q8        | 20180109 | 367           | 959             |
| 48Z7A        | 20180109 | 1600          | 1730            |
| 48Z55        | 20180109 | 1530          | 1700            |
| 90081        | 20180109 | 1600          | 1700            |


Il y eu beaucoup de personnes. Je cherche donc quand est-ce qu'Annabel est arrivé pour pouvoir comparer ça aux autres personnes de la salle.

```SQL
   SELECT * FROM get_fit_now_check_in
      ...> WHERE membership_id = '90081';
   ```

| membership_id | date     | check_in_time | check_out_time |
|---------------|----------|---------------|----------------|
| 90081         | 20180109 | 1600          | 1700           |


Je compare donc son heure d'arrivé et de sortie d'Annabel, et je trouve 2 suspects.

48Z7A|20180109|`1600`|`1730`  1er suspect

48Z55|20180109|`1530`|`1700`  2eme suspect

90081|20180109|`1600`|`1700`  Annabel

### Recherche sur le 1er suspect

```SQL
      SELECT * FROM get_fit_now_member
         ...> WHERE id = '48Z7A';
   ```

| id | person_id | name          | membership_start_date | membership_status |
|---------------|-----------|---------------|------------|-------------------|
| 48Z7A         | 28819     | Joe Germuska  | 20160305   | gol


Le 1er suspect s'appelle donc Joe Germuska.

```SQL
   SELECT * FROM person
      ...> WHERE name = 'Joe Germuska'  
      ...> ;
   ```

| person_id | name          | license_id | address_number | street_name | ssn       |
|-----------|---------------|------------|----------------|-------------|-----------|
| 28819     | Joe Germuska  | 173289     | 111            | Fisk Rd     | 138909730 |

Cela me permets d'avoir les infos de Joe.

Je cherche alors dans les interviews si il a parlé.

```SQL
   SELECT * FROM interview     
      ...> WHERE person_id = '28819';
   ```

Rien n'en ressort. Surement pas d'alibi ou alors pas d'interviews.

Je passe au 2eme suspect

### Recherche sur le 2eme suspect

```SQL
   SELECT * FROM get_fit_now_member
      ...> WHERE id = '48Z55'; 
   ```

| id | person_id | name           | membership_start_date | membership_status |
|---------------|-----------|----------------|------------|-------------------|
| 48Z55         | 67318     | Jeremy Bowers  | 20160101   | gold

Le 2eme suspect s'appelle donc Jeremy.

Je cherche alors des infos sur lui.

```SQl
   SELECT * FROM person            
      ...> WHERE name = 'Jeremy Bowers'
      ...> ;
   ```
| id | name            | license_id | address_number | address_street_name               | ssn       |
|-----------|-----------------|------------|----------------|---------------------------|-----------|
| 67318     | Jeremy Bowers  | 423327     | 530            | Washington Pl, Apt 3A     | 871539279 |

```SQL
   SELECT * FROM interview
      ...> WHERE person_id = '67318';
   ```
| person_id | statement |
|-----------|-----------|
| 67318 | I was hired by a woman with a lot of money. I don't know her name but I know she's around 5'5" (65") or 5'7" (67"). She has red hair and she drives a Tesla Model S. I know that she attended the SQL Symphony Concert 3 times in December 2017. |

Jeremy a parlé, il est le meurtrier, embauché par une femme.

Avant de chercher la femme, je cherche le 1er temoins, en espérant avoir plus d'infos.

### A la recherche du 1er témoin

```SQL
   SELECT * FROM person       
      ...> WHERE address_street_name = 'Northwestern Dr';
   ```
La commande me ressort toutes les peronnes de la rue. Il y en a beaucoup donc flemme de tout mettre.

Mais de toute façon le résultat est pas très concluant. Il fallait que je trie par ordre croissant. Ce que je vais faire.

```SQL
   SELECT * FROM person
      ...> WHERE address_street_name = 'Northwestern Dr' 
      ...> ORDER BY address_number;
   ```
`14887|Morty Schapiro|118009|4919|Northwestern Dr|111564949`

Morty est le dernier à ressortir de la liste des habitants.

Morty est censé le 1er témoin, car il est le dernier habitant de la rue.

### Retour sur la femme qui a engagé Jeremy

Je sais qu'elle roule en Tesla model S. Je tente :

```SQL
   SELECT * FROM drivers_license
      ...> WHERE car_make = 'Tesla' AND car_model = 'S';
   ```
Gros flop. La commande est ratée.

Je re-tente :

```SQL
   SELECT * FROM drivers_license
      ...> WHERE car_make = 'Tesla' AND car_model = 'Model S';
   ```

| id | age | height | eye_color | hair_color | gender | plate_number | car_make | car_model |
|-----------|-----|--------|-----------|------------|--------|--------------|----------|-----------|
| 202298    | 68  | 66     | green     | red        | female | 500123       | Tesla    | Model S   |
| 291182    | 65  | 66     | blue      | red        | female | 08CM64       | Tesla    | Model S   |
| 467669    | 70  | 65     | green     | white      | male   | W528W7       | Tesla    | Model S   |
| 638311    | 72  | 63     | amber     | white      | male   | 0M846T       | Tesla    | Model S   |
| 682231    | 51  | 80     | green     | grey       | female | 3Z0M62       | Tesla    | Model S   |
| 736081    | 79  | 69     | brown     | red        | male   | GCAQ6Y       | Tesla    | Model S   |
| 918773    | 48  | 65     | black     | red        | female | 917UU3       | Tesla    | Model S   |

Et cette fois ci ça marche. 

Donc, on sait que la femme fait 5'5" (65") ou 5'7" (67"), et quelle est rousse.

Il y a alors 3 suspects potentiels.

   `202298|68|66|green|red|female|500123|Tesla|Model S`  1er suspect
   `291182|65|66|blue|red|female|08CM64|Tesla|Model S`   2eme suspect
   `918773|48|65|black|red|female|917UU3|Tesla|Model S`  3eme suspect mais pas sur, sa taille différe de la description.

 ### Recherche du noms des 3 suspectes

```SQL
   SELECT * FROM person      
      ...> WHERE license_id = '202298';
   ```

   | person_id | name               | license_id | address_number | street_name | ssn       |
|-----------|--------------------|------------|----------------|-------------|-----------|
| 99716     | Miranda Priestly   | 202298     | 1883           | Golden Ave  | 987756388 |

La 1er suspecte est Miranda.

```SQL
   SELECT * FROM person
      ...> WHERE license_id = '291182';
   ```

| person_id | name           | license_id | address_number | street_name | ssn       |
|-----------|----------------|------------|----------------|-------------|-----------|
| 90700     | Regina George  | 291182     | 332            | Maple Ave   | 337169072 |

2eme suspecte = Regina

```SQL
   SELECT * FROM person       
      ...> WHERE license_id = '918773';
   ```

| person_id | name      | license_id | address_number | street_name  | ssn       |
|-----------|-----------|------------|----------------|--------------|-----------|
| 78881     | Red Korb  | 918773     | 107            | Camerata Dr  | 961388910 |

3eme = Red

### Analyse des 3 suspectes

Je commence avec la 2eme suspecte , puis la 3eme. Je sais que la 1er est coupable, c'est donc plus simple, de l'a laissé en dernière.

```SQL
   SELECT * FROM interview
      ...> WHERE person_id = '90700';
   ```
Regina n'a pas d'alibi ou d'interview, donc rien d'interressant.

`90700	Regina George	291182	332	Maple Ave	337169072`


Je regarde alors si ca à parlé d'elle dans des interviews.

```SQL
   SELECT * FROM interview
      ...> WHERE transcript LIKE 'Regina%';  

   SELECT * FROM interview
      ...> WHERE transcript LIKE 'George%';
   ```

Personne n'a parlé de Regina dans les interviews, surement qu'elle n'est pas liée au meurtre.


Passons donc à Red.

```SQL
SELECT * FROM interview      
   ...> WHERE person_id = '78881';
   ```

Tout comme Regina, Red n'a pas d'interview ou d'alibi.

`78881	Red Korb	918773	107	Camerata Dr	961388910`

J'essaye donc de voir si ça parle d'elle, même procédure que pour Regina.

```SQL
   SELECT * FROM interview
      ...> WHERE transcript LIKE 'Red%';    
   ```
| person_id | transcript                                                                 |
|-----------|---------------------------------------------------------------------------|
| 34498     | RED rose-tree, and we put a white one in by mistake; and if the Queen    |

```SQL
   SELECT * FROM interview       
      ...> WHERE transcript LIKE 'Korb%'; 
   ```

Le mot Red ressort, mais je suis certains qu'il ne s'agit pas de notre suspect. Red est donc dans le même cas que Regina.


### Dernière suspect : Miranda

```SQL
   SELECT * FROM interview
      ...> WHERE person_id = '99716';
   ```

Tout comme les 2 autres, pas d'alibi, ou d'interview.

`99716	Miranda Priestly	202298	1883	Golden Ave	987756388`

Même procédure, je regarde si ça a parlé d'elle.


```SQL
   SELECT * FROM interview      
      ...> WHERE transcript LIKE 'Miranda%';

   SELECT * FROM interview
      ...> WHERE transcript LIKE 'Priestly%';
   ```

Toujours rien. J'ai aucune informations, sur les 3 suspectes, et le seul indice qui me permettrait d'identifier la coupable parmis les 3, est qu'elle s'est rendu 3 fois aux SQL Symphony Concert.

Je tente alors d'aller voir les postes Facebook pour trouver un indice.

Je rentre alors l'ID de Miranda dans la table, pour voir ses potentiels postes.

```SQL
   SELECT * FROM facebook_event_checkin
      ...> WHERE person_id = '99716';
   ```

| person_id | event_id | event_name              | date     |
|-----------|----------|-------------------------|----------|
| 99716     | 1143     | SQL Symphony Concert    | 20171206 |
| 99716     | 1143     | SQL Symphony Concert    | 20171212 |
| 99716     | 1143     | SQL Symphony Concert    | 20171229 |

Miranda c'est rendu 3 fois aux fameux SQL Symphony Concert. Elle est donc la coupable, celle ayant embauchée Jeremy.

Les coupables sont donc : `Jeremy Bowers` | `Miranda Priestly`
                        