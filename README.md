# SKY RECHARGE — Documentation technique

Plateforme de vente de crédits téléphoniques et de forfaits Internet, d'abord en RDC (Airtel, Orange, Vodacom, Africell), avec l'extension vers le Cameroun, le Congo, le Gabon, le Tchad et la Centrafrique déjà préparée.

Propriétaire : **victoralema86@gmail.com**

---

## 1. État actuel

| Élément | État |
|---|---|
| Code complet (backend, base de données, interface, administration) | ✅ Terminé |
| Tests automatiques (32 scénarios × 2 bases : SQLite locale et Turso) | ✅ 64/64 réussis |
| Test visuel sur téléphone (iPhone) et ordinateur | ✅ Aucune erreur, pas de débordement d'écran |
| Mise en ligne **gratuite** (Render + Turso + cron-job.org) | ⏳ 3 comptes gratuits à créer, sans carte bancaire pour Turso (section 4, environ 25 min) |
| Fournisseur de recharges (Reloadly) | ⏳ Compte et clés à créer (section 5) |
| Paiement Mobile Money des recharges (FlexPay) | ⏳ Contrat marchand à signer (section 6) |
| Paiement Premium sur votre numéro +243 974 551 750 | ✅ Fonctionne dès la mise en ligne (vérification manuelle) |
| E-mails (confirmation, reçus) | ⏳ Clé Brevo gratuite à créer (section 7) |

Tant qu'un fournisseur n'est pas connecté, le site **n'affiche aucune offre** et **ne permet aucun paiement**. Rien n'est simulé ou inventé.

---

## 2. Fonctionnalités

**Client** : accueil, inscription, connexion, mot de passe oublié, achat de forfaits, achat de crédit, tarifs, Premium, historique, profil, assistance, suivi de commande en temps réel, reçu téléchargeable et imprimable, notifications, parrainage avec partage WhatsApp, bouton WhatsApp. L'application s'installe sur l'écran d'accueil du téléphone.

**Parcours** : pays → opérateur → offre → numéro → confirmation → paiement Mobile Money (validation par code PIN) → vérification du paiement par le serveur auprès du prestataire → recharge envoyée automatiquement → notification, reçu et e-mail.

**Compte gratuit / Premium**
- Gratuit : nombre de commandes par jour limité (3 par défaut, modifiable).
- Premium : commandes illimitées, historique complet avec filtres, totaux et export, codes promo exclusifs. Tarifs : 4 USD par semaine, 15 USD par mois, 99 USD par an (modifiables).
- Essai gratuit de 4 minutes, une seule fois par compte, avec un compteur visible en haut de l'écran.
- La limite s'applique uniquement **avant** le paiement : une recharge payée est toujours livrée.

**Paiement Premium** (selon votre cahier des charges)
1. Le client choisit une formule. Le site affiche le montant et le numéro Mobile Money **+243 974 551 750**.
2. Le client paie, puis saisit la référence de la transaction et le numéro qui a payé.
3. Dans **Administration → Paiements Premium**, vous cliquez « Vérifier ». Vous retrouvez la transaction sur **votre relevé Mobile Money**, saisissez le montant réellement reçu et cochez « J'ai vu cette transaction ».
4. Premium est activé automatiquement et le client reçoit une notification et un e-mail.

Protections : une référence ne peut être soumise qu'une fois. L'activation est refusée si la case n'est pas cochée ou si le montant reçu est inférieur au prix. Une capture d'écran ne suffit jamais.

**Administration** (onglets)
- Vue d'ensemble : objectif de 100 USD par semaine, CA et bénéfice net séparés (jour, semaine, mois, total), graphiques sur 14 jours et 8 semaines, clients, conversion, parrains, solde fournisseur.
- Commandes et Échecs : avec les actions Relancer, Marquer livré et Remboursé.
- Paiements.
- Paiements Premium.
- Abonnements : suspendre ou réactiver.
- Utilisateurs : suspendre ou réactiver.
- Opérateurs et marges : synchronisation, activation, marge globale, par opérateur ou par offre.
- Promotions.
- Paramètres : WhatsApp, numéro Mobile Money, tarifs Premium, limite gratuite, marges, frais, objectif.
- Rapports CSV et sauvegarde.
- Journal des opérations.

