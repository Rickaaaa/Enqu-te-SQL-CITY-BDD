# Rapport de TP : SQL Murder Mystery

**Auteur :** Belleguie Mathieu

**Date :** 17 Février 2026

**Sujet :** Résolution de l'enquête policière

---

## 1. Installation et Configuration de l'environnement

### 1.1 Installation du moteur de base de donné (SQLite)

Pour réaliser ce TP, j'ai commencé par télécharger les outils **SQLite (version Windows x64)**.

Jai effectué les manipulation suivante pour préparer un environnement propre :

1. J'ai extrai le contenu de l’archive téléchargée
2. J'ai crér le dossier `C:\sqlite` à la racine
3. J'ai placer l'exécutable `sqlite3.exe` dans ce dossier

---

### 1.2 Récupération des donné du TP

Je me suis rendu sur le dépôt GitHub du cours (`RDFormations/sqlBDD`) afin de récupérer le fichier de base de données :

`sql-murder-mystery.db`

Je l'ai placé dans le même dossier (`C:\sqlite\`) pour simplifier la connexion.

---

## 2. Conexion et Préparation de l'interface

### 2.1 Lancement de la base

J'ai fait la commande suivante pour lancer la base de donnée :

```bash
sqlite3.exe sql-murder-mystery.db
```

---

### 2.2 Configuration de l'affichage

Ensuite j'ai vu qu'il était bien de faire les commande suivante pour que les résultat soit lisible plutôt que en texte brut séparé par des barre :

```sql
.headers on
.mode column
```

De ce que j'ai capter, ces options permettent d’obtenir un affichage tabulaire lisible.


---

## 3. Début de l'enquête : La scène du crime

### 3.1 Recherche du rapport de police

**Note personnelle :** J’ai commencé par afficher toute la table avec `SELECT *`, mais je me suis rendu compte qu’il y avai trop de donné. J’ai donc filtré avec la date, la ville et le type de crime.


**Raisonnement :** Je sais que le crime a eu lieu le 15 janvier 2018 à SQL City.Du  coup j’ai filtré ces critère pour éviter de parcourir toute la table.


```sql
SELECT *
FROM crime_scene_report
WHERE date = 20180115
  AND city = 'SQL City'
  AND type = 'murder';
```
**Résultat obtenu :**

| date     | type   | description                                                                                                                                                                               | city     |
| -------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| 20180115 | murder | Security footage shows that there were 2 witnesses. The first witness lives at the last house on "Northwestern Dr". The second witness, named Annabel, lives somewhere on "Franklin Ave". | SQL City |

---

### 3.2 Analyse des indice

Le rapport me donne deux pistes :

* Un témoin vivant à la dernière maison sur **Northwestern Dr**
* Une personne nommée **Annabel** vivant sur **Franklin Ave**

---

## 4. Recherche des témoin

### 4.1 Analyse de la structure des donné

Avant de lancer des recherche, j'ai vérifié coment sont stocké les adresse dans la table `person` pour ne pas faire d'erreur de syntaxe.


```sql
.schema person
```
**Résultat obtenu :**

```sql
CREATE TABLE person (
  id integer PRIMARY KEY,
  name text,
  license_id integer,
  address_number integer,
  address_street_name text,
  ssn integer
);
```

**Observation :** Je note que le numéro de rue est séparé (address_number) du nom de la rue (address_street_name).

---

### 4.2 Investigation : témoin de Northwestern Dr

**Exploration :** Pour trouver la "dernière maison", j'ai d'abor voulu voir à quoi ressemblait les numéros dans cette rue. J'ai affiché une liste de résident pour comprendre la logique.

```sql
SELECT *
FROM person
WHERE address_street_name = 'Northwestern Dr'
LIMIT 5;
```
**Résultat Obtenu :**

| id    | name           | license_id | address_number | address_street_name | ssn       |
| ----- | -------------- | ---------- | -------------- | ------------------- | --------- |
| 10010 | Muoi Cary      | 385336     | 741            | Northwestern Dr     | 828638512 |
| 12711 | Norman Apolito | 667757     | 599            | Northwestern Dr     | 778264744 |
| 14887 | Morty Schapiro | 118009     | 4919           | Northwestern Dr     | 111564949 |
| 15171 | Weldon Penso   | 336999     | 311            | Northwestern Dr     | 131379495 |
| 17729 | Lasonya Wildey | 439686     | 3824           | Northwestern Dr     | 917817122 |

**Analyse :** Les numéros sont donc désordonné. La "dernière maison" corespond logiquement au numéro le plus élevé. Je dois donc trier par ordre décroisant (DESC) et prendre le premier.

