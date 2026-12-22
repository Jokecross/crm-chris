# À compléter — CRM de Chris

> **22/12/2026.** Copie du CRM de l'Académie AVI. Entrée **gratuite** : pas d'onglet Opt-in,
> le lead arrive dans les Leads du jour et un sales l'appelle. Tout ce qui parle ci-dessous de
> Whop et d'un accès payé décrit le mode payant, qui reste disponible.

## Branchements (rien n'est en ligne, aucun projet Supabase créé : accord de Martin requis)
- [x] **Projet Supabase de Chris** créé le 22/12 : « chris-bot-trading », ref `awvntyjunjbxfcivqdoq`, eu-west-3 (Paris). Installé (4 morceaux vérifiés identiques à une installation locale), 5 admins (Martin, Mathis, Hugo, Atef, Chris — `prenom.admin@loseless.agency`, mots de passe dans `scripts/comptes.csv`), 30 vidéos déposées, formulaire testé en vrai (lead test effacé). Pour mémoire, l’ordre : `supabase/INSTALLATION.sql`
      (ou `scripts/installation-a-coller.sql`, régénéré par `bash scripts/generer-a-coller.sh`)
      dans le SQL Editor, puis `~/Espace Membre Chris/scripts/base-chris.sql` et
      `scripts/contenu-chris.sql` (dans cet ordre, à rejouer après chaque INSTALLATION).
      Désactiver « Allow new users to sign up ».
- [ ] `SUPABASE_URL` et `SUPABASE_ANON` en haut du script d'`index.html` `[À FOURNIR]` (vides).
- [ ] `SUPABASE_URL` et `SUPABASE_ANON_KEY` dans `rapport.html` `[À FOURNIR]` (vides).
- [ ] Les mêmes dans la page de vente et dans le `.env` de l'espace membre.
- [ ] `ESPACE_URL` dans `index.html` : l'adresse de l'espace membre une fois en ligne `[À FOURNIR]`.
      Tant qu'elle est vide, le CRM ne fabrique pas de lien d'accès.
- [ ] Adresse du CRM (domaine Vercel) `[À FOURNIR]`, pour le lien du rapport.
- [ ] Clé du rapport : `node scripts/cle-rapport.mjs`, puis la ligne SQL affichée.
- [ ] Après les essais : `supabase/remise-a-zero.sql`.

## Suivi Meta (pixel + API Conversions)
- [ ] Fonction `supabase/functions/meta-vente` à déployer (Verify JWT activé) ; les colonnes
      `meta_vente_*` sont dans INSTALLATION.sql. À chaque vente enregistrée, le CRM l'appelle : la vraie valeur de la
      vente part à Meta en « Purchase ». Les admins voient l'état sur la fiche.
- [ ] Secrets Supabase (Edge Functions → Secrets) : `META_PIXEL_ID` et `META_CAPI_TOKEN`
      `[À FOURNIR]`. Tant qu'ils manquent, la fonction ne fait rien ; dès qu'ils sont là, les ventes
      des 7 derniers jours partent au prochain enregistrement.
- [ ] Devise : `USD` par défaut. Si les ventes sont dans une autre devise, ajouter le secret
      `META_DEVISE` = `CAD`.
- [ ] Même identifiant de pixel dans `Page de vente/reglages.js` → `PIXELS.meta`.

## Paiement Whop (19,99 €)
- [ ] Plan Whop : aucun (entrée gratuite). À renseigner seulement si l'entrée devient payante.
- [ ] Déployer `supabase/functions/whop-webhook` (Verify JWT **désactivé**), secret
      `WHOP_WEBHOOK_SECRET` `[À FOURNIR : ws_… donné par Whop]`.
