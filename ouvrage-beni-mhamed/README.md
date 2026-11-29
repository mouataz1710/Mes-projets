# Pont sur l'oued Beni M'hamed — maquette 3D et dossier des éléments

Ouvrage d'art de la RP 1708 au PK 23+800 (province de Taroudant), reconstitué d'après le dossier
d'exécution (plans PE-03 à PE-17, notes de calcul).

## Contenu

| Fichier | Rôle |
| --- | --- |
| `index.html` | Maquette 3D interactive (structure, coffrage, ferraillage, précontrainte) |
| `elements/` | Dossier des éléments : une fiche par élément avec ses vues de détail et sa nomenclature |
| `Fiche_reception_ferraillage_poutres_VIPP.docx` | Fiche de réception du ferraillage des poutres |
| `Fiches_reception_ferraillage_elements.docx` | Fiches de réception du ferraillage de tous les éléments (13 fiches, même mise en forme) |
| `Dossier_reception_ferraillage_Pont_Beni_Mhamed.docx` | Dossier administratif de réception du ferraillage : page de garde, 13 fiches FR-FER-01 à 13 avec en-tête Royaume du Maroc / ministère, logos des intervenants, infos du marché TA/29/2018, procès-verbal, visas et cachets |

## Maquette 3D

- **Rendu** : pieux, semelles, piles à fût creux, culées, 25 poutres VIPP, hourdis, prédalles, entretoises, équipements, terrain et oued.
- **Coffrage** : arêtes de coffrage, cotes en mètres et niveaux NGM.
- **Ferraillage** : armatures teintées selon le diamètre et 8 câbles de précontrainte par poutre.
- **Clic sur un élément** : fiche en trois onglets.
  - *Fiche* : caractéristiques de l'élément.
  - *Détails* : vues extraites des plans et planches complètes, avec visionneuse zoomable.
  - *Nomenclature* : repères avec croquis de façonnage, nombres, longueurs, masses et récapitulatif par diamètre.
- **Coupes en 3D** (onglet *Détails*) : 74 coupes du plan reproduites dans la maquette, qui est coupée au droit de chacune, avec la vue du plan correspondante à côté.
- **Nomenclature en 3D** : le bouton « 3D » d'un repère met ses barres en évidence dans la maquette, dans la cage d'un élément.
- **Clic sur une barre** en mode Ferraillage : la ligne de son repère est marquée dans la nomenclature.
- **Ferraillage du dossier** : chaque repère des nomenclatures (370 repères, hors câbles) est façonné en 3D à partir
  des cotes de son croquis et posé avec le nombre de barres de la nomenclature, pour chaque élément de l'ouvrage
  (34 pieux, 4 piles, 4 chevêtres, 2 culées, 2 dalles de transition, 25 poutres, 10 entretoises, 2 modules d'hourdis,
  768 prédalles, 2 corniches). Colonne « Maquette 3D » de la nomenclature : contrôle automatique maquette / dossier.
- **Façonnage 3D** : un clic sur un croquis ouvre le croquis du plan à côté de la barre en 3D, avec ses cotes et ses angles.
- **Cotations de coffrage** : en mode Coffrage, un clic sur un élément affiche toutes ses cotes dans la maquette
  et les liste dans sa fiche.
- **Liste « Dossier des éléments »** dans le panneau : ouvre la fiche et met l'élément en évidence dans la maquette.
- **Navigation souris façon AutoCAD** :
  - molette : zoom au curseur ;
  - clic molette : panoramique ;
  - Maj + clic molette : orbite ;
  - double-clic molette : zoom étendu ;
  - cube des vues standard.

## Dossier des éléments (`elements/`)

Chaque sous-dossier contient :

- `README.md` : description, vues de détail et nomenclature illustrée.
- `nomenclature.csv` : séparateur `;`, décimales à virgule.
- `details/` : vues extraites des plans.
- `faconnage/` : croquis de façonnage de chaque repère.

Les planches complètes sont dans `elements/_planches/`.

Les nomenclatures ont été lues sur les plans par reconnaissance de caractères, puis contrôlées ligne par ligne
(nombre × longueur unitaire = longueur totale). Elles ont aussi été recoupées avec le récapitulatif des aciers
de chaque planche : longueurs par diamètre et masse posée concordent.

Ouvrir `index.html` dans un navigateur récent, depuis ce dossier (connexion internet nécessaire pour three.js).
Les façonnages d'armatures de la maquette 3D sont simplifiés : elle sert de support de lecture, pas de plan d'exécution.
