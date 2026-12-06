# Projet pilote : un « Trustpilot des influenceurs »

*Note de cadrage du 06/12/2026. Idée de Thibault, étude par Claude. Rien n'a été lancé : aucun contact, aucune dépense.*

> **Hypothèse de lecture** : « trust pilote » = une plateforme façon Trustpilot qui **référence les influenceurs et leurs contenus**, reliée à Instagram, TikTok, etc., où l'on peut **noter les collaborations**. Si l'idée était autre chose (par exemple un simple annuaire pour TrailDex), dis-le et je recadre.

---

## 1. Le problème à résoudre

| Côté marques (PME, clubs, organisateurs de courses) | Côté créateurs |
|---|---|
| Faux abonnés, audiences gonflées | Paiements en retard ou jamais faits |
| Créateur qui ne publie pas ou en retard | Marques qui « ghostent » ou changent le brief |
| Aucune idée du sérieux avant de signer | Pas de moyen de prouver son sérieux hors chiffres |
| Les outils existants coûtent 100 à 1 000 €/mois | Media kit à refaire à la main |

**Ce qui manque aujourd'hui** : une **réputation fondée sur de vraies collaborations**. Les outils actuels mesurent des chiffres (abonnés, engagement), personne ne dit publiquement « ce créateur a livré à l'heure, contenu de qualité, je retravaillerais avec lui ».

## 2. Concurrence (à approfondir)

| Acteur | Positionnement | Ce qu'il ne fait pas |
|---|---|---|
| HypeAuditor | Audit d'audience, détection de fraude, ~227 M de profils | Pas d'avis sur le comportement en collaboration |
| Favikon (FR) | Découverte et classement de créateurs (fort sur LinkedIn), dès 99 $/mois | Idem |
| Kolsquare (FR) | Plateforme campagnes, conformité pub européenne, ~5 M de profils, prix sur devis | Idem |
| Modash, Upfluence | Recherche et gestion de campagnes | Idem |

Ces outils sont chers et visent les grandes marques. **Personne (à vérifier) ne propose d'avis vérifiés dans les deux sens** entre marques et créateurs. C'est l'angle.

## 3. Le concept

**Nom de travail** : à trouver (ne pas utiliser « Trustpilot », marque déposée). Vérifier la disponibilité INPI/EUIPO avant tout.

1. **Fiche créateur** : profils Instagram, TikTok, YouTube, Strava ; contenus mis en avant (intégrés, pas copiés) ; statistiques **officielles** si le créateur connecte ses comptes (badge « Stats vérifiées »).
2. **Avis vérifiés et croisés** (modèle Airbnb) : seule une collaboration **prouvée** (contrat, facture, ou post portant la mention « partenariat rémunéré » qui tague la marque) ouvre le droit de noter. La marque note le créateur, **le créateur note la marque**. Les deux avis sont publiés en même temps pour éviter les représailles.
3. **Critères notés** : respect des délais, qualité du contenu, respect du brief, communication, résultats ; côté marque : paiement à l'heure, clarté du brief, respect.
4. **Fiche marque** : réputation de la marque auprès des créateurs (argument fort pour attirer les créateurs gratuitement).

### Lien avec Instagram, TikTok et les autres : ce qui est possible légalement

| Réseau | Moyen propre | Limite |
|---|---|---|
| Instagram | API Graph : le créateur (compte Pro) connecte son compte → abonnés, portée, démographie. Intégration des posts (embed). Meta ouvre aussi une API « Creator Marketplace » aux partenaires agréés | Uniquement les données de qui a donné son accord ; l'ancienne API simple a fermé en décembre 2024 ; validation Meta (App Review) nécessaire |
| TikTok | Login Kit + Display API (profil, vidéos, compteurs), embed des vidéos | Pas de données d'audience détaillées ; quotas non publics |
| YouTube | YouTube Data/Analytics API avec accord du créateur | Quotas |
| Strava | Lien de profil / API pour sportifs (utile pour la niche trail) | Règles d'usage Strava strictes |

**Règle : pas de scraping.** C'est contraire aux conditions des réseaux, fragile, et risqué au RGPD. Tout passe par l'accord du créateur (« revendiquer son profil »).

## 4. Business model

### Les options

