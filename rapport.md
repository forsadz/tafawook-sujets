# Rapport : base de sujets Tafawook

- Entrées dans l'index : **2095**. Ajouts successifs : 360 puis 208 pour les épreuves communes, puis **122** avec l'archive gestion-économie (90 en gestion-économie, 32 de philosophie pour les 4 filières techniques)
- PDF utilisés par l'index : **1321** (668 sujets, 653 corrigés), 6589 pages, dont 90 nouveaux pour gestion-économie. Un PDF de plus reste sur le disque sans entrée : `sujets/bac/2008/technique-genie-electrique/philosophie-corrige.pdf` (2 pages sur 3)
- 173 copies exactes supprimées, leurs entrées pointent sur le PDF gardé
- Entrées avec `"commune": true` : 1298. Le champ marque toute épreuve dont l'en-tête cite plusieurs filières, même si certaines filières ont leur propre numérisation, et toute entrée qui partage son PDF avec une autre. Il est absent ailleurs
- Archives traitées : **11 sur 11**, dont 1 en partie (gestion-économie : tout sauf 2016)
- Fichiers de 0 page ou pages vides détectées : aucun
- Fichiers d'origine : SHA-256 recalculées à la fin, tous inchangés

## 1. Archives

| Archive | Copies trouvées | SHA-256 | État | PDF gardés |
|---|---|---|---|---|
| BEM2007-2016.zip | 6 | `14c0351e5139935d…` | OK | 189 |
| Bacspec2013-2016.zip | 5 | `c9533b9c7bedc467…` | OK | 165 |
| math2008-2016.zip | 5 | `6ef3a2db76230c99…` | OK | 120 |
| sciences experimentales 2008 -2016.zip | 4 | `265358c9809a1fdb…` | OK | 166 |
| lettres et philosophie2008-2016.zip | 5 | `182acf6c13b30838…` | OK | 119 |
| langues etrangeres 2008 - 2016.zip | 5 | `06a7eb0bc4260ccd…` | OK | 162 |
| gest econom 2008 - 2016.zip | 6 (dont 1 retéléchargée) | `60042269f5e8733d…` | TRONQUÉE en ligne, 443 entrées sur 444 récupérées | 90 |
| technique maths.genie electrique 2008-2016.zip | 5 | `24d08641d1854006…` | OK | 72 |
| technique maths.genie civil2008-2016.zip | 4 | `73eca940c30a1560…` | OK | 95 |
| technique maths.genie mecanique 2008-2016.zip | 4 | `5e78924b420d236f…` | OK | 72 |
| technique maths.genie procedes2008-2016.zip | 4 | `a0bec39dec034a50…` | OK | 72 |

Toutes les copies « (1) », « (2) »… ont la même empreinte que l'archive retenue.

## 2. Nombre d'entrées par examen, année et filière

Un PDF commun compte une fois dans chaque filière concernée.

### bem (189 entrées, 189 PDF)

| Filière | 2007 | 2008 | 2009 | 2010 | 2011 | 2012 | 2013 | 2014 | 2015 | 2016 | Total |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tronc | 18 | 18 | 18 | 18 | 18 | 18 | 18 | 18 | 18 | 27 | 189 |
| **Total** | 18 | 18 | 18 | 18 | 18 | 18 | 18 | 18 | 18 | 27 | 189 |

### bac (1597 entrées, 967 PDF)

| Filière | 2008 | 2009 | 2010 | 2011 | 2012 | 2013 | 2014 | 2015 | 2016 | Total |
|---|---|---|---|---|---|---|---|---|---|---|
| gestion-economie | 22 | 22 | 22 | 22 | 22 | 24 | 22 | 22 | 12 | 190 |
| langues-etrangeres | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 22 | 22 | 184 |
| lettres-philosophie | 16 | 16 | 16 | 16 | 16 | 16 | 16 | 16 | 16 | 144 |
| mathematiques | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 180 |
| sciences-experimentales | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 180 |
| technique-genie-civil | 19 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 179 |
| technique-genie-electrique | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 180 |
| technique-genie-mecanique | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 180 |
| technique-genie-procedes | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 180 |
| **Total** | 177 | 178 | 178 | 178 | 178 | 180 | 178 | 180 | 170 | 1597 |

