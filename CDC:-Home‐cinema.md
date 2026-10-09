# Description
 
Mon TFE concerne la création d'un système audio composé d'une base servant d'entrées audio multiples (micro, lecteurs en tout genre, iPod, Bluetooth, TV, etc.), faisant aussi office d'émetteur radio (dans une bande limitée au modules haut-parleur) et de station de charge pour les modules de haut-parleur.
 
<p align="center">
  <img width="700" alt="Schéma général du système (v1)" src="https://github.com/user-attachments/assets/516dbf24-e263-4cc3-81d6-a1b7c9cd1230" />
  <br />
  <em>Schéma provisoire du système</em>
</p>

# Client
 
Il s'agit d'Yves Bradfer, ingénieur du son indépendant et professeur à l'Institut des Arts de Diffusion.

Selon mon client, le sans fil analogique ou numérique est peu utilisé dans le cadre professionnel pour la perte de qualité du signal. En revanche dans le cadre d'un particulier, il a l'avantage de pouvoir être placé de manière optimale dans un salon sans câble traversant se dernier.

<p align="center">
  <img width="500" alt="image de 5.1" src="https://github.com/user-attachments/assets/7f94f42c-9aeb-496d-8040-137362f28a5c" />
  <br />
  <em>Schéma de disposition idéale d'un système 5.1 surround sound
  <br />
   source: audiosciencereview.com </em>
</p>

# Contexte
 
Ma question d'introduction à mon TFE au client était :
 
_« Si vous deviez installer chez vous ou chez un client un appareil de ce type (c.-à-d. : home-cinéma modulaire, sans fil, à entrées multiples), quelles seraient les fonctionnalités ou qualités attendues et les caractéristiques à éviter ? »_
 
# Besoins
 
Un appareil capable d'accepter en entrée un grand nombre d'appareils différents, comme un micro, un iPod, une platine vinyle ou une TV. Cet appareil doit pouvoir retransmettre sans fil l'audio reçu en entrée.
 
# Contraintes
 
L'appareil et ses modules doivent pouvoir s'agencer selon un standard « surround sound » d'au minimum 5.1, soit un haut-parleur centre, gauche, droite, arrière gauche, arrière droite et une basse/subwoofer (le .1). Ils doivent offrir la meilleure qualité audio finale possible.
 
Les modules de haut-parleur doivent avoir une capacité de batterie suffisante pour visionner plusieurs longs métrages sans recharge.
 
# Méthodologie et organisation
 
Je reprendrai uniquement les éléments Scrum qui me permettent d'avoir un historique de mes actions et de planifier mes étapes. Ma méthode se rapprochera du waterfall.
 
Pourquoi ne pas faire en Scrum :
 
1. Scrum est une méthodologie d'équipe, je suis seul pour mon TFE.
2. Scrum met l'emphase sur la communication via des planning poker, un planning poker n'a pas d'intérêt.
3. Scrum est une bonne méthodologie dans un cadre professionnel avec horaires fixes, mais il est peu adapté à un travail de fin d'études où mes horaires vont beaucoup plus varier.

## Étapes de mon TFE
 
1. Recherche de technologies, standards et protocoles utilisables.
2. Étude et recherche de composants et modules utilisables.
3. Complétion de l'analyse en deux parties (l'état de l'art et le prototype/MVP qui sera présenté en juin).
4. PoC entre un émetteur et 2 récepteurs avec les technologies choisies.
5. MVP émetteur
   - **A Planification :** création de schémas et complétion du wiki.
   - **B Fabrication du MVP :** l'émetteur en lui-même, puis ajout d'un type d'interface et des modules dont il a besoin (préamplification, amplification, convertisseur numérique-analogique ou analogique-numérique), puis on recommence pour chaque port en mutualisant les modules.
6. MVP haut-parleur
   - **A Planification :** création de schémas et complétion du wiki.
   - **B Fabrication du MVP :** fabriquer le haut-parleur en filaire (pour l'alimentation et le signal) et tester son fonctionnement, puis rajouter le module de réception radio et le tester, puis réitérer la fabrication complète pour chaque haut-parleur.
## Échéancier
 
| Date | Événement |
|---|---|
| 09/10/26 | Remise du cahier des charges |
| 13/10/26 | Présentation et validation du TFE |
| 04/01/27 | Remise de l'analyse du TFE |
| 21-22/01/27 | Présentation et validation de l'analyse et des choix techniques et méthodologiques |
| 06/04/27 | Titre et modalités définitifs du TFE |
| 21/05/27 | Envoi du rapport final au rapporteur pour relecture |
| 31/05/27 | Dépôt du rapport au secrétariat (en présentiel) et sur Moodle, et défense à blanc (sur RDV) |
| 18/06/27 | Défense finale devant le jury |
 
# Positionnement de la solution
 
Les home-cinémas sont généralement soit des appareils monoblocs (le son spatial est simulé par logiciel), généralement conçus pour être utilisés avec une télévision, soit des appareils composés de plusieurs unités. Dans ce dernier cas, les unités ont une fonction spécialisée et sont filaires, ou utilisent des protocoles de transmission propriétaires, ou sont inutilisables avec plus de deux appareils.
 
Exemples :
 
<table align="center">
  <tr>
    <td align="center" valign="top">
      <img width="380" alt="Exemple de home-cinéma (Sony)" src="https://github.com/user-attachments/assets/813156c2-2f04-494f-8cb2-978e91ddfb0b" />
      <br />
      <em>Source : sony.be</em>
    </td>
    <td align="center" valign="top">
      <img width="380" alt="Exemple de home-cinéma (Teufel)" src="https://github.com/user-attachments/assets/821f37d4-448d-479a-b02a-096ebd3a5222" />
      <br />
      <em>Source : teufelaudio.be</em>
    </td>
  </tr>
</table>