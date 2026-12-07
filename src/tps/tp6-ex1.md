---
layout: base.njk
title: "Exercice 1 : Partie I - Filtrage, jointures et agrégats"
intitule: "TP 6 — Révision & Entraînement Autonome (CineData)"
base: "CineData.sqlite"
tpNum: 6
exerciceNum: 1
titre: "Exercice 1 : Partie I - Filtrage, jointures et agrégats"
permalink: "/tp6/exercice1/"
tags: tp
show_load_db: false
show_save_db: false
---

# Exercice 1 : Partie I - Filtrage, jointures et agrégats

## Questions (9 questions)

**1. Cinéphiles de Paris ou Lyon sans parrain avec une adresse en .fr**

Affichez l'identité (nom en majuscules, suivi d'un espace et du prénom, par exemple « DUPONT Jean ») sous l'alias `Identite`, l'adresse `email` et la `ville` des cinéphiles qui remplissent ces trois conditions :
- ils habitent à Paris ou à Lyon ;
- ils n'ont pas de parrain enregistré ;
- leur adresse email se termine par « .fr ».

Triez la liste par nom puis par prénom dans l'ordre alphabétique.

<!-- expected-query: Q1
SELECT CONCAT(UPPER(nom), ' ', prenom) AS Identite, email, ville FROM CINEPHILES WHERE (ville = 'Paris' OR ville = 'Lyon') AND id_parrain IS NULL AND email LIKE '%.fr' ORDER BY nom ASC, prenom ASC;
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT CONCAT(UPPER(nom), ' ', prenom) AS Identite, email, ville
FROM CINEPHILES
WHERE (ville = 'Paris' OR ville = 'Lyon')
  AND id_parrain IS NULL
  AND email LIKE '%.fr'
ORDER BY nom ASC, prenom ASC;
```
</details>


**2. Films francophones ou japonais avec un sous-titre**

Affichez un libellé composé du titre suivi d'un espace et de l'année de sortie entre parenthèses (par exemple « Mon Film (2025) ») sous l'alias `FilmAnnee`, la langue originale (`langue_originale`) et la note TMDB (`note_tmdb`) des films dont la langue originale est le français (`'fr'`) ou le japonais (`'ja'`) et dont le titre contient le caractère deux-points « : ». Triez de la date de sortie la plus récente à la plus ancienne.

<!-- expected-query: Q2
SELECT CONCAT(titre, ' (', YEAR(date_sortie), ')') AS FilmAnnee, langue_originale, note_tmdb FROM FILMS WHERE (langue_originale = 'fr' OR langue_originale = 'ja') AND titre LIKE '%:%' ORDER BY date_sortie DESC;
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT CONCAT(titre, ' (', YEAR(date_sortie), ')') AS FilmAnnee, langue_originale, note_tmdb
FROM FILMS
WHERE (langue_originale = 'fr' OR langue_originale = 'ja')
  AND titre LIKE '%:%'
ORDER BY date_sortie DESC;
```
</details>


**3. Identifier les réalisateurs et leurs films**

Affichez sans doublon le nom (`nom`), le prénom (`prenom`) des cinéastes et le titre du film dirigé sous l'alias `TitreFilm` (`metier = 'Realisateur'`).

<!-- expected-query: Q3
SELECT DISTINCT PERSONNES.nom, PERSONNES.prenom, FILMS.titre AS TitreFilm FROM PERSONNES JOIN CASTINGS ON PERSONNES.id_personne = CASTINGS.id_personne JOIN FILMS ON CASTINGS.id_film = FILMS.id_film WHERE CASTINGS.metier = 'Realisateur';
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT DISTINCT PERSONNES.nom, PERSONNES.prenom, FILMS.titre AS TitreFilm
FROM PERSONNES
JOIN CASTINGS ON PERSONNES.id_personne = CASTINGS.id_personne
JOIN FILMS ON CASTINGS.id_film = FILMS.id_film
WHERE CASTINGS.metier = 'Realisateur';
```
</details>


**4. Cinéphiles ayant très bien noté un film d'Action en salle**

Listez sans doublon le pseudo (`pseudo`) et la ville (`ville`) des cinéphiles qui ont vu en salle de cinéma au moins un film du genre Action et lui ont attribué une note supérieure ou égale à 4.5.

<!-- expected-query: Q4
SELECT DISTINCT C.pseudo, C.ville FROM CINEPHILES C JOIN AVIS A ON C.id_cinephile = A.id_cinephile JOIN FILMS F ON A.id_film = F.id_film JOIN FILM_GENRES FG ON F.id_film = FG.id_film JOIN GENRES G ON FG.id_genre = G.id_genre WHERE G.nom_genre = 'Action' AND A.note_attribuee >= 4.5 AND A.vu_au_cinema = 1;
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT DISTINCT C.pseudo, C.ville
FROM CINEPHILES C
JOIN AVIS A ON C.id_cinephile = A.id_cinephile
JOIN FILMS F ON A.id_film = F.id_film
JOIN FILM_GENRES FG ON F.id_film = FG.id_film
JOIN GENRES G ON FG.id_genre = G.id_genre
WHERE G.nom_genre = 'Action'
  AND A.note_attribuee >= 4.5
  AND A.vu_au_cinema = 1;
```
</details>


**5. Compter le nombre de films par genre**

Pour chaque genre, affichez son intitulé (`nom_genre`) et le nombre total de films associés sous l'alias `NbFilms`. Tous les genres doivent figurer dans le résultat (en affichant 0 pour les genres sans film répertorié).