### bac-special (309 entrées, 165 PDF)

| Filière | 2013 | 2014 | 2015 | 2016 | Total |
|---|---|---|---|---|---|
| serie-es | 16 | 16 | 15 | 18 | 65 |
| serie-l | 16 | 18 | 14 | 20 | 68 |
| serie-s | 18 | 16 | 16 | 18 | 68 |
| serie-stmg | 16 | 16 | 16 | 18 | 66 |
| series-l-es | 2 | 2 | 2 | 2 | 8 |
| series-s-l-es | – | – | – | 2 | 2 |
| toutes-series | 8 | 8 | 8 | 8 | 32 |
| **Total** | 76 | 76 | 71 | 86 | 309 |

## 3. Cas à revoir à la main

### Manques importants
1. **gest econom 2008 - 2016.zip est tronquée sur le site de l'ONEFD.** Retéléchargée depuis https://www.onefd.edu.dz/ANNALES_BAC/gest%20econom%202008%20-%202016.zip : 50 384 896 octets, SHA-256 `60042269f5e8733d7b2eec29a9751ca968c3a32e2cfe4a2d1520aa59af356994`, soit le même fichier que les 5 copies déjà présentes. `testzip` est impossible (catalogue final absent). Les entrées ont donc été lues une à une : 443 sur 444 ont un CRC juste et ont été extraites. Seul `2016/Bac 2016 Gestion et Economie.pdf` est coupé (0,5 Mo sur 10 Mo, aucune police présente) : il est irrécupérable. La filière compte maintenant 190 entrées.
   - Les épreuves communes de cette archive ont été comparées page par page à celles déjà classées : mêmes pages, donc un seul PDF gardé.
   - Philosophie 2011-2014 : l'en-tête cite gestion-économie et technique mathématique ; les 4 filières techniques pointent vers ce PDF.
   - Comptabilité 2013 : `-1` = nouveau programme, `-2` = ancien programme (d'après les corrigés).
2. **Génie civil 2008** : l'archive ne contient pas les corrigés de physique, philosophie, éducation islamique et technologie, et celui de mathématiques est une image tronquée. Les quatre corrigés communs pointent maintenant vers le PDF d'une autre filière citée sur l'en-tête ; seul celui de technologie (génie civil) manque vraiment.
3. **Bac spécial 2015, série ES, sciences économiques et sociales** : le « corrigé » de l'ONEFD est un scan du sujet. Il n'a pas été classé.
4. **BEM 2007** (scans) : il manque la page 1 du sujet d'histoire-géographie, ainsi que la page 1 des corrigés d'histoire-géographie et d'anglais.

### Contenu à vérifier
5. `bac/2012/sciences-experimentales/physique-corrige.pdf` : le premier sujet porte la mention « خاص بالمكفوفين » (version pour non-voyants). Il peut différer du sujet ordinaire.
6. `bac-special/2014/serie-l/espagnol-corrige.pdf` : l'en-tête indique 2013, mais le contenu correspond au sujet de 2014.
7. `bac/2008/technique-genie-electrique/technologie-corrige.pdf` : la première page commence à la question 5 ; les réponses 1 à 4 sont à chercher plus loin ou manquent.
8. `bac/2016/langues-etrangeres/histoire-geographie-corrige.pdf` : le corrigé du sujet 2 est placé avant celui du sujet 1 (ordre d'origine).
9. Amazigh 2008 (toutes filières) : la première page est en tifinagh et n'a pas d'en-tête ; classement fait d'après le dossier et le nom des images. Le même fichier réunit les versions tifinagh, arabe et latine.
10. Scans pâles, surtout en 2009 (ex. `bac/2009/mathematiques/mathematiques-corrige.pdf`) ; technologie génie mécanique 2012 : pages scannées en petit.
11. Corrigés manuscrits du bac spécial 2013-2015 : en-têtes lus à l'œil et recoupés avec les signets et le sommaire de l'ONEFD.

### Choix de classement à valider
12. **Bac spécial** : ses séries n'existent pas dans la liste demandée. Dossiers utilisés : `serie-s`, `serie-l`, `serie-es`, `serie-stmg`, `series-l-es`, `series-s-l-es`, `toutes-series`. Matières ajoutées : `sciences-economiques-sociales`, `economie-droit`, `mercatique`, `management`.
13. **Numéros** : arabe du bac spécial `-1`, `-2`, `-3` = niveaux 1, 2, 3 ; physique série S 2013 `-1` = nouveau programme, `-2` = ancien ; BEM 2016 `-2` = version pour non-voyants (maths, physique, sciences, histoire-géographie).
14. **BEM 2016** : l'en-tête indique mai et non juin ; `session` vaut donc « mai ». Partout ailleurs : « juin » (en 2016, les en-têtes du bac et du bac spécial ne donnent que l'année).
15. « التربية الإسلامية » (BEM) et « العلوم الإسلامية » (bac) sont toutes deux classées `education-islamique`.
16. **Épreuves communes 2011-2014** : l'ONEFD ne les fournit que dans une filière. Le PDF reste à cet endroit et l'index contient une entrée par filière citée sur l'en-tête du sujet (le corrigé suit son sujet) :

| Matière | PDF rangé dans | Entrées ajoutées pour |
|---|---|---|
| arabe, français, anglais | sciences-experimentales | mathematiques, 4 techniques, gestion-economie |
| histoire-géographie | sciences-experimentales | mathematiques, 4 techniques |
| éducation islamique, amazigh (« جميع الشعب ») | sciences-experimentales | toutes les autres filières |
| philosophie | sciences-experimentales | mathematiques |
| physique | mathematiques | 4 techniques |
| mathématiques | langues-etrangeres (2011), lettres-philosophie (2012-2014) | l'autre filière littéraire |

Entrées ajoutées par filière : gestion-economie 40, langues-etrangeres 22, lettres-philosophie 18, mathematiques 56, technique-genie-civil 56, technique-genie-electrique 56, technique-genie-mecanique 56, technique-genie-procedes 56 ; total **360**. `source_fichier` y désigne l'archive d'où vient le PDF. La philosophie 2011-2014 des filières techniques et de gestion vient de l'archive gestion-économie (voir point 1).

### Épreuves communes, second passage (2008-2010, 2015-2016 et bac spécial)

Filières citées sur les en-têtes des sujets :

| Matière | Filières citées |
|---|---|
| arabe, français, anglais | sciences, maths, 4 techniques, gestion-économie |
| histoire-géographie | sciences, maths, 4 techniques |
| éducation islamique, amazigh | toutes |
| physique | maths, 4 techniques |
| mathématiques (lettres) | lettres, langues |
| philosophie 2008 | sciences, maths, 4 techniques, gestion-économie |
| philosophie 2009, 2010, 2015, 2016 | un sujet pour sciences et maths, un autre pour les 4 techniques et gestion-économie |

- Une entrée n'a été créée que si la filière n'en avait pas encore. Ajouts au bac : gestion-économie 60, génie civil 2008 4 corrigés.
- Bac spécial : 144 entrées ajoutées (serie-s 34, serie-l 42, serie-es 42, serie-stmg 26). Les entrées `toutes-series`, `series-l-es` et `series-s-l-es` sont conservées : sur le site, n'afficher que l'un des deux jeux pour éviter les répétitions.
- Histoire-géographie du bac spécial 2013-2015 : l'en-tête cite S, L et ES, alors que le sommaire de l'ONEFD ajoute STMG. L'en-tête a été suivi.

### Corrections faites
17. Langues étrangères 2015 : les pages 98 à 131 du PDF répètent les pages 59 à 92 (islamique et amazigh) ; non dupliquées.
18. Une page scannée deux fois retirée dans les corrigés 2008 de sciences naturelles (mathématiques) et d'anglais (langues étrangères).
19. Image isolée non classée : `solutions/images/amaz_ar.gif` (sciences expérimentales 2008), la version arabe d'amazigh existant déjà dans son dossier.

### Archives présentes mais hors liste
20. `Bemspec2012-2016.zip` et `5eme2008-2015.zip` sont aussi dans Téléchargements ; non traitées.

## 4. Sujets sans corrigé, ou l'inverse (3)

- bac 2008, technique-genie-civil, technologie : seul le sujet existe
- bac-special 2015, serie-es, sciences-economiques-sociales : seul le sujet existe
- bem 2016, tronc, histoire-geographie (n° 2) : seul le sujet existe

## 5. Copies exactes réduites à un seul PDF

51 groupes : 173 copies supprimées après comparaison octet par octet, 173 entrées redirigées. D'autres épreuves communes existent avec des empreintes différentes (numérisations distinctes) ; elles gardent chacune leur PDF.

- `sujets/bac/2011/technique-genie-civil/mathematiques-corrige.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2011/technique-genie-civil/mathematiques-sujet.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2012/technique-genie-civil/mathematiques-corrige.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2012/technique-genie-civil/mathematiques-sujet.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2013/technique-genie-civil/mathematiques-corrige.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2013/technique-genie-civil/mathematiques-sujet.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2014/technique-genie-civil/mathematiques-corrige.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2014/technique-genie-civil/mathematiques-sujet.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/langues-etrangeres/amazigh-corrige.pdf` sert aussi à : lettres-philosophie, mathematiques, sciences-experimentales
- `sujets/bac/2015/langues-etrangeres/amazigh-sujet.pdf` sert aussi à : lettres-philosophie, mathematiques, sciences-experimentales
- `sujets/bac/2015/sciences-experimentales/anglais-corrige.pdf` sert aussi à : technique-genie-civil, technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/sciences-experimentales/francais-corrige.pdf` sert aussi à : technique-genie-civil, technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/sciences-experimentales/francais-sujet.pdf` sert aussi à : technique-genie-civil, technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/technique-genie-civil/amazigh-corrige.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/technique-genie-civil/amazigh-sujet.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/technique-genie-civil/anglais-sujet.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/technique-genie-civil/arabe-corrige.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/technique-genie-civil/arabe-sujet.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/technique-genie-civil/education-islamique-corrige.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/technique-genie-civil/education-islamique-sujet.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/technique-genie-civil/histoire-geographie-corrige.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/technique-genie-civil/histoire-geographie-sujet.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/technique-genie-civil/mathematiques-corrige.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/technique-genie-civil/mathematiques-sujet.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/technique-genie-civil/philosophie-corrige.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/technique-genie-civil/philosophie-sujet.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/technique-genie-civil/physique-corrige.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2015/technique-genie-civil/physique-sujet.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/langues-etrangeres/amazigh-corrige.pdf` sert aussi à : lettres-philosophie, mathematiques, sciences-experimentales, technique-genie-civil, technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/langues-etrangeres/amazigh-sujet.pdf` sert aussi à : lettres-philosophie, sciences-experimentales
- `sujets/bac/2016/langues-etrangeres/education-islamique-corrige.pdf` sert aussi à : lettres-philosophie, mathematiques, sciences-experimentales, technique-genie-civil, technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/langues-etrangeres/education-islamique-sujet.pdf` sert aussi à : lettres-philosophie, sciences-experimentales
- `sujets/bac/2016/langues-etrangeres/mathematiques-corrige.pdf` sert aussi à : lettres-philosophie
- `sujets/bac/2016/mathematiques/amazigh-sujet.pdf` sert aussi à : technique-genie-civil, technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/mathematiques/anglais-corrige.pdf` sert aussi à : sciences-experimentales, technique-genie-civil, technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/mathematiques/anglais-sujet.pdf` sert aussi à : sciences-experimentales, technique-genie-civil, technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/mathematiques/arabe-corrige.pdf` sert aussi à : sciences-experimentales, technique-genie-civil, technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/mathematiques/arabe-sujet.pdf` sert aussi à : technique-genie-civil, technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/mathematiques/education-islamique-sujet.pdf` sert aussi à : technique-genie-civil, technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/mathematiques/francais-corrige.pdf` sert aussi à : sciences-experimentales, technique-genie-civil, technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/mathematiques/francais-sujet.pdf` sert aussi à : sciences-experimentales, technique-genie-civil, technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/mathematiques/histoire-geographie-corrige.pdf` sert aussi à : sciences-experimentales, technique-genie-civil, technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/mathematiques/histoire-geographie-sujet.pdf` sert aussi à : technique-genie-civil, technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/mathematiques/philosophie-corrige.pdf` sert aussi à : sciences-experimentales
- `sujets/bac/2016/mathematiques/philosophie-sujet.pdf` sert aussi à : sciences-experimentales
- `sujets/bac/2016/mathematiques/physique-corrige.pdf` sert aussi à : technique-genie-civil, technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/technique-genie-civil/mathematiques-corrige.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/technique-genie-civil/mathematiques-sujet.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/technique-genie-civil/philosophie-corrige.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/technique-genie-civil/philosophie-sujet.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes
- `sujets/bac/2016/technique-genie-civil/physique-sujet.pdf` sert aussi à : technique-genie-electrique, technique-genie-mecanique, technique-genie-procedes

## 6. Méthode de contrôle

La première page de chaque fichier unique a été rendue en image et comparée à son classement (examen, année, filière, matière, type). Chaque page des PDF d'origine est attribuée une seule fois, hors pages de garde, sommaires, intercalaires et répétitions citées plus haut. Le contenu des pages intérieures n'a pas été relu une à une : `verifie_par` est vide.

## 7. Trous restants

### Documents absents

| Filière | Années | Matière | Manque |
|---|---|---|---|
| technique-genie-civil | 2008 | technologie | corrigé |
| gestion-economie | 2016 | comptabilite | sujet et corrigé |
| gestion-economie | 2016 | economie-management | sujet et corrigé |
| gestion-economie | 2016 | droit | sujet et corrigé |
| gestion-economie | 2016 | mathematiques | sujet et corrigé |
| gestion-economie | 2016 | histoire-geographie | sujet et corrigé |
| bac-special serie-es | 2015 | sciences-economiques-sociales | corrigé |
| bem tronc | 2016 | histoire-geographie (version non-voyants) | corrigé |

Gestion-économie 2016 : ces épreuves étaient dans le seul PDF coupé de l'archive de l'ONEFD.

### Documents incomplets

| Filière | Année | Matière | Manque |
|---|---|---|---|
| bem tronc | 2007 | histoire-geographie | page 1 du sujet et page 1 du corrigé |
| bem tronc | 2007 | anglais | page 1 du corrigé |
| technique-genie-electrique | 2008 | technologie | corrigé : réponses 1 à 4 du premier sujet à vérifier |

### À confirmer (rien ne prouve que l'épreuve ait existé ou concerne la filière)

| Filière | Années | Matière | Constat |
|---|---|---|---|
| langues-etrangeres | 2008-2014 | italien | présent seulement en 2015-2016 |
| bem tronc | 2007-2015 | amazigh | présent seulement en 2016 |
| bac-special serie-l | 2015 | allemand | présent en 2013, 2014 et 2016 |
| bac-special serie-l | 2013, 2015 | italien | présent en 2014 et 2016 |
| bac-special, toutes séries | 2013-2015 | education-islamique | présente seulement en 2016 |
| bac-special serie-stmg | 2013-2015 | histoire-geographie | l'en-tête cite S, L et ES ; le sommaire de l'ONEFD ajoute STMG |

## Ajout 2016-2026 (étape 2, 2027-01-01, non publié)

- 1 062 PDF copiés depuis `sources-ressaisie/` vers `sujets/` sous les noms de `inventaire-2017-2026/inventaire.csv`. La source complète est dans `inventaire-2017-2026/` (non publié).
- **2 206 entrées ajoutées**, l'index passe de 2 095 à **4 301 entrées**. Les épreuves communes ont une entrée par filière citée, avec `commune: true` et un seul PDF.
- Nouveautés dans l'index : l'examen `cinquieme` (5e, filière `tronc`) ; la session `juillet`, pour la session exceptionnelle du bac 2017 (numero 2) ; le champ `partiel: true`, pour 42 entrées (10 PDF) d'amazigh qui n'ont que la partie kabyle.
- `bac/2017/sciences-experimentales/mathematiques-sujet-2.pdf` : seules les pages 1 à 4 ont été gardées (le corrigé qui suivait existe déjà à part).
- Contrôles : aucun identifiant ni aucune clé en double ; aucune empreinte SHA-256 en double dans `sujets/` ; chaque entrée pointe vers un fichier qui existe, avec le bon nombre de pages ; les fichiers par année correspondent à `inventaire-2017-2026/rapport-inventaire.md`.
- Un PDF plus ancien n'a pas d'entrée, il était déjà là avant cet ajout : `sujets/bac/2008/technique-genie-electrique/philosophie-corrige.pdf`.