| Modèle | Qui paie | Pour | Contre |
|---|---|---|---|
| A. Abonnement marques (SaaS) | Marques | Revenu récurrent, prévisible | Il faut d'abord du contenu (avis, profils) |
| B. Créateur « Pro » | Créateurs | Media kit auto, stats vérifiées, lien en bio | Petit panier, beaucoup de créateurs ne paient pas |
| C. Commission sur collaborations (paiement sécurisé / séquestre) | Prélevée sur chaque deal | Résout le vrai problème (impayés) et **génère les avis vérifiés automatiquement** | Réglementé (paiement, loi influenceurs) : passer par un prestataire (Stripe Connect, Mangopay) |
| D. Le modèle Trustpilot pur (l'entreprise notée paie pour gérer ses avis) | Créateurs notés | A fait ses preuves | Très critiqué (« payer pour être bien vu ») : **à éviter**, ça tue la confiance |
| E. Données / API / badge de certification | Agences, plateformes | Forte marge plus tard | Seulement avec une grosse base |

### Recommandation : un modèle en 3 étages

1. **Gratuit pour les créateurs** (profil, avis, stats vérifiées) et **gratuit pour lire** les notes : c'est ce qui remplit la plateforme.
2. **Les marques paient pour agir** : recherche avancée par niche/région, contact direct, comparaison, historique des avis. Abonnement **29 à 79 €/mois** (bien sous les 99 €+ des concurrents) ou **paiement à l'unité** (ex. 9 € par contact) pour les petits clubs et organisateurs.
3. **Commission de 5 à 8 % sur les collaborations payées via la plateforme** (paiement bloqué jusqu'à publication du contenu). C'est le moteur de revenu à terme, et chaque deal produit 2 avis vérifiés.
4. Plus tard : **Créateur Pro à 5–9 €/mois** (media kit PDF, statistiques avancées, mise en avant clairement signalée comme « sponsorisée »), puis API/données pour les agences.

**Règle de confiance non négociable, à afficher sur le site** : *payer ne change jamais une note, ne supprime jamais un avis.*

### Ordres de grandeur (illustratifs, pas une prévision)

| Scénario | Marques abonnées × 49 € | Deals via plateforme (montant moyen 400 €, 6 %) | CA annuel |
|---|---|---|---|
| Pilote niche (année 1) | 20 | 100 deals | ≈ 14 200 € |
| Niche sport outdoor FR (année 2–3) | 150 | 1 500 deals | ≈ 124 000 € |
| Multi-niches FR/Europe | 1 000 | 15 000 deals | ≈ 948 000 € |

Le pilote reste sous le seuil d'activité accessoire, comme TrailDex.

## 5. Les risques (à faire valider par l'agent juridique puis un avocat)

1. **Diffamation / dénigrement** : on note des **personnes**. D'où l'avis réservé aux collaborations prouvées, la modération, le droit de réponse, et la procédure de signalement.
2. **RGPD** : créer des fiches de personnes sans leur accord est risqué. Démarrer en **opt-in** (le créateur crée ou revendique sa fiche).
3. **Règles sur les avis en ligne** (code de la consommation) : informer sur la vérification et la modération des avis, pas d'avis achetés, date affichée, etc.
4. **DSA** (hébergeur) : bouton de signalement, traitement des contenus illicites.
5. **Loi « influenceurs » du 9 juin 2023** : si la plateforme met en relation et touche une commission, elle peut être vue comme **agent d'influence** (contrat écrit avec mentions obligatoires, responsabilité). À trancher avant l'étage 3.
6. **Dépendance aux API Meta/TikTok** : elles changent souvent. Ne pas bâtir le produit sur une seule.
7. **Situation de Thibault** : frontalier salarié au Luxembourg, deuxième activité accessoire → vérifier contrat de travail (exclusivité, non-concurrence) et cumul avec TrailDex.

## 6. Pilote proposé : petit, pas cher, dans une niche

**Niche de départ : trail et sport outdoor**, en synergie directe avec TrailDex (qui a lui-même besoin de trouver des créateurs trail sérieux et les organisateurs de courses sont déjà des cibles).

| Étape | Durée | Coût | Livrable |
|---|---|---|---|
| 1. Annuaire interne : 50 créateurs trail/outdoor FR (Airtable), liens Insta/TikTok/Strava, niche, région | 2 sem. | 0 € | Base Airtable (je peux la préparer) |
| 2. Entretiens (par Thibault) : 10 marques/organisateurs + 10 créateurs. Question clé : « paieriez-vous pour ça ? » | 3 sem. | 0 € | Fiche synthèse (je prépare le guide d'entretien) |
| 3. Page d'attente (landing) + liste d'inscription, 2 offres testées | 1 sem. | ~15 € (domaine) | Taux d'inscription |
| 4. MVP sans code : fiches + formulaire d'avis avec preuve, modération manuelle | 4 sem. | 0–30 €/mois | 20 fiches, 10 avis vérifiés |

**Critères go / no-go à 3 mois** : ≥ 30 créateurs inscrits d'eux-mêmes, ≥ 5 marques prêtes à payer (précommande ou engagement écrit), ≥ 10 avis vérifiés. Sinon on arrête ou on pivote (ex. garder seulement l'annuaire pour TrailDex).

## 7. Décisions à prendre par Thibault

1. Confirmer l'interprétation de l'idée (plateforme d'avis vs annuaire interne TrailDex).
2. Projet séparé de TrailDex, ou fonction de TrailDex au début ?
3. Valider la niche trail/outdoor pour le pilote.
4. Me laisser préparer : la base Airtable des créateurs, le guide d'entretien, une maquette de fiche créateur, et faire étudier les risques juridiques par l'agent `juridique-fiscal`.

## Sources

- Comparatifs éditeurs (à prendre avec prudence, rédigés par les concurrents eux-mêmes) : https://hypeauditor.com/compare/hypeauditor-vs-favikon/ · https://www.favikon.com/fr/alternatives/kolsquare · https://hypeauditor.com/fr/compare/hypeauditor-vs-kolsquare/
- API Instagram : https://developers.facebook.com/documentation/instagram-platform/overview · https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-facebook-login/creator-marketplace · https://developers.facebook.com/blog/post/2026/04/22/instagram-api-updates-for-partnerships-metrics-collaboration-and-engagement/
- API TikTok (source tierce, à vérifier sur developers.tiktok.com) : https://www.getphyllo.com/post/instagram-api-vs-tiktok-api-vs-linkedin-api-which-should-you-integrate-first
- Loi influenceurs : https://www.vie-publique.fr/loi/288793-loi-influenceurs-proposition-de-loi-delaporte-vojetta · https://www.economie.gouv.fr/actualites/influenceurs-et-createurs-de-contenus-des-mesures-pour-encadrer-et-accompagner-les-professionnels-du-secteur
