# Partie 1 — Conception et application de filtres FIR

## 1. Analyse du signal audio

Avant de concevoir les filtres, nous commençons par écouter le signal audio fourni et analyser son spectre fréquentiel. Cette première étape permet d'identifier les composantes que nous souhaitons atténuer et de déterminer les caractéristiques des filtres à concevoir.

À partir de l'écoute et de l'analyse spectrale, nous relevons plusieurs éléments :

- **Voix humaine :** nous considérons que les composantes vocales utiles se situent principalement dans les basses fréquences, avec une grande partie de l'énergie située en dessous de 500 Hz.
- **Grésillements :** les bruits parasites perçus comme des grésillements peuvent contenir des composantes de hautes fréquences. Un filtre passe-bas peut donc permettre de les atténuer.
- **Composante à 100 Hz :** le spectre présente un pic marqué autour de 100 Hz. Cette composante se distingue du reste du signal et constitue une source potentielle de perturbation à supprimer.

L'objectif est donc de commencer par atténuer les hautes fréquences, puis de traiter la composante basse fréquence située autour de 100 Hz.

<img width="945" height="387" alt="image" src="https://github.com/user-attachments/assets/be306905-e624-46e8-bf3b-b142594eb0a9" />


*Figure 1 — Spectre fréquentiel du signal audio original.*

## 2. Étude des filtres FIR

Un filtre FIR (*Finite Impulse Response*, ou filtre à réponse impulsionnelle finie) est un filtre numérique dont la sortie dépend uniquement des échantillons présents et passés du signal d'entrée.

Sa réponse peut s'écrire sous la forme :

$$
y[n] = \sum_{k=0}^{N} h[k]\,x[n-k]
$$

Avec :

- $x[n]$ : le signal d'entrée ;
- $y[n]$ : le signal filtré ;
- $h[k]$ : les coefficients du filtre ;
- $N$ : l'ordre du filtre.

Dans cette étude, les filtres FIR sont conçus à partir de la méthode des fenêtres. Cette méthode consiste à appliquer une fenêtre à une réponse impulsionnelle idéale afin d'obtenir un filtre réalisable.

Deux paramètres influencent particulièrement le comportement du filtre :

- **La fenêtre utilisée**, qui agit notamment sur l'atténuation de la bande coupée et les ondulations de la réponse fréquentielle.
- **L'ordre du filtre**, qui influence principalement la largeur de la zone de transition et la précision de la réponse fréquentielle.

Nous étudions séparément ces deux paramètres avant de les appliquer au signal audio.

## 3. Comparaison des fenêtres

<img width="906" height="477" alt="image" src="https://github.com/user-attachments/assets/36306eba-c9ac-4ee2-a94e-0279d8b653a8" />


Figure 2 — Comparaison des réponses fréquentielles des différentes fenêtres FIR pour un même ordre et une même fréquence de coupure.


Pour comparer les différentes fenêtres, nous conservons les mêmes paramètres de conception : un ordre $N = 20$ et une fréquence de coupure fixée à 1 000 Hz.

Cette comparaison permet d'observer l'influence du fenêtrage sur trois caractéristiques :

- La largeur de la zone de transition.
- L'atténuation dans la bande coupée.
- Les ondulations (*ripples*) présentes dans la réponse fréquentielle.

### 3.1. Fenêtre rectangulaire

La fenêtre rectangulaire présente une zone de transition relativement courte et une coupure plus raide que les autres fenêtres étudiées.

En revanche, elle présente des ondulations importantes dans la bande coupée. Son atténuation est également plus limitée, avec un niveau observé d'environ -20 dB sur notre comparaison.

Cette fenêtre permet donc d'obtenir une transition relativement rapide, mais au prix d'une moins bonne atténuation des composantes situées dans la bande coupée.

### 3.2. Fenêtres de Hamming, Hann et Kaiser

Les fenêtres de Hamming, Hann et Kaiser présentent une réponse fréquentielle différente de celle de la fenêtre rectangulaire.