**Tarification** : prix de vente = prix d'achat fournisseur × (1 + marge), arrondi au 0,05 USD supérieur. Les prix d'achat viennent uniquement de l'API du fournisseur. Une promotion ne fait jamais descendre le prix sous le prix d'achat.
**Bénéfice net** = CA des recharges livrées − prix d'achat − frais de paiement (pourcentage réglable), + revenus Premium.

---

## 3. Architecture

- **Node.js 22**, sans aucune dépendance externe. Le serveur HTTP, SQLite et la cryptographie sont fournis par Node lui-même : il n'y a rien à installer et peu de risques liés à des paquets tiers.
- **Base de données**, avec le même code SQL dans les deux cas :
  - **Turso** (SQLite hébergé, gratuit), utilisé dès que `TURSO_DATABASE_URL` est défini. Le serveur lui parle directement par son API HTTP, sans bibliothèque. Turso conserve un historique de 1 jour (restauration à un instant donné). L'admin peut télécharger un export complet (JSON) à tout moment.
  - **Fichier SQLite local** dans `DATA_DIR` si Turso n'est pas configuré (pour un VPS ou un disque persistant). Une sauvegarde automatique est faite chaque jour et les 14 dernières sont conservées.
- **Interface** : application web sans framework (`public/`), légère pour les connexions mobiles lentes.

```
server.js                 routes API, sécurité, tâches de fond, sauvegardes
src/config.js             configuration (variables d'environnement uniquement)
src/db.js                 moteurs SQLite local / Turso HTTP, schéma, paramètres, journal, export
src/services/auth.js      comptes, sessions, vérification e-mail, essai Premium
src/services/catalog.js   synchro fournisseur, marges, prix de vente
src/services/orders.js    commandes, paiement, recharge, nouvelles tentatives, remboursements, reçus
src/services/premium.js   abonnements et vérification des paiements Premium
src/services/stats.js     CA, bénéfices, objectif, conversion
src/providers/            Reloadly, FlexPay, Brevo (+ faux fournisseurs réservés aux tests)
public/                   interface (index.html, app.js, styles.css)
test/e2e.test.js          tests de bout en bout
test/fake-turso.js        faux serveur Turso (protocole HTTP) pour tester sans réseau
```

**États d'une commande** : `awaiting_payment` → `payment_pending` → `paid` → `processing` → `delivered`. En cas de problème :
- `payment_failed` : paiement refusé ou délai dépassé. Le serveur revérifie encore pendant 24 h en cas de paiement tardif.
- `retry` : refus explicite du fournisseur. Nouvelle tentative après 2 min, puis 4 min, jusqu'au nombre maximal réglé.
- `needs_review` : résultat inconnu (coupure réseau). **Aucune nouvelle tentative automatique**, pour ne jamais livrer deux fois. Vous vérifiez dans Reloadly, puis vous cliquez « Livré » ou « Relancer ».
- `refund_pending` → `refunded` : vous renvoyez l'argent au numéro payeur par Mobile Money, puis vous saisissez la référence. Le client est notifié.

