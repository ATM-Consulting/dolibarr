ChangeLogKali 

##BACKPORT
(PR#N°PR - Intitulé) 
(A supprimer de la liste lors de la prochaine MDV) 
PR#32662 - Allow global search on services list
PR#40082 - Adding Extrafields on invoice rec line creation
PR#40049 - Adding conf MAIN_SHOW_TECHNICAL_ID on contractline list
PR#40041 - NB_REC_FACT_CUSTOMER_GEN_BY_CALL
PR#39062 - Add possibility to add contact on API ticket creation
PR#41643 - Shipment and reception cards show one line per lot/serial with a show/hide toggle, like the product stock tab (T260251)
PR#43074 - Sanitize ticket messages on the ticket public interface (T260272)
PR#43195 - Quadratic update_price when generating a supplier invoice from a template (T250214)
PR#43233 - A link extrafield left empty was stored as 0 instead of NULL (T250214)
PR#43290 - A chkbxlst extrafield filtered on $ID$ broke the search input of list views (T250214)
PR#43306 - A link extrafield to a category showed a bad setup error instead of its combo (T250214)
PR#41087 - Hook printFieldListSearchParam on the reception list (TK2609-5362)
PR#39793 - Hook getShippableInfos to let a module replace the order shippability computation (T260145)
PR#42764 - API contracts: activate a line answers 404/403 for an unknown or foreign line, keeps the planned end date and answers 500 with the errors on failure (T250214)
PR#42832 - API contracts: unactivate a line answers 404/403 for an unknown or foreign line and 500 with the errors on failure (T250214)
PR#44207 - Password reset email is no longer sent to a disabled user (T260284)
PR#43100 - Accountancy code can't be saved on a thirdparty whose customer/supplier code uses an old numbering mask (T260273)
PR#43099 - Supplier invoice: new $skip_update_price option of updateline() to recompute the invoice totals once after a loop on lines (T260311)
PR#43000 PR#43496 - API tickets: PUT refuses status and assignment changes and closed tickets (T260279)
PR#42068 PR#43495 - API tickets: new routes POST {id}/close and POST {id}/assign (T260279)
PR#44236 - API tickets: PUT sets oldcopy before updating the ticket (T260279)


## SPÉ KOESIO 
(N°Commit - Intitulé)
d1fd2057335 - API contrats : PUT d'une ligne ne modifie que les champs envoyés et accepte les dates ISO 8601 (report v17)
837b2f894fb - API contrats : PUT d'une ligne la déplace vers le contrat fk_contrat envoyé, 404/403 si contrat cible inconnu ou interdit (report v17) (T260312)
fb00fbd0b5e - fire TICKET_CREATE so the creation notification reaches the ticket contacts
cbdaaea84ab - Suppression de l'envoi automatique au tiers du ticket
fbde090e43db98684e83d96bc8db51fcb0904949 - Limite mémoire relevée à 2048 Mo
2897cb7ad87a63089b48ad5298031475ad48213d - TVA du vendeur et non du client sur un contrat fournisseur
a1428b79cf0 - Génération anticipée des factures récurrentes
369607840b9 - Hide edit button when date_compta is not empty
8b370a68c01 - La colonne stock des lignes de commande utilise le verdict par ligne du hook getShippableInfos (T260145)
060f6d221fe - insertExtraFields ne vide plus un extrafield link dont l'id est introuvable (fk_last_invoice) (T260197)
b200f586161 - Bouton Modifier de la facture fournisseur masqué si date_compta est non vide (et plus seulement non définie)
b200f586161 - Bloc « Lier à » masqué sur la facture fournisseur
b200f586161 - Lignes jamais pré-cochées dans la liste des services de contrat
b200f586161 - Date de création affichée sur la fiche lot/série
b200f586161 - Contrôle du code client désactivé dans Societe::verify()
a7986c67f67 - API setup : dictionnaire des modes de paiement lisible sans droit propale, commande ou facture (report v17, T250214)
8dfefe62ae0 - Modèles de facture : code du prélèvement PRV au lieu de PRE pour le compte bancaire à débiter (report v17, T250214)
69b721c6420 - Facture fournisseur : TVA ou remise pour toutes les lignes en une transaction, update_price() une seule fois après la boucle (T260311)
