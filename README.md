# Synthèse vocale embarquée

Prototype de documentation pour une synthèse vocale compacte destinée aux systèmes embarqués.

Le projet étudie une approche source–filtre où des trames codées représentent les caractéristiques vocales nécessaires pour reconstruire un signal audio. Dans ce modèle, chaque trame de 128 bits décrit une période de 10 ms à partir d'une fréquence fondamentale, d'un gain, d'un taux de voisement, de formants, de bruit et d'une enveloppe temporelle.

À 16 kHz, chaque trame correspond à 160 échantillons et le débit utile est de 12,8 kbit/s.

## État du projet

Ce dépôt contient actuellement une spécification technique et des modèles mathématiques. Il ne contient pas encore d'implémentation exécutable, d'encodeur ou de décodeur.

## Documentation

- [Format des trames et modèle de synthèse](docs/SPECIFICATION.md)

La spécification couvre notamment :

- le format binaire des trames de 128 bits ;
- la relinéarisation des paramètres ;
- le générateur d'excitation glottique ;
- l'enveloppe temporelle de 10 ms ;
- les filtres résonants de formants ;
- l'interpolation entre trames.

## Principe

Le synthétiseur est organisé autour d'un modèle source–filtre :

1. une excitation périodique ou bruitée produit la source ;
2. une enveloppe contrôle l'énergie sur chaque trame ;
3. trois filtres résonants modélisent les formants ;
4. les paramètres sont interpolés entre trames pour éviter les discontinuités.

## Pistes suivantes

- définir les huit tables glottiques normalisées ;
- implémenter un décodeur de référence ;
- ajouter des exemples de trames et des mesures audio ;
- tester la qualité, la latence et l'empreinte mémoire ;
- fournir éventuellement un encodeur ou un format de phonèmes.

## Licence

Ce projet est distribué sous licence [MIT](LICENSE).
