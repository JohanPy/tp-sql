---
layout: base.njk
title: "Exercice 2 : Partie II - Requêtes intermédiaires"
intitule: "TP 5 — Grand Cas de Synthèse (NetflixStream)"
base: "NetflixStream.sqlite"
tpNum: 5
exerciceNum: 2
titre: "Exercice 2 : Partie II - Requêtes intermédiaires"
permalink: "/tp5/exercice2/"
tags: tp
show_load_db: false
show_save_db: false
---

# Exercice 2 : Partie II - Requêtes intermédiaires

## Questions (14 questions)

**1. Calculer le nombre total de favoris par abonné**

Pour chaque abonné de la plateforme, affichez son nom (`nom`), son prénom (`prenom`) et le nombre total de contenus en favoris sous l'alias `NbFavoris` (en affichant 0 pour les abonnés sans aucun favori).

<details>
<summary>💡 Indice</summary>

Utilisez `LEFT JOIN` et comptez un attribut de la table de droite (ex: `COUNT(FAVORIS.id_contenu)`) pour éviter que `COUNT(*)` ne compte 1 ligne pour les nuls.
</details>

<!-- expected-query: Q1
SELECT ABONNES.nom, ABONNES.prenom, COUNT(FAVORIS.id_contenu) AS NbFavoris FROM ABONNES LEFT JOIN FAVORIS ON ABONNES.id_abonne = FAVORIS.id_abonne GROUP BY ABONNES.id_abonne, ABONNES.nom, ABONNES.prenom;
-->

**2. Compter les contenus disponibles par genre**

Pour chaque genre, affichez son libellé (`nom`) et le nombre total de contenus associés sous l'alias `NbContenus`. Tous les genres doivent figurer dans le résultat (en affichant 0 pour ceux sans aucun contenu).

<!-- expected-query: Q2
SELECT GENRES.nom, COUNT(CONTENUS.id_contenu) AS NbContenus FROM GENRES LEFT JOIN CONTENUS ON GENRES.id_genre = CONTENUS.id_genre GROUP BY GENRES.id_genre, GENRES.nom;
-->

**3. Mesurer la popularité des contenus par le nombre de visionnages**

Pour chaque contenu du catalogue, affichez son titre (`titre`) et son nombre total de visionnages sous l'alias `NbVues` (en incluant les contenus jamais regardés avec la valeur 0).

<!-- expected-query: Q3
SELECT CONTENUS.titre, COUNT(VISIONNAGES.id_visionnage) AS NbVues FROM CONTENUS LEFT JOIN VISIONNAGES ON CONTENUS.id_contenu = VISIONNAGES.id_contenu GROUP BY CONTENUS.id_contenu, CONTENUS.titre;
-->

**4. Identifier les abonnés très actifs**

Affichez le nom (`nom`), le prénom (`prenom`) et le nombre de visionnages distincts sous l'alias `NbVisionnages` pour les abonnés ayant visionné strictement plus de 5 contenus.

<!-- expected-query: Q4
SELECT ABONNES.nom, ABONNES.prenom, COUNT(VISIONNAGES.id_visionnage) AS NbVisionnages FROM ABONNES JOIN VISIONNAGES ON ABONNES.id_abonne = VISIONNAGES.id_abonne GROUP BY ABONNES.id_abonne, ABONNES.nom, ABONNES.prenom HAVING COUNT(VISIONNAGES.id_visionnage) > 5;
-->

**5. Identifier le contenu au temps total de visionnage le plus élevé**

Affichez le titre du contenu (`titre`) et le volume cumulé des minutes regardées sous l'alias `TotalMinutes` pour l'œuvre qui totalise le plus grand temps de lecture sur la plateforme.

<!-- expected-query: Q5
SELECT C.titre, SUM(V.duree_regardee_min) AS TotalMinutes FROM CONTENUS C JOIN VISIONNAGES V ON C.id_contenu = V.id_contenu GROUP BY C.id_contenu, C.titre ORDER BY TotalMinutes DESC LIMIT 1;
-->

**6. Mesurer l'audimat par genre et par formule d'abonnement**

Pour chaque genre et chaque formule d'abonnement, affichez le libellé du genre (`nom`), la formule (`formule`) et le nombre total de visionnages sous l'alias `TotalVues`. Triez par genre puis par volume de vues décroissant.

<!-- expected-query: Q6
SELECT G.nom AS Genre, A.formule, COUNT(V.id_visionnage) AS TotalVues FROM GENRES G JOIN CONTENUS C ON G.id_genre = C.id_genre JOIN VISIONNAGES V ON C.id_contenu = V.id_contenu JOIN ABONNES A ON V.id_abonne = A.id_abonne GROUP BY G.id_genre, G.nom, A.formule ORDER BY Genre, TotalVues DESC;
-->

**7. Calculer la durée moyenne de visionnage par format**

Pour chaque format de contenu (`type_format`), affichez l'intitulé du format et la durée moyenne de visionnage en minutes (arrondie à 1 décimale) sous l'alias `DureeMoyenne`.