**Sécurité**
- Mots de passe hachés (scrypt). Sessions avec cookie HttpOnly, SameSite et Secure.
- Admin réservé à `ADMIN_EMAIL`, **actif seulement après la confirmation de l'adresse par e-mail**. Aucun mot de passe dans le code.
- Paiements validés uniquement côté serveur, par interrogation directe du prestataire. Le contenu du webhook n'est jamais cru.
- Protection contre les doubles commandes : clé unique par commande, blocage des commandes identiques en cours, verrous au paiement et à la livraison.
- Protection CSRF (contrôle de l'origine), limitation des tentatives, en-têtes de sécurité (CSP, HSTS…), journal des opérations.
- Clés API uniquement dans les variables d'environnement. Le mode test est **refusé au démarrage en production**.

---

## 4. Mise en ligne gratuite (≈ 25 minutes)

**Le principe** : Render héberge le site gratuitement, mais son offre gratuite **efface le disque** à chaque redémarrage et **met le site en veille** après 15 minutes sans visite. Deux services gratuits compensent :
- **Turso** garde toutes les données (comptes, commandes, paiements) : 5 Go, 500 millions de lectures par mois, **sans carte bancaire**.
- **cron-job.org** visite le site toutes les 10 minutes pour qu'il ne s'endorme jamais. Les vérifications de paiement et les recharges continuent donc 24 h/24.

Render offre 750 heures gratuites par mois, assez pour un site allumé en permanence (744 heures sur un mois de 31 jours). Ne créez **aucun autre service gratuit** sur le même compte Render, sinon les heures ne suffiront plus.

**Limites à connaître** : au premier lancement ou après une mise à jour, le site peut mettre environ 1 minute à répondre. Si un jour l'activité dépasse les quotas gratuits (environ 10 millions d'écritures par mois chez Turso, ce qui est très loin de votre objectif), il faudra passer à une offre payante.

### Étape A — Base de données Turso (5 min)
1. Allez sur **turso.tech** → « Sign up » (connexion avec GitHub ou Google).
2. Créez une base de données nommée `sky-recharge`. Choisissez la région la plus proche de l'Europe, par exemple Francfort ou l'Irlande, car Render sera à Francfort.
3. Sur la page de la base, copiez l'**URL** (elle ressemble à `libsql://sky-recharge-votrenom.turso.io`).
4. Créez un **jeton d'accès** (« Create Token » ou « Generate Token »), en lecture et écriture et sans date d'expiration, puis copiez-le. Gardez-le secret : il donne accès à toutes vos données.

### Étape B — Code sur GitHub (5 min)
1. Créez un compte sur **github.com**, puis un dépôt **privé** nommé `sky-recharge`.
2. Décompressez `SKY-RECHARGE-source.zip` sur un ordinateur, puis dans le dépôt cliquez « Add file → Upload files » et glissez **le contenu** du dossier `sky-recharge`. Validez avec « Commit changes ».
   *Astuce : si vous reliez GitHub à Claude (Paramètres de claude.ai → Connecteurs), je peux créer le dépôt et y envoyer le code pour vous.*

### Étape C — Site sur Render (10 min)
1. Créez un compte sur **render.com** avec « Sign in with GitHub », puis autorisez l'accès au dépôt `sky-recharge`.
2. Cliquez « New → Web Service », puis choisissez le dépôt.
3. Réglages :
   - Name : `sky-recharge`
   - Region : **Frankfurt**
   - Runtime : **Node**
   - Build Command : `true`
   - Start Command : `node --no-warnings server.js`
   - Instance Type : **Free**
4. Dans « Environment Variables », ajoutez :
   - `NODE_ENV` = `production`
   - `NODE_VERSION` = `22`
   - `ADMIN_EMAIL` = `victoralema86@gmail.com`
   - `TURSO_DATABASE_URL` = l'URL copiée à l'étape A
   - `TURSO_AUTH_TOKEN` = le jeton copié à l'étape A
   - `PUBLIC_URL` = `https://sky-recharge.onrender.com` (si Render vous attribue une autre adresse, corrigez cette valeur ensuite)
5. Cliquez « Deploy Web Service ». Après 2 à 3 minutes, les journaux (« Logs ») affichent `Base de données : Turso (hébergée)` et `SKY RECHARGE en ligne`. Le site est accessible **en HTTPS** à l'adresse indiquée en haut de la page Render.

### Étape D — Garder le site éveillé : cron-job.org (3 min)
1. Créez un compte gratuit sur **cron-job.org**.
2. Cliquez « Create cronjob » :
   - URL : `https://sky-recharge.onrender.com/api/health` (votre adresse Render suivie de `/api/health`)
   - Fréquence : **toutes les 10 minutes**
3. Enregistrez. Le tableau de bord de cron-job.org doit afficher des réponses « 200 OK ».