Sur notre comparaison, elles permettent d'obtenir une meilleure atténuation dans la bande coupée, de l'ordre de -60 dB, mais avec une zone de transition plus progressive.

Les différences observées sont les suivantes :

- **Hamming :** les ondulations sont relativement bien atténuées, notamment au début de la bande coupée.
- **Hann :** son comportement est similaire à celui de Hamming, mais les ondulations observées sont plus importantes sur certaines zones de la bande atténuée.
- **Kaiser :** elle permet d'obtenir une réponse intéressante en matière d'atténuation. Son paramètre $\beta$ permet d'ajuster le compromis entre largeur de transition et atténuation des lobes secondaires.

### 3.3. Fenêtre de Bartlett

La fenêtre de Bartlett présente une zone de transition plus large et une pente moins raide.

Sur notre représentation, son comportement dans la bande coupée est relativement régulier, avec peu d'ondulations visibles. En revanche, son atténuation est moins importante que celle obtenue avec les fenêtres de Hamming, Hann et Kaiser.

Elle présente donc un compromis différent : une réponse plus progressive, mais une atténuation moins élevée.


### 3.4. Bilan de la comparaison

Cette comparaison met en évidence qu'il n'existe pas une fenêtre universellement meilleure que les autres. Le choix dépend des caractéristiques recherchées.

La fenêtre rectangulaire offre une transition plus raide, mais présente des ondulations importantes. Les fenêtres de Hamming, Hann et Kaiser permettent une meilleure atténuation de la bande coupée, avec une transition plus progressive. Enfin, la fenêtre de Bartlett présente une réponse relativement régulière, mais une atténuation plus limitée.

La fenêtre de Kaiser est particulièrement intéressante car son paramètre $\beta$ permet d'ajuster le compromis entre la largeur de transition et l'atténuation.

## 4. Influence de l'ordre du filtre

Après avoir comparé les fenêtres, nous étudions l'influence de l'ordre du filtre sur sa réponse fréquentielle.

Pour cette comparaison, nous observons plusieurs filtres d'ordres différents : 10, 20, 50 et 100.

L'illustration permet de constater qu'une augmentation de l'ordre du filtre entraîne principalement :

- Une zone de transition plus étroite.
- Une coupure plus raide.
- Une réponse fréquentielle plus précise autour de la fréquence de coupure.
- Un nombre plus important d'oscillations visibles dans la bande coupée.


<img width="945" height="448" alt="image" src="https://github.com/user-attachments/assets/990322fd-8368-405c-9cb9-31ebc79c7444" />


Figure 3 — Influence de l'ordre du filtre sur sa réponse fréquentielle.

Un ordre plus élevé permet donc d'obtenir une séparation plus nette entre la bande passante et la bande coupée. Cependant, cette amélioration entraîne une augmentation du nombre de coefficients du filtre et donc du coût de calcul.

Il est ainsi nécessaire de choisir un ordre adapté aux performances recherchées, sans augmenter inutilement la complexité du traitement.

## 5. Application des filtres au signal audio

À partir des observations précédentes, nous appliquons successivement deux filtres FIR au signal audio.

### 5.1. Premier traitement : filtre passe-bas

L'analyse initiale a mis en évidence la présence de composantes parasites dans les hautes fréquences. Nous commençons donc par appliquer un filtre passe-bas afin de conserver principalement les composantes situées sous 500 Hz.

Les paramètres retenus sont les suivants :

| Paramètre | Valeur |
|---|---|
| Type de filtre | Passe-bas |
| Fréquence de coupure | 500 Hz |
| Fenêtre | Hamming |
| Ordre | 50 |

Nous choisissons une fenêtre de Hamming et un ordre de 50. Ce dimensionnement constitue un compromis adapté à cette première étape : l'objectif est d'atténuer les hautes fréquences sans rechercher une sélectivité particulièrement élevée.

Après ce premier traitement, l'écoute du signal fait apparaître plus distinctement une composante basse fréquence qui semble relativement pure.

Cette observation est cohérente avec l'analyse spectrale initiale, qui avait mis en évidence un pic important autour de 100 Hz. L'atténuation des hautes fréquences permet de mieux distinguer cette composante du reste du signal.