**Note personnelle :** J’ai d’abor fait une requete simple sans tri, mais je me suis rendu compte que je ne pouvai pas identifier la dernière maison comme ça. J’ai ajouté un `ORDER BY address_number DESC`.


#### Ciblage final

```sql
SELECT *
FROM person
WHERE address_street_name = 'Northwestern Dr'
ORDER BY address_number DESC
LIMIT 1;
```
**Résultat Obtenu :**

| id    | name           | license_id | address_number | address_street_name | ssn       |
| ----- | -------------- | ---------- | -------------- | ------------------- | --------- |
| 14887 | Morty Schapiro | 118009     | 4919           | Northwestern Dr     | 111564949 |

---

### 4.3 Investigation : témoin Annabel

**Note personnelle :** J’ai comencé par cherché avec une égalité simple sur le nom (`name = 'Annabel'`), mais je me suis rendu compte que cela ne retournai aucun résultat. J’ai compris que je devais utilise `LIKE` avec `%Annabel%` pour prendre en compte le nom complet.

Je cherche une "Annabel" sur "Franklin Ave". J'utilise LIKE pour le nom au cas ou elle aurai un nom de famille composé :

```sql
SELECT *
FROM person
WHERE address_street_name = 'Franklin Ave'
  AND name LIKE '%Annabel%';
```
**Résultat Obtenu :**

| id    | name           | license_id | address_number | address_street_name | ssn       |
| ----- | -------------- | ---------- | -------------- | ------------------- | --------- |
| 16371 | Annabel Miller | 490173     | 4919           | Franklin Ave        | 318771143 |

---

## 5. Interrogatoire des témoin

### 5.1 Structure de la table interview

```sql
.schema interview
```

```sql
CREATE TABLE interview (
  person_id integer,
  transcript text
);
```

---

### 5.2 Témoignage de Morty Schapiro

```sql
SELECT person_id, transcript
FROM interview
WHERE person_id = 14887;
```
**Résultat Obtenu :**

| person_id | transcript                                                                                                                                                                                                                      |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 14887     | I heard a gunshot and then saw a man run out. He had a "Get Fit Now Gym" bag. The membership number on the bag started with "48Z". Only gold members have those bags. The man got into a car with a plate that included "H42W". |

**Indice que j'a retenu :**

* Sac Get Fit Now Gym
* Abonnement Gold
* Numéro commençant par 48Z
* Plaque contenant H42W

---

### 5.3 Témoignage d’Annabel Miller

```sql
SELECT person_id, transcript
FROM interview
WHERE person_id = 16371;
```
**Résulta Obtenu :**

| person_id | transcript                                                                                                            |
| --------- | --------------------------------------------------------------------------------------------------------------------- |
| 16371     | I saw the murder happen, and I recognized the killer from my gym when I was working out last week on January the 9th. |

---

## 6. Traque du suspect

### 6.1 Piste Gym

J'ai commencé par chercher dans la base de données du club de sport (get_fit_now_member) en utilisant les indices de Morty (Gold + 48Z).

```sql
SELECT person.name, get_fit_now_member.id, get_fit_now_member.membership_status
FROM get_fit_now_member
JOIN person ON get_fit_now_member.person_id = person.id
WHERE get_fit_now_member.id LIKE '48Z%'
  AND membership_status = 'gold';
```

**Résultat Obtenu :**

| name          | id    | membership_status |
| ------------- | ----- | ----------------- |
| Jeremy Bowers | 48Z55 | gold              |
| Joe Germuska  | 48Z7A | gold              |

Problème : J'ai deux suspect potentiel (Jeremy et Joe). Je ne peux pas conclure tout de suite. Il faut départager ces deux homme avec l'indice de la voiture.

---

### 6.2 Investigation : Plaque d'immatriculation

Démarche d'enquête : Avant de lier les suspects aux voitures, j'ai voulu voir combien de voitures contenaient "H42W" dans leur plaque pour évaluer la pertinence de cet indice.

**Note personnelle :** J’ai hésité à croiser imédiatement avec les suspect, mais j’ai préféré vérifié d’abor combien de plaque corespondaient à l’indice. Ça m’a permi de mieu comprendre la porté du filtre avant de continuer.


```sql
SELECT *
FROM drivers_license
WHERE plate_number LIKE '%H42W%';
```

**Résultat Obtenu :**

| id     | age | height | eye_color | hair_color | gender | plate_number | car_make  | car_model |
| ------ | --- | ------ | --------- | ---------- | ------ | ------------ | --------- | --------- |
| 183779 | 21  | 65     | blue      | blonde     | female | 1H42W1       | Toyota    | Prius     |
| 423327 | 30  | 70     | brown     | brown      | male   | 0H42W2       | Chevrolet | Spark LS  |
| 664760 | 54  | 71     | black     | black      | male   | 4H42WR       | Nissan    | Altima    |


