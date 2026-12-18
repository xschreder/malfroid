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

## Solution (aide Shopify « What's changing with shipping », lue le 18/12)

L'expédition par marché seule ne suffit pas : les tarifs calculés par un transporteur ou une
application (Chronopost) restent « calculés pour chaque envoi et additionnés ». Seuls les tarifs
**fixes** d'une même option de livraison sont regroupés : Shopify facture le plus élevé, les autres
colis apparaissent « Inclus ».

Il faut donc :
1. Passer à l'expédition par marché : Paramètres > Expédition et livraison > **Mettre à niveau**
   (bouton présent seulement si la boutique y a accès, accès progressif). Les profils sont convertis
   automatiquement, les regroupements de produits deviennent des collections non publiées « [Shipping] … ».
2. Dans le marché France, créer des options à **tarif fixe** portant le même nom que les tarifs
   Chronopost actuels (relais express 10 €, domicile express 15 €), puis désactiver les tarifs
   calculés de l'application Chronopost pour ce marché.
3. Vérifier que l'application Chronopost crée toujours la bonne étiquette (relais ou domicile)
   à partir d'un tarif fixe, sur une commande test.
4. Commande test sur deux boutiques : un seul tarif doit être facturé.

Retour arrière : Paramètres > Expédition et livraison > **Revenir en arrière**, avec un motif.
Possible jusqu'au 01/07/2027. Restaure la configuration d'avant et supprime définitivement les
changements faits après la mise à niveau, ainsi que les collections « [Shipping] » créées.

Malfroid n'est pas encore passé à l'expédition par marché (`shop.features.marketDrivenShipping = false`).

En attendant : rembourser la part de livraison en trop, ou rapatrier la paire et expédier d'une
seule boutique.