### Étape E — Compte propriétaire (2 min)
1. Ouvrez le site et **inscrivez-vous avec victoralema86@gmail.com**, avec un mot de passe solide (12 caractères ou plus).
2. Ouvrez le lien de confirmation reçu par e-mail. Si Brevo n'est pas encore configuré, le lien apparaît dans **Render → Logs**, que vous seul voyez. L'onglet **Administration** apparaît ensuite.
3. Dans Administration → Paramètres, saisissez votre numéro WhatsApp d'assistance.
4. Testez depuis votre téléphone : sur Android, menu ⋮ → « Ajouter à l'écran d'accueil » ; sur iPhone, Partager → « Sur l'écran d'accueil ».

**Domaine personnalisé (facultatif, payant environ 10 à 15 USD/an)** : dans Render → Settings → Custom Domains, ajoutez votre domaine et copiez les enregistrements DNS indiqués. Le HTTPS est automatique. Mettez ensuite à jour `PUBLIC_URL` et l'URL de cron-job.org.

**Plus tard, si l'activité grandit** : le même code fonctionne sur une offre payante ou sur n'importe quel serveur Docker (`Dockerfile` fourni), avec Turso ou avec un fichier local sur disque persistant.

---

## 5. Fournisseur de recharges : Reloadly

**Pourquoi Reloadly** : API REST documentée qui couvre le crédit et les forfaits data dans plus de 150 pays (dont la RDC et les pays de l'extension), avec un compte prépayé en USD, un environnement de test (sandbox) et une livraison en temps réel.

**Ce qu'il faut vérifier vous-même à l'ouverture du compte** : les opérateurs réellement couverts en RDC, la remise accordée sur chaque opérateur, les frais de rechargement du solde, ainsi que les documents de vérification d'entreprise (KYC). Ces conditions varient et ne sont pas publiées de façon fiable. Le site, lui, n'affiche **que ce que l'API renvoie** : si Africell n'est pas couvert, il n'apparaîtra pas.

**Étapes**
1. Inscrivez-vous sur **reloadly.com** (compte entreprise) et complétez la vérification demandée.
2. Rechargez votre solde en USD : c'est avec ce solde que les recharges sont achetées.
3. Allez dans **Developers → API Settings** et copiez le **Client ID** et le **Client Secret**.
4. Dans Render → Environment, renseignez `RELOADLY_CLIENT_ID` et `RELOADLY_CLIENT_SECRET`. Pour un premier essai sans argent réel, mettez aussi `RELOADLY_SANDBOX=true` avec les clés de test, puis repassez à `false`.
5. Dans le site, allez dans Administration → Opérateurs & marges → « Synchroniser les offres » pour la RDC. Les opérateurs, offres et prix d'achat s'affichent. Réglez vos marges, puis désactivez ce que vous ne voulez pas vendre.
6. Le solde du fournisseur s'affiche dans la Vue d'ensemble. **Surveillez-le** : s'il est vide, les recharges échouent et passent en remboursement.

Le catalogue se resynchronise automatiquement chaque jour.

---

## 6. Paiements Mobile Money

**RDC : FlexPay** (passerelle congolaise) accepte M-Pesa, Airtel Money, Orange Money et Afrimoney via une seule API.
1. Contactez FlexPay (flexpay.cd) pour un **contrat marchand**. Des documents d'entreprise vous seront demandés.
2. Vous recevez un **TOKEN** et un **code MERCHANT**, plus leur documentation API.
3. Renseignez `FLEXPAY_TOKEN` et `FLEXPAY_MERCHANT` dans Render.
4. **Important** : comparez les URL et noms de champs de leur documentation avec `src/providers/flexpay.js`. Les URL sont réglables avec `FLEXPAY_PAYMENT_URL` et `FLEXPAY_CHECK_URL`. Le code suit la documentation publique disponible, qui est incomplète : faites un premier paiement réel de 1 USD pour valider.
5. Indiquez dans Paramètres le pourcentage de frais FlexPay pour un calcul exact du bénéfice.

**MTN Mobile Money** n'existe pas en RDC. Il sera nécessaire pour le Cameroun et le Congo-Brazzaville : il faudra alors ajouter un prestataire couvrant ces pays (par exemple CinetPay ou pawaPay, à vérifier au moment de l'extension). Le code est prévu pour cela : il suffit d'ajouter un fichier dans `src/providers/`.

