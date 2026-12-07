---
layout: base.njk
title: "Exercice 2 : Partie II - Analyses temporelles, conditionnelles et sous-requêtes"
intitule: "TP 6 — Révision & Entraînement Autonome (CineData)"
base: "CineData.sqlite"
tpNum: 6
exerciceNum: 2
titre: "Exercice 2 : Partie II - Analyses temporelles, conditionnelles et sous-requêtes"
permalink: "/tp6/exercice2/"
tags: tp
show_load_db: false
show_save_db: false
---

# Exercice 2 : Partie II - Analyses temporelles, conditionnelles et sous-requêtes

## Questions (9 questions)

**1. Avis de jeunes spectateurs sur les films d'Horreur en 2025**

En 2025, combien d'avis concernent des films du genre Horreur vus par des cinéphiles qui avaient strictement moins de 25 ans le jour de leur séance ? Affichez la ville (`ville`) et ce décompte sous l'alias `NbAvisJeunes` pour chaque ville concernée, en excluant les cinéphiles dont la date de naissance est manquante.

<!-- expected-query: Q1
SELECT C.ville, COUNT(*) AS NbAvisJeunes FROM AVIS A JOIN CINEPHILES C ON A.id_cinephile = C.id_cinephile JOIN FILMS F ON A.id_film = F.id_film JOIN FILM_GENRES FG ON F.id_film = FG.id_film JOIN GENRES G ON FG.id_genre = G.id_genre WHERE G.nom_genre = 'Horreur' AND YEAR(A.date_seance) = 2025 AND C.date_naissance IS NOT NULL AND TIMESTAMPDIFF(YEAR, C.date_naissance, A.date_seance) < 25 GROUP BY C.ville;
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT C.ville, COUNT(*) AS NbAvisJeunes
FROM AVIS A
JOIN CINEPHILES C ON A.id_cinephile = C.id_cinephile
JOIN FILMS F ON A.id_film = F.id_film
JOIN FILM_GENRES FG ON F.id_film = FG.id_film
JOIN GENRES G ON FG.id_genre = G.id_genre
WHERE G.nom_genre = 'Horreur'
  AND YEAR(A.date_seance) = 2025
  AND C.date_naissance IS NOT NULL
  AND TIMESTAMPDIFF(YEAR, C.date_naissance, A.date_seance) < 25
GROUP BY C.ville;
```

*💡 Remarque : TIMESTAMPDIFF(YEAR, date_naissance, date_seance) calcule l'âge exact révolu à la date de la séance.*
</details>


**2. Comparer les recettes des films anglophones et non-anglophones par genre en 2025**

Pour l'année 2025, comparez pour chaque genre le cumul des recettes mondiales des films de langue originale anglaise (`'en'`) et celui des films d'une autre langue originale. Affichez sur une même ligne pour chaque genre : le libellé du genre (`nom_genre`), ces deux cumuls en millions de dollars arrondis à 2 décimales sous les alias `RecettesAnglophonesM` et `RecettesAutresM`, et la part en pourcentage des films non-anglophones dans le total des recettes du genre (arrondie à 2 décimales) sous l'alias `PartAutresPct`.

<!-- expected-query: Q2
SELECT G.nom_genre, ROUND(SUM(CASE WHEN F.langue_originale = 'en' THEN F.recettes ELSE 0 END) / 1000000.0, 2) AS RecettesAnglophonesM, ROUND(SUM(CASE WHEN F.langue_originale <> 'en' THEN F.recettes ELSE 0 END) / 1000000.0, 2) AS RecettesAutresM, ROUND(100.0 * SUM(CASE WHEN F.langue_originale <> 'en' THEN F.recettes ELSE 0 END) / SUM(F.recettes), 2) AS PartAutresPct FROM GENRES G JOIN FILM_GENRES FG ON G.id_genre = FG.id_genre JOIN FILMS F ON FG.id_film = F.id_film WHERE YEAR(F.date_sortie) = 2025 GROUP BY G.id_genre, G.nom_genre;
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT G.nom_genre,
       ROUND(SUM(CASE WHEN F.langue_originale = 'en' THEN F.recettes ELSE 0 END) / 1000000.0, 2) AS RecettesAnglophonesM,
       ROUND(SUM(CASE WHEN F.langue_originale <> 'en' THEN F.recettes ELSE 0 END) / 1000000.0, 2) AS RecettesAutresM,
       ROUND(100.0 * SUM(CASE WHEN F.langue_originale <> 'en' THEN F.recettes ELSE 0 END) / SUM(F.recettes), 2) AS PartAutresPct
FROM GENRES G
JOIN FILM_GENRES FG ON G.id_genre = FG.id_genre
JOIN FILMS F ON FG.id_film = F.id_film
WHERE YEAR(F.date_sortie) = 2025
GROUP BY G.id_genre, G.nom_genre;
```
</details>


**3. Taux de marge moyen par genre en 2025**

