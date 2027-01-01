# Projet de Synthèse vocale embarquée

Projet de synthèse vocale (plus proche d'une compression que d'une réelle synthèse). L'idée étant de stocker des trames afin de faire produire des mots, des groupes ou des phrases.

On fige une trame de 128 bits toutes les 10 ms, soit 12,8 kbit/s, décodée en 160 échantillons à 16 kHz. Le modèle est source–filtre : une source glottique périodique ou bruitée est générée, multipliée par une enveloppe d’énergie, puis passée dans trois filtres résonants correspondant aux formants.

## 1. Format binaire de la trame

| Champ	                    | Bits	| Domaine décodé                                                |
|---------------------------|-------|---------------------------------------------------------------|
| Type de trame	            |    3	| silence, voisé, bruité, mixte, occlusive, aspiration, réservé |
| F0                        |    9	| 60–500 Hz, logarithmique                                      |
| Gain global	            |    8	| −60 à +6 dB                                                   |
| Taux de voisement         |    5	| 0–1                                                           |
| Index de source glottique |    3	| 8 formes de table                                             |
| $F_1$                     |    9	| 200–1200 Hz                                                   | 
| $F_2 − F_1$               |    9	| 300–2500 Hz                                                   |
| $F_3 − F_2$               |    8	| 300–3000 Hz                                                   |
| Largeur $B_1$             |    5	| 40–400 Hz                                                     |
| Largeur $B_2$             |    5	| 50–500 Hz                                                     |
| Largeur $B_3$             |    5	| 80–700 Hz                                                     |
| Bruit grave	            |    5	| −60 à 0 dB                                                    |
| Bruit médium	            |    5	| −60 à 0 dB                                                    |
| Bruit aigu	            |    5	| −60 à 0 dB                                                    |
| Enveloppe temporelle      |  	16	| quatre niveaux de −24 à +6 dB                                 |
| Nasalité / anti-formant   |	 5	| 0–1                                                           |
| Réserve / contrôle	    |    5	| extension future                                              |
| **Total :**               |  128  |                                                               | 

Les champs F2−F1 et F3−F2 garantissent l’ordre des formants après reconstruction :

$F_2 = F_1 + Δ_21$

$F_3 = F_2 + Δ_32$

Le décodeur rejette ou borne toute valeur donnant F3 ≥ 7000 Hz.

## 2. Relinéarisation des champs

Pour un champ entier q sur N bits :

$u = { q \over {2^N − 1} }$
    
où $u ∈ [0,1]$. Les valeurs d’entrée des composants sont ensuite des `float32`.

**Fréquence fondamentale**

$F_0 = 60 · \left( {500 \over 60} \right)^u$

Pour une trame non voisée, $F_0$ est ignoré.

**Gain en décibels**

$G_{dB} = −60 + 66u$

Puis le gain linéaire transmis au générateur vaut :

$A_G = 10^{G_{dB} / 20}$

**Taux de voisement**

$v = u$

L’excitation est :

$e[n] = v e_{glotte}[n] + (1−v) e_{bruit}[n]$

avec une normalisation d’énergie après mélange.

**Formants**

Pour chaque fréquence ou écart :

$F = F_{min} + (F_{max} - F_{min})u$

Les fréquences sont linéaires dans ce prototype, car les écarts ordonnés sont plus importants que la perception logarithmique ici.

**Largeurs de bande**

Les largeurs sont relinéarisées logarithmiquement :

B
=
B
min
(
B
max
B
min
)
u
Cela donne une résolution plus utile pour les résonances étroites.

Niveaux de bruit
N
d
B
=
−
60
u
puis :

A
N
=
10
N
d
B
/
20
3. Générateur de fréquence
Le générateur conserve une phase continue entre les trames :

ϕ
[
n
+
1
]
=
ϕ
[
n
]
+
F
0
f
s
avec 
f
s
=
16000
 Hz et 
ϕ
∈
[
0
,
1
)
.

La position dans la table glottique est :

p
[
n
]
=
128
ϕ
[
n
]
La valeur est obtenue par interpolation linéaire entre deux entrées de table. La table contient 128 échantillons normalisés par période, et l’index de source sélectionne une forme parmi huit : douce, normale, tendue, soufflée, brillante, faible, crépitante ou synthétique.

La table doit être band-limitée ou filtrée, car une onde carrée ou en dent de scie non limitée produit de l’aliasing. Les codeurs vocaux classiques séparent également excitation, prédiction et gains plutôt que de transmettre directement les échantillons audio. 
seas.ucla.edu
seas.ucla.edu
+1

4. Enveloppe temporelle sur 10 ms
Les 16 bits contiennent quatre niveaux de 4 bits :

E
0
,
E
1
,
E
2
,
E
3
Chaque niveau est converti en décibels :

L
i
=
−
24
+
30
E
i
15
Puis en amplitude :

a
i
=
10
L
i
/
20
Pour l’échantillon 
n
, avec 
x
=
n
/
159
, on interpole linéairement entre les deux points voisins dans le domaine dB, puis on reconvertit en amplitude. Cela permet de représenter attaque, relâchement et transitions sans stocker 160 amplitudes.

5. Filtres de formants
Chaque formant est un biquad résonant :

H
i
(
z
)
=
1
−
r
i
1
−
2
r
i
cos
(
ω
i
)
z
−
1
+
r
i
2
z
−
2
avec :

ω
i
=
2
π
F
i
f
s
et :

r
i
=
e
−
π
B
i
/
f
s
Le signal final est :

y
[
n
]
=
A
G
a
[
n
]
H
3
(
H
2
(
H
1
(
e
[
n
]
)
)
)
+
y
n
a
s
a
l
[
n
]
Le bruit est généré par un PRNG déterministe, séparé en trois bandes, puis pondéré par les trois niveaux de bruit. La nasalité ajoute un anti-formant optionnel ; à zéro, cette branche est désactivée.

6. Interpolation entre trames
Tous les paramètres continus sont interpolés sur les 160 échantillons :

F
0
 dans 
log
(
F
0
)
 ;

gain et bruit en dB ;

formants et largeurs en valeur linéaire ;

taux de voisement linéaire ;

index de table glottique discret, changé uniquement à la frontière de trame.

Cette séparation évite les sauts de hauteur et de gain, tout en conservant un décodeur simple. La prochaine étape utile est de définir les huit tables glottiques et leurs contraintes d’énergie RMS.
