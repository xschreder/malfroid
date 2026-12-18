# Frais d'expédition facturés deux fois (commandes sur deux boutiques) — 18/12/2026

## Constat

Quand une commande contient des articles en stock dans deux boutiques différentes (Ternes et Bac),
le client paie un tarif par boutique d'expédition.

| Commande | Boutiques | Relais express facturé |
|---|---|---|
| #5876 | Ternes + Bac | 20 € |
| #5901 | Ternes + Bac | 20 € |
| commandes d'une seule boutique | une | 10 € |

## Tests du 18/12 (simulation `draftOrderCalculate`, Limoges 87000, aucune commande créée)

| Panier | Tarifs Chronopost (profil général) | Tarifs fixes 10 € / 15 € (profil de test) |
|---|---|---|
| un article, une boutique | relais 10 €, domicile 15 € | relais 10 €, domicile 15 € |
| deux articles, Ternes + Bac | relais 20 €, domicile 30 € | relais 20 €, domicile 30 € |

- Les 3 boutiques sont déjà dans le même groupe d'emplacements du profil général : ce n'est pas la cause.
- Ce n'est pas l'application Chronopost non plus : des tarifs fixes doublent de la même façon.
- C'est le fonctionnement actuel de Shopify (expédition « par profil produit ») : un tarif par lieu
  d'expédition, additionnés au paiement.
- Le profil et les 2 produits de test (brouillons) ont été supprimés après les tests.
- Le calculateur public du site (`/cart/async_shipping_rates.json`) ne renvoie aucun tarif avec
  Chronopost : la simulation passe par l'admin.

## Solution

**Expédition par marché** (market-driven shipping) : Shopify ouvre l'activation aux marchands depuis le
01/10/2026 et la rend obligatoire au 01/07/2027. Dans une même option de livraison, quand plusieurs
tarifs s'appliquent, Shopify facture le plus élevé au lieu de les additionner. Malfroid ne l'a pas
encore (`shop.features.marketDrivenShipping = false`).

Points à vérifier avant d'activer :
- compatibilité de l'application Chronopost (tarifs calculés par le transporteur) ;
- les tarifs se configurent alors par marché (France, UE, Export…), plus dans les profils de livraison ;
- tester une commande sur deux boutiques juste après l'activation.

En attendant : rembourser la part de livraison en trop, ou rapatrier la paire et expédier d'une
seule boutique.