**Analyse :** Il y a 3 voitures possible. Je dois maintenant croiser ces plaques avec mes 2 suspect de la sale de sport.

**Note personnelle :** J’ai commencé par vérifier un suspect à la fois, mais je me suis rendu compte que je pouvais vérifier les deux en une seule requête avec `OR`.

---

### 6.3 Confrontation finale

Je dois vérifier lequel de ces deux suspect possède un voiture dont la plaque contient "H42W". Je fais une jointure avec drivers_license.

```sql
SELECT person.name, drivers_license.plate_number
FROM person
JOIN drivers_license ON person.license_id = drivers_license.id
WHERE (person.name = 'Jeremy Bowers' OR person.name = 'Joe Germuska')
AND drivers_license.plate_number LIKE '%H42W%';
```
**Résultat Obtenu :**

| name          | plate_number |
| ------------- | ------------ |
| Jeremy Bowers | 0H42W2       |

**Conclusion de l'étape :** Joe Germuska est éliminé. Le tueur est donc forcémen Jeremy Bowers.

---

## 7. Vérification et rebondissement

Je tent ddonc de valider Jeremy Bowers comme coupable.

```sql
INSERT INTO solution VALUES (1, 'Jeremy Bowers');
SELECT value FROM solution;
```
**Résultat Obtenu :**

| value                                                                                                                                     |
| ----------------------------------------------------------------------------------------------------------------------------------------- |
| Congrats, you found the murderer! But wait, there's more... If you check his interview, you will find the real villain behind this crime. |

Note personnelle : La cosnsole me valide le tueur mais me dit que ce n'est pas fini. Jeremy n'était que le bras d'un maichant. Je dois le trouver ("the real villain").

---

## 8. Traque du cerveau

### 8.1 Interrogatoire

Je récup son ID (trouvé précédemment : 48Z55 lié à l'ID personne 67318) et je lis sa déposition.

```sql
SELECT person_id, transcript
FROM interview
WHERE person_id = 67318;
```
**Résultat Obtenu :**

| person_id | transcript                                                                                                                                                                                                                                       |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 67318     | I was hired by a woman with a lot of money. I don't know her name but I know she's around 5'5" (65") or 5'7" (67"). She has red hair and she drives a Tesla Model S. I know that she attended the SQL Symphony Concert 3 times in December 2017. |

---

### 8.2 Analyse du profil

Jeremy me donne une description très précis. Je cherche :

* Une femme rousse
* Une taille 65–67
* Une voitur Tesla Model S
* Une présence à 3 concerts

---

## 9. Identification du cervo

### 9.1 Structure

Pour vérifier les concert, j'utilise la table Facebook.

**Note personnelle :** J’ai tenté d’écrir la requête direct, mais je me suis rendu compte que je ne connaissai pas les colonnes exactes. J’ai donc vérifié le `.schema`.


```sql
.schema facebook_event_checkin
```

```sql
CREATE TABLE facebook_event_checkin (
  person_id integer,
  event_id integer,
  event_name text,
  date integer
);
```

---

### 9.2 Requête finale

Je dois croiser trois sources d'informations :

- `drivers_license` : pour le phisique (cheveu, taille, genre) et la voiture (Tesla).
- `person` : pour faire le lien entre le permis et les événement.
- `facebook_event_checkin` : pour compter les concerts en décembre 2017.


```sql
SELECT p.name, count(f.event_name) AS nb_concerts
FROM person p
JOIN drivers_license dl ON p.license_id = dl.id
JOIN facebook_event_checkin f ON p.id = f.person_id
WHERE dl.gender = 'female'
  AND dl.hair_color = 'red'
  AND dl.car_make = 'Tesla'
  AND dl.car_model = 'Model S'
  AND dl.height BETWEEN 65 AND 67
  AND f.event_name = 'SQL Symphony Concert'
  AND f.date LIKE '2017-12%'
GROUP BY p.name
HAVING nb_concerts = 3;
```
**Résultat Obtenu :**

| name             | nb_concerts |
| ---------------- | ----------- |
| Miranda Priestly | 3           |

---

## 10. Validation finale

Je test ce dernier nom dans la soltion.

```sql
INSERT INTO solution VALUES (1, 'Miranda Priestly');
SELECT value FROM solution;
```

| value                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------- |
| Congrats, you found the brains behind the murder! Everyone in SQL City hails you as the greatest SQL detective of all time. |

---

### Résultat final

* **L’homme de main :** Jeremy Bowers
* **Le cerveau :** Miranda Priestly

C'est bon, j'ai bien réoslu l'enquête !