**Cartes bancaires** : FlexPay propose aussi la carte. C'est à activer dans le contrat, puis à brancher (non inclus pour l'instant, la priorité étant le Mobile Money).

**Premium** : paiement direct sur votre numéro **+243 974 551 750** avec vérification manuelle (section 2). Ce fonctionnement ne dépend pas de FlexPay et marche dès la mise en ligne.

---

## 7. E-mails : Brevo (gratuit, environ 300 par jour)
1. Créez un compte sur **brevo.com**.
2. Dans « Senders », validez une adresse d'expéditeur (par exemple victoralema86@gmail.com).
3. Dans « SMTP & API → API Keys », créez une clé.
4. Renseignez dans Render `BREVO_API_KEY` et `MAIL_FROM`, avec l'adresse validée.

Sans Brevo, le site fonctionne, mais les e-mails (confirmation, reçus, mot de passe oublié) sont seulement écrits dans les journaux Render.

---

## 8. Tests réalisés

`npm test` démarre un vrai serveur avec des fournisseurs **factices réservés aux tests** et vérifie 32 scénarios, **deux fois** : une fois avec la base SQLite locale, une fois avec un faux serveur Turso qui parle le même protocole HTTP que le vrai (590 requêtes par passage). L'annulation complète des lots et des transactions en cas d'erreur a aussi été vérifiée :

- Sécurité : en-têtes (CSP, nosniff), admin inactif avant vérification de l'e-mail, aucun autre e-mail ne devient admin, CSRF, force brute, suspension de compte, journal, mode test refusé en production.
- Catalogue : vide sans fournisseur, prix = achat + marge, pays inactifs masqués, marge modifiable.
- Commandes : numéro invalide refusé, double clic, doublons, paiement en attente sans succès simulé, **webhook falsifié ignoré**, livraison automatique après confirmation réelle, reçu privé, paiement refusé.
- Échecs : nouvelle tentative, résultat inconnu bloqué puis relancé par l'admin, échec définitif puis remboursement tracé.
- Premium : limite gratuite, essai de 4 minutes à usage unique, référence en double refusée, activation impossible sans vérification ou avec un montant insuffisant, activation de 7 jours, tarifs et numéro modifiables, codes promo réservés et jamais sous le prix d'achat.
- Finances : CA et bénéfice distincts et exacts, objectif hebdomadaire, rapports CSV, sauvegarde.

En plus, un test navigateur (Chromium, iPhone 13 et écran 1366 px) a couvert l'inscription, l'achat, le paiement, la livraison, Premium, l'essai, l'historique et l'admin : aucune erreur, aucun débordement horizontal.

**Après la mise en ligne**, faites vous-même un test réel : une recharge de 1 USD sur votre propre numéro, puis un abonnement Premium test depuis un autre téléphone.

---

## 9. Restant à connecter

1. Mise en ligne gratuite (section 4) : comptes Turso, GitHub, Render et cron-job.org à votre nom.
2. Clés Reloadly (section 5).
3. Contrat et clés FlexPay (section 6), puis contrôle des URL et des champs avec leur documentation.
4. Clé Brevo (section 7).
5. Facultatif : domaine personnalisé, paiement par carte, prestataire MTN pour l'extension.
6. Pour chaque nouveau pays : synchroniser les offres, ajouter un prestataire de paiement local, puis activer le pays.

Les SMS et les messages WhatsApp automatiques ne sont pas inclus (ils demandent un fournisseur payant). Le client est notifié sur le site et par e-mail.

---

## 10. Lancer en local (facultatif)
```
cp .env.example .env     # puis remplir
node --no-warnings server.js
# → http://localhost:3000
npm test                 # tests automatiques
```
