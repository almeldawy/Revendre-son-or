# Revendre son or

Site (application web installable) pour préparer la revente de pièces et de lingotins d'or en France :

- **Comparatif** des pièces et lingotins : prix d'achat, de rachat, prime et écart, ajustés au cours du jour.
- **Simulateur d'impôt** : taxe forfaitaire (11,5 % du prix de vente) ou régime des plus-values (36,2 % avec abattement de 5 % par an dès la 3e année, exonération après 22 ans).
- **Quand vendre ?** : cours nécessaire pour récupérer sa mise et net selon le cours et la durée de détention.
- **Mon coffre** : suivi de ses achats, valeur actuelle, impôt et net.
- **Zakât** : total d'or pur détenu, comparaison au nisab (85 g) et montant de 2,5 %.
- **Quoi vendre en premier**, **comparaison des offres de rachat**, **bijoux** (6,5 %, exonération jusqu'à 5 000 €), checklist et graphique du cours sur 12 mois.

Toutes les données restent sur l'appareil (stockage local), avec export et import d'un fichier de sauvegarde. Fonctionne hors ligne une fois installé.

## Mettre à jour

La mise en forme est dans `style.css`. Les taux et les tarifs du négociant sont regroupés en haut du script de `index.html` (`TAUX_TMP`, `TAUX_PV`, `DATE_TARIFS`, tableau `D`…). Le tableau « Quel régime choisir » se recalcule tout seul.

Après une modification, changez le nom du cache dans `sw.js` (`or-v3` → `or-v4`) pour que les appareils déjà installés récupèrent la nouvelle version.

## Avertissement

Site informatif, qui ne remplace pas un conseil fiscal : vérifiez les règles sur impots.gouv.fr avant de vendre.

Polices Fraunces et Manrope (licence SIL Open Font License), hébergées dans `fonts/`.