- [ ] Dans Whop : webhook `payment.succeeded` → `https://<projet>.supabase.co/functions/v1/whop-webhook`.
- [ ] Facultatif : `META_PIXEL_ID` + `META_CAPI_TOKEN` pour envoyer l'achat à Meta côté serveur
      (même identifiant d'événement `paye-<lead>` que le pixel de la page).
- [ ] Un vrai paiement de test : le lead doit passer d'Opt-in aux Leads du jour, pastille
      « Payé 19,99 € », et la page merci afficher « Paiement confirmé ».
- [ ] Les remboursements Whop ne sont pas suivis par le CRM (le lead reste « payé »).

## L'offre
- [x] Prix et commissions des abonnements : prix d'ACE (07/12), commissions fixes par vente
      décidées par Martin le 20/12 : Mensuel Builder 200 $ → 15 $, Annuel Starter 250 $ → 20 $,
      Annuel Builder 475 $ → 50 $ (table `tarifs_offres`, colonne `commission_fixe`, qui remplace prix × taux). Pour en changer, dans le SQL Editor :
      ```sql
      update public.tarifs_offres set prix = 200, commission_fixe = 15 where statut = 'monthly';
      update public.leads set cash_collecte = cash_collecte where status::text in ('monthly','yearly','yearly_builder');
      ```
      Le CRM relit ces valeurs à la connexion. Si les noms des offres changent, les libellés
      sont dans `STATUTS` (index.html) et `tarifs_offres.libelle`.
- [ ] **Date de l'appel réservé** : l'élève réserve son appel de lancement sur la page merci,
      juste après le paiement. Le CRM affiche seulement « Appel de lancement à passer ». Pour
      y voir la date, il faudrait que l'outil de réservation écrive `leads.rdv_at` (comme sur
      Sirius) : pas construit, à décider.
- [ ] À DÉCIDER : prix et commissions des 3 abonnements (repris d'AVI : 200 $ / 250 $ / 475 $,
      commissions 15 / 20 / 50 $) et la répartition des 30 modules par formule (provisoire dans
      l'espace membre : Mensuel 1-11, Annuel 1-21, Annuel Builder 1-30).
- [ ] Parcours 7 jours : vidéos des jours 1 à 7 posées dans l'espace membre ; pas de prompts
      fournis par Chris pour l'instant (titres et résumés modifiables dans le back-office).
- [ ] Offre d'accompagnement de fin de programme (`prochaines_etapes`, éteinte) `[À COMPLÉTER]`.
- [ ] Devise : les abonnements s'affichent en $ (comme le modèle), l'accès en €. À confirmer.

## L'équipe
- [ ] Setters `[À FOURNIR : prénoms et adresses e-mail]` → `scripts/equipe.json` (copie de
      `equipe.exemple.json`, hors git).
- [ ] Administrateurs `[À FOURNIR : qui]` → `node scripts/creer-comptes.mjs` une fois la base créée (mots de passe dans `scripts/comptes.csv`, hors git). Admin du CRM = admin de l'espace membre.
- [ ] Horaires des setters `[À FOURNIR]` (la page merci annonce « on t'appelle dans les 10 minutes »).
- [ ] Un compte en vue réduite pour le client (onglets choisis) ? → `staff.vues`.

## Réglages du CRM (index.html)
- [ ] Récompenses du classement `[À FOURNIR]` → `RECOMPENSES` (vide = le bloc ne s'affiche pas).
- [ ] Seuils des cartes de taux (55 % de closing, 65 % de connection rate, repris tels quels) à confirmer.

## À décider
- [ ] Les chiffres (Leads du jour, Sources, rapport) ne comptent que les leads **payés**
      (vivier `formulaire`) ; les opt-in non payés n'ont que leur onglet. Faut-il un taux
      « formulaire → paiement » dans Sources ?
- [ ] Les opt-in ne sont pas répartis automatiquement : chacun prend ceux qu'il relance.
- [ ] **Alertes Slack** : laquelle veut-on (lead payé non pris au bout de 10 min ?) `[À FOURNIR]`.
- [ ] Durée de conservation des leads et des enregistrements d'appels (page légale), région
      du projet Supabase.