<!-- expected-query: Q5
SELECT GENRES.nom_genre, COUNT(FILM_GENRES.id_film) AS NbFilms FROM GENRES LEFT JOIN FILM_GENRES ON GENRES.id_genre = FILM_GENRES.id_genre GROUP BY GENRES.id_genre, GENRES.nom_genre;
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT GENRES.nom_genre, COUNT(FILM_GENRES.id_film) AS NbFilms
FROM GENRES
LEFT JOIN FILM_GENRES ON GENRES.id_genre = FILM_GENRES.id_genre
GROUP BY GENRES.id_genre, GENRES.nom_genre;
```
</details>


**6. Nombre d'avis et moyenne des notes par cinéphile**

Pour chaque cinéphile de la communauté, affichez son pseudo (`pseudo`), le nombre total d'avis rédigés sous l'alias `NbAvis` et sa note moyenne attribuée arrondie à 2 décimales sous l'alias `MoyenneNotes`. Les membres qui n'ont jamais rédigé d'avis doivent apparaître avec la valeur 0 pour `NbAvis`.

<!-- expected-query: Q6
SELECT C.pseudo, COUNT(A.id_avis) AS NbAvis, ROUND(AVG(A.note_attribuee), 2) AS MoyenneNotes FROM CINEPHILES C LEFT JOIN AVIS A ON C.id_cinephile = A.id_cinephile GROUP BY C.id_cinephile, C.pseudo;
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT C.pseudo, COUNT(A.id_avis) AS NbAvis, ROUND(AVG(A.note_attribuee), 2) AS MoyenneNotes
FROM CINEPHILES C
LEFT JOIN AVIS A ON C.id_cinephile = A.id_cinephile
GROUP BY C.id_cinephile, C.pseudo;
```
</details>


**7. Afficher les cinéphiles de Lyon avec l'identité de leur parrain**

Affichez tous les cinéphiles qui habitent à Lyon, y compris ceux qui n'ont pas de parrain. Pour chacun, affichez son identité (prénom suivi d'un espace et du nom, par exemple « Jean Dupont ») sous l'alias `Cinephile`, son pseudo (`pseudo`) et l'identité de son parrain sous l'alias `Parrain` (`NULL` si la personne n'a pas de parrain).

<!-- expected-query: Q7
SELECT CONCAT(Filleul.prenom, ' ', Filleul.nom) AS Cinephile, Filleul.pseudo, CONCAT(Parrain.prenom, ' ', Parrain.nom) AS Parrain FROM CINEPHILES Filleul LEFT JOIN CINEPHILES Parrain ON Filleul.id_parrain = Parrain.id_cinephile WHERE Filleul.ville = 'Lyon';
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT CONCAT(Filleul.prenom, ' ', Filleul.nom) AS Cinephile,
       Filleul.pseudo,
       CONCAT(Parrain.prenom, ' ', Parrain.nom) AS Parrain
FROM CINEPHILES Filleul
LEFT JOIN CINEPHILES Parrain ON Filleul.id_parrain = Parrain.id_cinephile
WHERE Filleul.ville = 'Lyon';
```

*💡 Remarque : L'auto-jointure externe LEFT JOIN permet d'afficher tous les cinéphiles, y compris ceux sans parrain (valeur NULL).*
</details>


**8. Genres ayant dépassé 5 milliards de dollars de recettes en 2025**

Pour l'année 2025, listez les genres dont le cumul des recettes mondiales est strictement supérieur à 5 milliards de dollars. Pour chacun, affichez son libellé (`nom_genre`), le nombre de films distincts concernés sous l'alias `NbFilms` et le total des recettes exprimé en millions de dollars arrondi à 2 décimales sous l'alias `RecettesMillions`. Triez du plus grand montant de recettes au plus petit.

<!-- expected-query: Q8
SELECT G.nom_genre, COUNT(DISTINCT F.id_film) AS NbFilms, ROUND(SUM(F.recettes) / 1000000.0, 2) AS RecettesMillions FROM GENRES G JOIN FILM_GENRES FG ON G.id_genre = FG.id_genre JOIN FILMS F ON FG.id_film = F.id_film WHERE YEAR(F.date_sortie) = 2025 GROUP BY G.id_genre, G.nom_genre HAVING SUM(F.recettes) > 5000000000 ORDER BY RecettesMillions DESC;
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT G.nom_genre,
       COUNT(DISTINCT F.id_film) AS NbFilms,
       ROUND(SUM(F.recettes) / 1000000.0, 2) AS RecettesMillions
FROM GENRES G
JOIN FILM_GENRES FG ON G.id_genre = FG.id_genre
JOIN FILMS F ON FG.id_film = F.id_film
WHERE YEAR(F.date_sortie) = 2025
GROUP BY G.id_genre, G.nom_genre
HAVING SUM(F.recettes) > 5000000000
ORDER BY RecettesMillions DESC;
```
</details>


**9. Détecter les films orphelins sans aucun avis enregistré**

Affichez l'identifiant (`id_film`) et le titre (`titre`) des films répertoriés au catalogue qui n'ont fait l'objet d'absolument aucun avis rédigé.

<!-- expected-query: Q9
SELECT FILMS.id_film, FILMS.titre FROM FILMS LEFT JOIN AVIS ON FILMS.id_film = AVIS.id_film WHERE AVIS.id_avis IS NULL;
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT FILMS.id_film, FILMS.titre
FROM FILMS
LEFT JOIN AVIS ON FILMS.id_film = AVIS.id_film
WHERE AVIS.id_avis IS NULL;
```

*💡 Remarque : Le LEFT JOIN associé à WHERE clé IS NULL isole les lignes de la table de gauche sans correspondance à droite.*
</details>
