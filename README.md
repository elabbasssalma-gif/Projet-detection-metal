# Mini-projet : Détection de matériaux métalliques par analyse des coefficients de Fresnel
**Réaliser par :** EL ABBASS SALMA & ISBAI MOHAMED & HAMADI MERYEM                                 
**Encadrer par :** Mr.ELMAMOUNI                                                                                             
**Formation :** Cycle Ingénieur, Génie des Télécommunications (GSR1)  
**Établissement :** ENSA Tanger  
**Module :** Propagation des ondes électromagnétiques  

## 1. Contexte et objectif

Développer un programme numérique permettant de distinguer un matériau métallique d’un matériau diélectrique à partir de sa réponse électromagnétique en réflexion.

Le système étudié est constitué d’une onde électromagnétique plane incidente sur une interface air–matériau.

L’étude portera sur les effets de la fréquence, de l’angle d’incidence, de la polarisation et de la conductivité électrique.
## 2. Scénarios et Paramètres de Simulation

Paramètre	Valeur
Fréquence	1 à 10 GHz
Angle d’incidence	0° à 80°
Polarisations	TE et TM
Permittivité relative de l’air	1
Perméabilité relative	1 pour tous les matériaux
Conductivité du cuivre:	5,8 × 10⁷ S/m
Conductivité de l’aluminium:	3,5 × 10⁷ S/m
Conductivité de l’acier simplifié:	1,4 × 10⁶ S/m
Permittivité relative du plastique: 2,5
Permittivité relative du verre : 5

Le plastique et le verre seront initialement supposés sans pertes. Pour les métaux, utiliser une permittivité complexe intégrant la conductivité électrique.

## 3. Modèles Physiques et Implémentation

**Étude 1 — Réflexion à incidence normale**

1. Développer un programme calculant le coefficient de réflexion complexe à une interface air–matériau.
2. Calculer les coefficients de réflexion énergétique du cuivre, de l’aluminium, de l’acier simplifié, du plastique et du verre.
3. Comparer les résultats obtenus à 1 GHz, 5 GHz et 10 GHz.
4. Présenter les résultats sous forme d’un tableau comparatif.

**Étude 2 — Influence de l’angle d’incidence**

1. Calculer les coefficients de Fresnel TE et TM.
2. Tracer (R_{\mathrm{TE}}(\theta)) et (R_{\mathrm{TM}}(\theta)) pour les différents matériaux à 5 GHz.
3. Comparer les comportements des métaux et des diélectriques.
4. Identifier les angles permettant d’obtenir le meilleur contraste de réflexion entre un métal et un diélectrique.

**Étude 3 — Influence de la fréquence**

1. Faire varier la fréquence de 1 à 10 GHz.
2. Tracer (R(f)) et la phase du coefficient de réflexion complexe pour chaque matériau.
3. Étudier la sensibilité des résultats à la conductivité.
4. Déterminer si les différents métaux peuvent être distingués à partir de leurs réponses électromagnétiques.

**Étude 4 — Détecteur numérique**

Développer un algorithme permettant de classer un matériau inconnu dans l’une des deux catégories suivantes :

* Matériau métallique.
* Matériau diélectrique.

L’algorithme devra utiliser les coefficients de réflexion calculés et un seuil de décision justifié.

Tester le détecteur sur les cinq matériaux étudiés, puis introduire un bruit de mesure simulé pour évaluer la robustesse de la classification.

**Résultats à fournir**

* Courbes de réflexion en fonction de l’angle et de la fréquence.
* Comparaison des polarisations TE et TM.
* Tableau des réponses des différents matériaux.
* Résultats de classification du détecteur numérique.
* Analyse des limites de discrimination entre métaux.

## Exécution

[Ouvrir le [simulateur de propagation radio](https://elbadriadam-bit.github.io/Projets-ondes-radio/simulateur_de_propagation_radio_uit_r%20(1).html) dans un navigateur.](https://elabbasssalma-gif.github.io/Projet-detection-metal/)