Pour les films sortis en 2025 dont les recettes sont strictement positives, calculez le taux de marge moyen en pourcentage (moyenne simple par film, arrondie à 2 décimales) pour chaque genre. Le taux de marge d'un film est égal à (recettes - budget) / recettes, exprimé en pourcentage. Affichez le libellé du genre (`nom_genre`) et ce taux moyen sous l'alias `TauxMargeMoyenPct`.

<!-- expected-query: Q3
SELECT G.nom_genre, ROUND(100.0 * AVG(1.0 * (F.recettes - F.budget) / F.recettes), 2) AS TauxMargeMoyenPct FROM GENRES G JOIN FILM_GENRES FG ON G.id_genre = FG.id_genre JOIN FILMS F ON FG.id_film = F.id_film WHERE YEAR(F.date_sortie) = 2025 AND F.recettes > 0 GROUP BY G.id_genre, G.nom_genre;
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT G.nom_genre,
       ROUND(100.0 * AVG(1.0 * (F.recettes - F.budget) / F.recettes), 2) AS TauxMargeMoyenPct
FROM GENRES G
JOIN FILM_GENRES FG ON G.id_genre = FG.id_genre
JOIN FILMS F ON FG.id_film = F.id_film
WHERE YEAR(F.date_sortie) = 2025
  AND F.recettes > 0
GROUP BY G.id_genre, G.nom_genre;
```
</details>


**4. Paires de cinéphiles de Montpellier partageant la même situation de parrainage**

Listez toutes les paires distinctes de cinéphiles habitant à Montpellier qui ont le même parrain, y compris les paires dont aucun des deux membres n'a de parrain. Affichez le pseudo du premier cinéphile sous l'alias `Cinephile1`, celui du second sous l'alias `Cinephile2`, leur ville (`ville`) et l'identifiant du parrain commun (`id_parrain`, ou `NULL` s'ils n'en ont pas), sans doublon symétrique.

<!-- expected-query: Q4
SELECT C1.pseudo AS Cinephile1, C2.pseudo AS Cinephile2, C1.ville, C1.id_parrain FROM CINEPHILES C1 JOIN CINEPHILES C2 ON C1.ville = C2.ville AND C1.id_cinephile < C2.id_cinephile AND (C1.id_parrain = C2.id_parrain OR (C1.id_parrain IS NULL AND C2.id_parrain IS NULL)) WHERE C1.ville = 'Montpellier';
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT C1.pseudo AS Cinephile1, C2.pseudo AS Cinephile2, C1.ville, C1.id_parrain
FROM CINEPHILES C1
JOIN CINEPHILES C2
  ON C1.ville = C2.ville
 AND C1.id_cinephile < C2.id_cinephile
 AND (C1.id_parrain = C2.id_parrain OR (C1.id_parrain IS NULL AND C2.id_parrain IS NULL))
WHERE C1.ville = 'Montpellier';
```

*💡 Remarque : En SQL, NULL = NULL ne vaut jamais vrai ; il faut donc traiter explicitement le cas (C1.id_parrain IS NULL AND C2.id_parrain IS NULL).*
</details>


**5. Films de 2025 dépassant la note moyenne de leur langue originale**

En une seule requête (sans saisir de valeur calculée à la main), listez les films sortis en 2025 dont la note TMDB est strictement supérieure à la note TMDB moyenne des films sortis en 2025 dans la même langue originale. Affichez le titre (`titre`), la langue originale (`langue_originale`) et la note TMDB (`note_tmdb`).

<!-- expected-query: Q5
SELECT F.titre, F.langue_originale, F.note_tmdb FROM FILMS F WHERE YEAR(F.date_sortie) = 2025 AND F.note_tmdb > (SELECT AVG(F2.note_tmdb) FROM FILMS F2 WHERE F2.langue_originale = F.langue_originale AND YEAR(F2.date_sortie) = 2025);
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT F.titre, F.langue_originale, F.note_tmdb
FROM FILMS F
WHERE YEAR(F.date_sortie) = 2025
  AND F.note_tmdb > (
      SELECT AVG(F2.note_tmdb)
      FROM FILMS F2
      WHERE F2.langue_originale = F.langue_originale
        AND YEAR(F2.date_sortie) = 2025
  );
```

*💡 Remarque : La sous-requête corrélée recalcule la moyenne de 2025 pour la langue originale de chaque film examiné.*
</details>


**6. Films de 2025 dépassant les recettes moyennes de leur propre genre**

En une seule requête (sans saisir de valeur calculée à la main), listez les films sortis en 2025 dont les recettes mondiales sont strictement supérieures aux recettes moyennes des films sortis en 2025 dans leur propre genre. Affichez le titre du film (`titre`), le libellé du genre (`nom_genre`) et les recettes (`recettes`).

<!-- expected-query: Q6
SELECT F.titre, G.nom_genre, F.recettes FROM FILMS F JOIN FILM_GENRES FG ON F.id_film = FG.id_film JOIN GENRES G ON FG.id_genre = G.id_genre WHERE YEAR(F.date_sortie) = 2025 AND F.recettes > (SELECT AVG(F2.recettes) FROM FILMS F2 JOIN FILM_GENRES FG2 ON F2.id_film = FG2.id_film WHERE FG2.id_genre = FG.id_genre AND YEAR(F2.date_sortie) = 2025);
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT F.titre, G.nom_genre, F.recettes
FROM FILMS F
JOIN FILM_GENRES FG ON F.id_film = FG.id_film
JOIN GENRES G ON FG.id_genre = G.id_genre
WHERE YEAR(F.date_sortie) = 2025
  AND F.recettes > (
      SELECT AVG(F2.recettes)
      FROM FILMS F2
      JOIN FILM_GENRES FG2 ON F2.id_film = FG2.id_film
      WHERE FG2.id_genre = FG.id_genre
        AND YEAR(F2.date_sortie) = 2025
  );
```

