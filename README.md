# Bugnon — circuits logiques en 3D

Visualisations 3D interactives pour le cours d'architecture des ordinateurs : on bascule des interrupteurs et on voit le signal traverser les portes logiques.

**Démo en ligne :** https://emmanuelcazzato.github.io/bugnon/

| Page | Contenu |
|---|---|
| [`index.html`](index.html) | page d'accueil qui mène aux deux animations |
| [`alarme-nasa.html`](alarme-nasa.html) | **Alarme de la base martienne** : l'activité « Vous êtes ingénieur·e à la NASA » |
| [`additionneurs.html`](additionneurs.html) | **Additionneurs binaires** : demi-additionneur, additionneur complet, additionneur 4 bits |

## Alarme de la base martienne

Sept capteurs (A à G) et une alarme S. Le circuit à construire est :

```
S = A OU (C ET NON B) OU (F ET NON D) OU (F ET NON E) OU NON G
```

- **Explication pas à pas (13 étapes)** : le circuit se construit condition par condition (1 = la phrase est vraie, traduction des négations, pourquoi OU, priorité du ET, scénario testé bloc par bloc, piège de la base vide, simplification avec la distributivité et De Morgan).
- **Simulation libre** : on change les capteurs et on observe le signal, avec des scénarios prêts.
- **Défi** : le circuit est caché, l'élève prédit si l'alarme va sonner, puis le circuit apparaît.

Raccourcis : `A` … `G` changer un capteur · `←` `→` étapes · `R` recentrer · `V` vue complète.

## Additionneurs binaires

| Onglet | Circuit |
|---|---|
| 1 | **Demi-additionneur** : `S = A ⊕ B` (XOR), `C = A · B` (AND) |
| 2 | **Additionneur complet** : deux demi-additionneurs + une porte OR |
| 3 | **Additionneur 4 bits** : quatre additionneurs complets en chaîne, la retenue se propage de colonne en colonne |

Table de vérité cliquable, addition posée, exemples et parcours automatique pour les démonstrations.

Raccourcis : `A` `B` `C` basculer les entrées (en 4 bits : `A` / `B` ajoutent 1) · `1` `2` `3` changer de circuit · `O` vue d'ensemble · `R` recentrer · `Espace` parcours automatique.

## Conventions

- **fil orange = 1**, **fil gris foncé = 0**, sortie verte = 1, gyrophare rouge = alarme ;
- un point sur un fil = fils reliés ; un petit pont = fils qui se croisent **sans** être reliés ;
- chaque porte a un petit délai de propagation : on voit le temps nécessaire au signal pour traverser le circuit.

## Technique

Fichiers HTML autonomes, [Three.js](https://threejs.org) r187 chargé depuis jsDelivr (connexion internet nécessaire). Aucune installation : il suffit d'ouvrir les fichiers dans un navigateur récent.