<!-- expected-query: Q7
SELECT C.type_format, ROUND(AVG(V.duree_regardee_min), 1) AS DureeMoyenne FROM CONTENUS C JOIN VISIONNAGES V ON C.id_contenu = V.id_contenu GROUP BY C.type_format;
-->

**8. Détecter les abonnés inactifs n'ayant jamais rien regardé**

Affichez l'identifiant (`id_abonne`), le nom (`nom`) et le prénom (`prenom`) des abonnés inscrits sur la plateforme qui n'ont effectué aucun visionnage.

<!-- expected-query: Q8
SELECT ABONNES.id_abonne, ABONNES.nom, ABONNES.prenom FROM ABONNES LEFT JOIN VISIONNAGES ON ABONNES.id_abonne = VISIONNAGES.id_abonne WHERE VISIONNAGES.id_visionnage IS NULL;
-->

**9. Détecter les contenus orphelins sans aucun visionnage**

Identifiez les contenus orphelins : affichez l'identifiant (`id_contenu`) et le titre (`titre`) des contenus présents au catalogue qui n'ont fait l'objet d'aucun visionnage enregistré.

<!-- expected-query: Q9
SELECT CONTENUS.id_contenu, CONTENUS.titre FROM CONTENUS LEFT JOIN VISIONNAGES ON CONTENUS.id_contenu = VISIONNAGES.id_contenu WHERE VISIONNAGES.id_visionnage IS NULL;
-->

**10. Répartition des visionnages par mois de l'année**

À partir de la date de visionnage (`date_visionnage`), affichez le numéro du mois sur deux chiffres sous l'alias `Mois` et le nombre total de visionnages enregistrés sous l'alias `NbVisionnages`, trié par ordre chronologique.

<!-- expected-query: Q10
SELECT strftime('%m', date_visionnage) AS Mois, COUNT(*) AS NbVisionnages FROM VISIONNAGES GROUP BY Mois ORDER BY Mois;
-->

**11. Classifier les abonnés selon leur formule tarifaire**

À partir de la table `ABONNES`, affichez le nom (`nom`), le prénom (`prenom`), la formule (`formule`) et une colonne sous l'alias `Segment` affichant 'Haut de gamme' si la formule est 'Premium', 'Intermédiaire' si la formule est 'Standard', et 'Économique' dans le cas contraire.

<!-- expected-query: Q11
SELECT nom, prenom, formule, CASE WHEN formule = 'Premium' THEN 'Haut de gamme' WHEN formule = 'Standard' THEN 'Intermédiaire' ELSE 'Économique' END AS Segment FROM ABONNES;
-->

**12. Afficher les abonnés accompagnés du nom de leur parrain**

Pour tous les abonnés disposant d'un parrain officiel, affichez le nom du filleul sous l'alias `Abonne` ainsi que le nom de famille de son parrain sous l'alias `Parrain`.

<!-- expected-query: Q12
SELECT Filleul.nom AS Abonne, Parrain.nom AS Parrain FROM ABONNES Filleul JOIN ABONNES Parrain ON Filleul.id_parrain = Parrain.id_abonne;
-->

**13. Artistes ayant été à la fois réalisateur et acteur principal sur la même œuvre**

Affichez sans doublon le nom (`nom`), le prénom (`prenom`) et le titre du contenu (`titre`) pour les artistes ayant cumulé les rôles de réalisateur et d'acteur principal sur un même contenu.

<details>
<summary>💡 Indice</summary>

Effectuez deux jointures sur la table `PARTICIPATIONS` avec des alias distincts liés sur le même `id_personne` et le même `id_contenu`.
</details>

<!-- expected-query: Q13
SELECT DISTINCT P.nom, P.prenom, C.titre FROM PERSONNES P JOIN PARTICIPATIONS P1 ON P.id_personne = P1.id_personne AND P1.role = 'Realisateur' JOIN PARTICIPATIONS P2 ON P.id_personne = P2.id_personne AND P2.role = 'Acteur principal' AND P1.id_contenu = P2.id_contenu JOIN CONTENUS C ON P1.id_contenu = C.id_contenu;
-->

**14. Identifier les abonnés ayant visionné le contenu le plus regardé**

Déterminez le contenu ayant cumulé le plus grand nombre de sessions de visionnage sur la plateforme, puis affichez sans doublon le nom (`nom`) et le prénom (`prenom`) des abonnés qui l'ont regardé.

<details>
<summary>💡 Indice</summary>

Isolez l'identifiant du contenu le plus populaire à l'aide d'une sous-requête avec `GROUP BY ... ORDER BY COUNT(*) DESC LIMIT 1`.
</details>

<!-- expected-query: Q14
SELECT DISTINCT A.nom, A.prenom FROM ABONNES A JOIN VISIONNAGES V ON A.id_abonne = V.id_abonne WHERE V.id_contenu = (SELECT id_contenu FROM VISIONNAGES GROUP BY id_contenu ORDER BY COUNT(*) DESC LIMIT 1);
-->