<img width="945" height="457" alt="image" src="https://github.com/user-attachments/assets/4f880b5f-02cd-4e29-b10e-0c819b933811" />


*Figure 4 — Comparaison des spectres du signal original et du signal après le premier filtrage passe-bas.*

### 5.2. Deuxième traitement : filtre coupe-bande

Après le premier filtrage, la composante située autour de 100 Hz apparaît plus clairement. Nous souhaitons maintenant l'atténuer à l'aide d'un filtre coupe-bande.

Cette étape nécessite une réponse fréquentielle suffisamment sélective pour atténuer la bande contenant la composante indésirable.

Nous comparons différentes configurations de fenêtres et d'ordres afin d'identifier celle qui présente le comportement le plus adapté à notre objectif.

<img width="945" height="464" alt="image" src="https://github.com/user-attachments/assets/b9b9a12b-b651-4cdd-94b4-c0d00fbae9b2" />


*Figure 5 — Comparaison des réponses fréquentielles des fenêtres pour un filtre coupe-bande d'ordre 2 000.*

À la suite de cette comparaison, nous retenons la fenêtre de Kaiser avec un paramètre $\beta = 5$. Elle présente une réponse fréquentielle intéressante pour l'atténuation de la bande ciblée.

Nous appliquons alors le filtre avec les paramètres suivants :

| Paramètre | Valeur |
|---|---|
| Type de filtre | Coupe-bande |
| Fréquences de coupure | 20 Hz et 200 Hz |
| Fenêtre | Kaiser ($\beta = 5$) |
| Ordre | 2 000 |

Le choix de la plage de coupure [20, 200] Hz permet d'atténuer la composante située à 100 Hz.

**Remarque sur la sélectivité :** cette plage est relativement large. Le filtre ne supprime donc pas uniquement la fréquence de 100 Hz : il atténue également les autres composantes comprises entre 20 et 200 Hz. Ce choix constitue un compromis expérimental, mais peut également entraîner une perte d'informations utiles dans les basses fréquences.

<img width="945" height="468" alt="image" src="https://github.com/user-attachments/assets/d7a64712-a9a1-4a4d-ac30-49167daa16ab" />

*Figure 6 — Comparaison des spectres du signal original et du signal après le deuxième traitement.*

## 6. Résultat final

Après l'application successive du filtre passe-bas et du filtre coupe-bande, nous obtenons un signal dont les composantes indésirables ont été davantage atténuées.

À l'écoute, le signal filtré nous paraît plus distinct que le signal original. L'analyse fréquentielle montre également une diminution de l'amplitude des composantes situées dans les bandes atténuées par les deux filtres.

La succession des deux traitements permet ainsi de répondre à notre objectif expérimental :

1. Atténuer les hautes fréquences à l'aide d'un filtre passe-bas.
2. Atténuer la composante basse fréquence identifiée autour de 100 Hz à l'aide d'un filtre coupe-bande.

Cette étude nous a également permis de mettre en évidence l'influence de l'ordre et du choix de la fenêtre sur le comportement des filtres FIR.

## 7. Conclusion

Cette première partie nous a permis d'étudier la conception et l'application de filtres FIR à partir de la méthode des fenêtres.

La comparaison des différentes fenêtres a montré que leur choix influence principalement l'atténuation dans la bande coupée, les ondulations et la largeur de la zone de transition. L'étude de l'ordre a également mis en évidence qu'un ordre plus élevé permet d'obtenir une transition plus raide, au prix d'une complexité de calcul supérieure.

Enfin, l'application successive d'un filtre passe-bas et d'un filtre coupe-bande a permis d'atténuer plusieurs composantes indésirables du signal audio.

Le résultat obtenu est satisfaisant à l'écoute, même si le choix d'une bande coupe-bande aussi large que [20, 200] Hz peut également supprimer certaines composantes vocales utiles. Une amélioration possible serait donc de rechercher une bande d'atténuation plus étroite autour de 100 Hz afin de mieux préserver le contenu audio.