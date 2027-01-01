# Générateur de bruit déterministe ($\text{RMS} = 1$)

Ce composant produit le signal de bruit blanc de base alimentant le découpage en trois bandes (grave, médium, aigu) de la synthèse source–filtre. Il privilégie le déterminisme, l'absence de dépendance externe et un coût CPU minimal par rapport à un générateur cryptographique ou une loi gaussienne exacte.

## 1. Rôle et contrat

* **Sortie** : un échantillon `float32` centré autour de zéro, de valeur efficace unitaire ($\text{RMS} \approx 1$) sur une fenêtre longue.
* **Déterminisme** : séquence reproductible à graine fixe (`0x12345678`, non nulle).
* **Persistance** : l'état interne est conservé d'un échantillon et d'une trame de 10 ms à l'autre (pas de réinitialisation par trame).
* **Usage** : source de bruit unique avant filtrage en bandes et pondération par $A_{N,\text{grave}}$, $A_{N,\text{médium}}$ et $A_{N,\text{aigu}}$.

## 2. Principe mathématique

Le cœur est un **Xorshift32** (période $2^{32} - 1$, l'état `0` étant exclu). En assimilant la sortie entière à une loi uniforme discrète sur $[0, 2^{32} - 1]$ centrée en $2^{31}$, la variable normalisée $u \in [-1, 1]$ a une variance théorique :

$$\sigma^2 = \frac{1}{3}$$

Le facteur d'échelle pour ramener l'énergie efficace à $\text{RMS} = 1$ est donc :

$$k = \frac{\sqrt{3}}{2^{31}}$$

L'amplitude crête théorique vaut alors environ $\pm \sqrt{3} \approx \pm 1,732$.

## 3. Réserves et limites connues

* **Distribution non gaussienne** : une loi uniforme a un facteur de crête plus faible qu'un bruit gaussien. En amont de filtres résonants ou d'un mélange avec la source glottique, la texture peut paraître légèrement plus « sèche » ou « plate » sur les transitoires.
* **Centrage et troncature `float32`** : la conversion d'un entier 32 bits et la soustraction de l'offset $2^{31}$ doivent être précisées dans la spec (arithmétique intermédiaire `double` ou `int32_t` centré) afin d'éviter des écarts d'arrondi ou une promotion implicite dépendante du compilateur/cible.
* **Absence de contrôle d'état hors verrouillage** : si l'état est global et statique, deux canaux ou deux instances parallèles entrent en collision ; si l'on autorise une réinitialisation par trame, de courtes boucles de 160 échantillons deviennent audibles.
* **Corrélation courte de Xorshift32** : suffisante pour un prototype vocal à 16 kHz, mais moins homogène sur les bits faibles qu'un PRNG moderne à état plus large si l'on réutilise le même générateur ailleurs.
* **Interaction avec le mixage voisé/bruité** : comme $\text{RMS} = 1$ est aligné sur les tables glottiques, toute non-linéarité ou normalisation d'énergie de $e[n]$ doit être vérifiée pour éviter des pompages de niveau sur les trames mixtes.

## 4. Pistes d'amélioration

* **Normalisation explicite sans dépendance de type** : définir le centrage sur un entier signé ou un accumulateur `double` avant conversion finale en `float32`, pour garantir la reproductibilité inter-architectures.
* **Paramétrage d'instance** : encapsuler l'état dans un contexte de décodeur plutôt que dans une variable globale implicite, tout en gardant la graine par défaut `0x12345678`.
* **Variante à crête maîtrisée (optionnelle)** : si le mixage avec la cascade de formants sature trop souvent, documenter une option de bruit approximativement gaussien ou un limiteur en aval plutôt que de modifier le contrat $\text{RMS} = 1$ de base.
* **Surveillance de non-nullité** : imposer explicitement dans la spec de rebasculer vers la graine par défaut si l'état courant vaut `0` (cas de corruption mémoire ou d'initialisation à zéro).

## 5. Variante gaussienne (optionnelle)

Le cœur **Xorshift32** peut être conservé tel quel comme source uniforme déterministe, puis suivi d'une étape de mise en forme gaussienne centrée de variance unitaire ($\sigma^2 = 1$, soit $\text{RMS} = 1$). Deux approches se distinguent pour cette spécification :

| Critère | Somme d'uniformes (TCL) | Transformée de Box-Muller |
| --- | --- | --- |
| **Principe** | Somme de $K$ tirages uniformes centrés (Théorème Central Limite), mise à l'échelle pour $\sigma = 1$ | Transformation de deux tirages uniformes en deux échantillons gaussiens indépendants (l'un étant mis en cache pour l'appel suivant) |
| **Coût calcul** | Très faible pour $K = 4$, modéré pour $K = 12$ ; uniquement des opérations entières/flottantes simples | Nécessite des fonctions transcendantes (`log`, `sqrt`, `cos`/`sin`) à un appel sur deux |
| **Fidélité statistique** | Approximation satisfaisante dès $K = 4$ ; quasi gaussienne à $K = 12$ mais **queues tronquées** | Distribution gaussienne normale exacte (aux limites de la précision `float32` et du PRNG près) |
| **Amplitude crête** | Bornée par construction (ex. $\pm 2\sqrt{3} \approx \pm 3,46$ pour $K = 4$ ; $\pm 6$ pour $K = 12$) | Non bornée en théorie ; pics réguliers autour de $\pm 3\sigma$ à $\pm 4\sigma$, plus rares au-delà |
| **Reproductibilité** | Excellente inter-plateformes (pas de dépendance à la libm) | Sensible aux légères variations d'implémentation de `log`/`cos`/`sin` selon la plateforme |

### Impact sur le *headroom* et la chaîne de synthèse

* **Facteur de crête accru** : contrairement au bruit uniforme borné à $\pm 1,732$, une gaussienne à $\text{RMS} = 1$ présente régulièrement des excursions à $\pm 3,0$ ou $\pm 4,0$. Le *headroom* nécessaire avant conversion entière augmente donc d'environ **5 à 7 dB** par rapport à la source uniforme.
* **Interaction avec les formants** : en amont de la cascade $H_3(H_2(H_1(\dots)))$, ces crêtes rares peuvent provoquer des saturations ponctuelles (clics audibles sur les fricatives, aspirations ou attaques d'occlusives) si aucune marge fixe ni limitation douce n'est prévue en sortie.
* **Recommandation pour la spécification** : conserver la loi **uniforme** comme comportement de référence par défaut. Si un mode gaussien est activé, privilégier le **TCL ($K = 4$)** pour un prototype léger et borné, ou accompagner **Box-Muller** d'une réserve de dynamique dédiée et d'un écrêtage doux (*soft clipping*) en aval de la cascade.
