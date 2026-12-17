# CHANGELOG 23.0 Le-Dauphin FOR [DOLIBARR ERP CRM](https://www.dolibarr.org)

* 17/12/2026 *
- FIX : DA029385 la plage « 2 ans avant, 20 ans après la date affichée » faisait sauter l'année de 15 ans à chaque clic
  quand la liste se dépliait sous la souris (elle se recentrait sur l'année choisie) : plage fixe de l'an dernier
  à dans 10 ans (12 années), option yearRange de htdocs/product/stock/tpl/stockcorrection.tpl.php.
  PR : https://github.com/ATM-Consulting/dolibarr/pull/906
- FIX : DA029385 la liste des années du calendrier des dates limites (DLC/DDM) de « Corriger le stock » allait de
  100 ans en arrière à 100 ans en avant : htdocs/product/stock/tpl/stockcorrection.tpl.php la limite à 2 ans
  avant et 20 ans après la date affichée (option yearRange du calendrier). Spécifique client, aucun équivalent en amont.
  PR : https://github.com/ATM-Consulting/dolibarr/pull/904

* 26/11/2026 *
- FIX : DA029243 un OF produit pouvait être rouvert puis remis en brouillon, ses lignes consommées et produites
  gardant leurs mouvements de stock : Mo::setDraft() et Mo::createProduction() refusent désormais, bouton
  « Retour en brouillon » grisé. Backport de Dolibarr/dolibarr#41621 (2682ada6bb7, sur 23.0 après la 23.0.4),
  plus la clé ErrorMoConsumptionOrProductionStarted dans htdocs/langs/fr_FR/mrp.lang.
  À supprimer à la prochaine mise à jour 23.0.x qui contient ce correctif.

* 19/11/2026 *
- FIX : unité imprimée en libellé long (« Kilogramme ») sur le PDF d'expédition espadon, trop large pour
  la colonne : htdocs/core/modules/expedition/doc/pdf_espadon.modules.php imprime le libellé court via
  pdf_getlineunit(), comme tous les autres modèles PDF. Backport de Dolibarr/dolibarr#43192 (bloc BACKPORT),
  à supprimer une fois cette PR mergée en amont.

* 13/11/2026 *
- FIX : TK2308-5310 quantité d'un lot inférieure à 1 imprimée « 0 » sur le PDF d'expédition (et dans la
  description des lots d'une ligne de facture créée depuis une expédition) : printQty passe de %d à %s
  dans htdocs/langs/en_US et fr_FR/productbatch.lang. Les autres langues gardent %d.
  À supprimer quand printQty est en %s en amont (Dolibarr develop est toujours en %d au 13/11/2026).

* 02/09/2026 *
- FIX : DA025138 filtre catégorie "aucune" (-1) non neutralisé sur le CA fournisseur par produit/service.
  Seule spé 14.0_ledauphin non reprise par le standard 23.0 ; alignée sur le pattern déjà
  appliqué en standard dans casoc.php et supplier_turnover_by_thirdparty.php.
  À supprimer dès que le correctif est accepté en amont sur la branche 23.0 de Dolibarr.