*💡 Remarque : La sous-requête corrélée relie FG2.id_genre à FG.id_genre pour calculer dynamiquement la moyenne de chaque genre.*
</details>


**7. Part des séances en salle de cinéma par genre en 2025**

Pour l'année 2025, comparez pour chaque genre le nombre d'avis concernant un visionnage en salle de cinéma et le nombre d'avis concernant un visionnage en streaming. Affichez sur une même ligne pour chaque genre : son libellé (`nom_genre`), le nombre d'avis en salle sous l'alias `AvisCinema`, le nombre d'avis en streaming sous l'alias `AvisStreaming`, et la part en pourcentage des séances en salle (arrondie à 2 décimales) sous l'alias `PartCinemaPct`.

<!-- expected-query: Q7
SELECT G.nom_genre, SUM(CASE WHEN A.vu_au_cinema = 1 THEN 1 ELSE 0 END) AS AvisCinema, SUM(CASE WHEN A.vu_au_cinema = 0 THEN 1 ELSE 0 END) AS AvisStreaming, ROUND(100.0 * SUM(CASE WHEN A.vu_au_cinema = 1 THEN 1 ELSE 0 END) / COUNT(*), 2) AS PartCinemaPct FROM GENRES G JOIN FILM_GENRES FG ON G.id_genre = FG.id_genre JOIN FILMS F ON FG.id_film = F.id_film JOIN AVIS A ON F.id_film = A.id_film WHERE YEAR(A.date_seance) = 2025 GROUP BY G.id_genre, G.nom_genre;
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT G.nom_genre,
       SUM(CASE WHEN A.vu_au_cinema = 1 THEN 1 ELSE 0 END) AS AvisCinema,
       SUM(CASE WHEN A.vu_au_cinema = 0 THEN 1 ELSE 0 END) AS AvisStreaming,
       ROUND(100.0 * SUM(CASE WHEN A.vu_au_cinema = 1 THEN 1 ELSE 0 END) / COUNT(*), 2) AS PartCinemaPct
FROM GENRES G
JOIN FILM_GENRES FG ON G.id_genre = FG.id_genre
JOIN FILMS F ON FG.id_film = F.id_film
JOIN AVIS A ON F.id_film = A.id_film
WHERE YEAR(A.date_seance) = 2025
GROUP BY G.id_genre, G.nom_genre;
```
</details>


**8. Dénombrer les acteurs distincts mobilisés par genre**

Pour chaque genre, affichez son libellé (`nom_genre`) ainsi que le nombre d'acteurs distincts ayant figuré dans au moins un film de ce genre sous l'alias `NbActeurs` (en incluant les genres sans acteur avec la valeur 0).

<!-- expected-query: Q8
SELECT G.nom_genre, COUNT(DISTINCT C.id_personne) AS NbActeurs FROM GENRES G LEFT JOIN FILM_GENRES FG ON G.id_genre = FG.id_genre LEFT JOIN CASTINGS C ON FG.id_film = C.id_film AND C.metier = 'Acteur' GROUP BY G.id_genre, G.nom_genre;
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT G.nom_genre, COUNT(DISTINCT C.id_personne) AS NbActeurs
FROM GENRES G
LEFT JOIN FILM_GENRES FG ON G.id_genre = FG.id_genre
LEFT JOIN CASTINGS C ON FG.id_film = C.id_film AND C.metier = 'Acteur'
GROUP BY G.id_genre, G.nom_genre;
```
</details>


**9. Classifier les films selon leur bilan économique**

Pour les films dont le budget est strictement positif, affichez le titre (`titre`), le budget, les recettes et une colonne sous l'alias `BilanFinancier` affichant 'Méga Succès' si les recettes dépassent le triple du budget, 'Rentable' si les recettes couvrent au moins le budget, et 'Déficitaire' dans le cas contraire.

<!-- expected-query: Q9
SELECT titre, budget, recettes, CASE WHEN recettes >= 3 * budget THEN 'Méga Succès' WHEN recettes >= budget THEN 'Rentable' ELSE 'Déficitaire' END AS BilanFinancier FROM FILMS WHERE budget > 0;
-->

<details>
<summary>💡 Solution</summary>

```sql
SELECT titre, budget, recettes, CASE WHEN recettes >= 3 * budget THEN 'Méga Succès' WHEN recettes >= budget THEN 'Rentable' ELSE 'Déficitaire' END AS BilanFinancier
FROM FILMS
WHERE budget > 0;
```
</details>
