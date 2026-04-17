# DSA, Data Source Assessment
## Guide technique d’utilisation

_Date : 17/04/2026_

---

## 1. Objet du guide

Ce document explique comment utiliser l’outil **DSA, Data Source Assessment** et son dashboard associé pour conduire un assessment technique crédible sur une instance Splunk.

Le but n’est pas seulement de produire un dashboard, mais de permettre à une population technique de répondre clairement à quatre questions :

1. **Quelles données sont réellement visibles aujourd’hui dans Splunk ?**
2. **Que permettrait d’activer Splunk Enterprise Security (ES) avec ces données déjà présentes ?**
3. **Quels gaps de collecte limitent encore la couverture ?**
4. **Quelle restitution faire au client, selon que ES est déjà présent ou non ?**

---

## 2. Public visé

Cette documentation est destinée à une population technique qui utilise l’outil dans un cadre :

- **SE Splunk**
- **Partner avant-vente**
- **Consulting / assessment de collecte**
- **Qualification avant POC ES**
- **Workshop de cadrage sécurité / télémétrie**

Ce guide n’est pas destiné à un usage SOC temps réel ou à un usage exploitation quotidienne.

---

## 3. Ce qu’est l’outil, et ce qu’il n’est pas

### 3.1 Ce que l’outil est

Le DSA est un **outil d’audit et d’analyse** qui croise :

- la **télémétrie réellement observée** sur l’instance Splunk,
- un **catalogue embarqué de data sources et détections** dérivé de `security_content`,
- et, si possible, la lecture de la **couverture ES active**.

Il sert à transformer un inventaire technique en :

- **constat de télémétrie**,
- **projection de valeur ES**,
- **backlog de collecte priorisé**.

### 3.2 Ce que l’outil n’est pas

Le DSA n’est pas :

- un **cockpit SOC temps réel**,
- une **preuve complète de couverture active** si ES n’est pas détecté,
- un moteur contractuel de readiness,
- un audit d’implémentation détaillé de contenus custom hors catalogue embarqué.

---

## 4. Principe fondamental de lecture

Le point le plus important pour l’utilisateur technique est le suivant :

## **Le rapport peut combiner de la donnée réelle et de la projection calculée.**

### 4.1 Donnée réelle observée

Relèvent de l’**observé maintenant** :

- les **sources réellement vues** dans la télémétrie Splunk,
- les **sourcetypes / sources** remontés par les métadonnées Splunk,
- les **gaps de collecte** calculés à partir de cette présence réelle,
- les répartitions par famille déduites du matching sur les data sources.

### 4.2 Projection calculée

Relèvent du **projeté avec ES** :

- les **détections activables dans ES**,
- les **candidats adjacents**,
- le message :
  **« avec les données déjà présentes, voilà ce que ES débloquerait »**.

Cette projection n’est **pas du fake data**. Elle est calculée à partir de la télémétrie réellement présente, mais elle représente une **valeur potentielle**, pas une couverture déjà activée.

---

## 5. Deux modes de lecture du rapport

## 5.1 Cas 1, ES détecté

Si ES est détecté correctement, l’outil peut combiner :

- **constat de télémétrie réelle**,
- **lecture de couverture ES active**,
- **contenu activable non encore activé**,
- **gaps de collecte**.

Dans ce cas, la restitution peut parler de :

- couverture active,
- contenu déjà en place,
- contenu encore non activé,
- prochaines étapes de collecte.

## 5.2 Cas 2, ES non détecté, version dégradée DSA++ classique

Si ES n’est pas détecté, le rapport reste **pleinement exploitable**.

Il bascule en **version dégradée DSA++ classique**, avec cette logique :

- **on part de la donnée réellement observée**,
- **on calcule ce qu’ES permettrait d’activer avec cet existant**,
- **on priorise ce que la collecte supplémentaire débloquerait ensuite**.

Dans ce cas, le bon message technique est :

> **Le rapport n’est pas une preuve de couverture ES active.**
> **C’est un assessment de télémétrie réel, enrichi d’une projection de valeur ES.**

Et le bon message commercial est :

> **Avec les données que tu as déjà, ES permettrait d’activer immédiatement une partie significative de la couverture.**

---

## 6. Structure du dashboard

Le dashboard Studio est structuré en 4 onglets.

## 6.1 Synthèse

But : donner une lecture immédiate utilisable en restitution.

On y trouve :

- le **statut de lecture** du rapport,
- les KPI clés,
- la distinction **observé maintenant / projeté avec ES**,
- le **mode de restitution**,
- les messages clés,
- une shortlist de ce qu’ES débloquerait tout de suite,
- une shortlist de ce que la collecte débloquerait ensuite.

### Ce qu’il faut y lire

- **Sources constatées** : volume de data sources réellement observées.
- **Techniques activables** : volume de techniques déjà adressables par la télémétrie présente.
- **Détections activables dans ES** : potentiel commercial direct si ES est adopté.
- **Candidats adjacents** : valeur complémentaire probable si quelques compléments sont ajoutés.
- **Techniques freinées par gaps** : valeur encore bloquée par manque de collecte.
- **Sources manquantes clés** : nombre de sources critiques à onboarder.

## 6.2 Audit

But : justifier le constat techniquement.

On y trouve :

- le cadre de lecture,
- les constats d’assessment,
- les messages clés de restitution,
- la répartition par famille des activations rapides,
- la répartition par famille des gaps de collecte.

Cette vue est utile pour préparer un échange avec une population plus technique.

## 6.3 Activations rapides

But : montrer ce que le client pourrait pousser vite.

On y trouve un backlog priorisé des cas d’usage activables avec la télémétrie déjà présente.

Cette vue sert à préparer :

- un atelier de priorisation,
- une shortlist avant POC,
- un argumentaire de vente ES,
- une lecture “quick wins”.

## 6.4 Plan de collecte

But : transformer l’assessment en roadmap de collecte.

On y trouve un backlog des sources à onboarder en premier, avec leur valeur de couverture projetée.

Cette vue sert à préparer :

- un plan d’onboarding technique,
- un backlog de TA,
- une discussion partner / consulting / intégration,
- un phasage de collecte.

---

## 7. Interprétation détaillée des KPI

## 7.1 Sources constatées

Nombre de data sources du catalogue qui ont trouvé une correspondance dans la télémétrie réellement observée.

### À retenir

- c’est une **mesure réelle**, pas une projection,
- elle dit : **nous avons trouvé de la matière exploitable**.

## 7.2 Techniques activables

Nombre de techniques ATT&CK que le modèle estime déjà adressables avec la télémétrie présente.

### À retenir

- ce n’est pas automatiquement la couverture active ES,
- c’est un indicateur de **valeur potentielle déjà accessible**.

## 7.3 Détections activables dans ES

Nombre de détections qui seraient immédiatement activables dans ES selon le matching du catalogue et des data sources présentes.

### À retenir

- c’est la **métrique commerciale la plus forte** en mode DSA++ classique,
- elle répond directement à la question :
  **« si le client prenait ES, qu’est-ce qu’il pourrait allumer très vite ? »**

## 7.4 Candidats adjacents

Nombre de détections proches d’être activables mais qui peuvent encore dépendre de télémétrie compagnon.

### À retenir

- cette métrique sert à montrer le **deuxième cercle de valeur**,
- utile pour une conversation plus stratégique :
  **« avec très peu de collecte complémentaire, on ouvre encore plus de contenu »**

## 7.5 Techniques freinées par gaps

Nombre de techniques dont la couverture reste limitée à cause de manques de collecte.

### À retenir

- cette métrique n’annule pas la valeur activable,
- elle montre simplement la **valeur encore bloquée**.

## 7.6 Sources manquantes clés

Nombre de sources cataloguées qui manquent encore et qui portent de la valeur de couverture.

### À retenir

- c’est une métrique de **roadmap de collecte**,
- utile pour prioriser le plan d’onboarding.

---

## 8. Lecture recommandée en atelier

L’ordre recommandé est le suivant.

## 8.1 Étape 1, Synthèse

Commencer par la Synthèse pour répondre à :

- que voit-on réellement,
- quelle valeur ES est immédiatement projetée,
- quelle valeur manque encore.

## 8.2 Étape 2, Activations rapides

Basculer ensuite sur les activations rapides pour isoler :

- les **P1**,
- les use cases crédibles,
- la matière à activer rapidement.

## 8.3 Étape 3, Plan de collecte

Ensuite, montrer le backlog de collecte pour transformer l’assessment en plan d’action.

## 8.4 Étape 4, Audit

Utiliser la vue Audit si une population technique demande :

- comment le constat a été construit,
- pourquoi certaines familles ressortent plus que d’autres,
- ce qui relève du réel vs du projeté.

---

## 9. Workflow opérateur recommandé

## 9.1 Avant la session

Vérifier :

- l’accès à l’instance Splunk,
- la présence du TA,
- l’accès au dashboard,
- la fenêtre temporelle utile,
- la qualité apparente de la télémétrie,
- le mode de lecture : ES détecté ou non.

## 9.2 Pendant la session

### Si ES n’est pas détecté

Utiliser la formule suivante :

1. **voilà les données qu’on voit réellement**
2. **voilà ce que ES permettrait d’activer tout de suite**
3. **voilà ce que la collecte supplémentaire débloquerait ensuite**

### Si ES est détecté

Utiliser la formule suivante :

1. **voilà ce qui est déjà visible**
2. **voilà la couverture active**
3. **voilà ce qui peut encore être activé**
4. **voilà ce qu’il faut onboarder ensuite**

## 9.3 Après la session

Produire un compte-rendu avec :

- constats,
- quick wins,
- backlog de collecte,
- hypothèses / limites,
- proposition de next steps.

---

## 10. Usage recommandé des modes de commande

Le TA fournit la commande générante :

```spl
| attackcoverageadvisor mode=<summary|inventory|current|potential|gaps|full>
```

## 10.1 `summary`

Usage : vue de synthèse pour dashboard ou restitution rapide.

```spl
| attackcoverageadvisor mode=summary
```

## 10.2 `inventory`

Usage : inspection des data sources réellement observées.

```spl
| attackcoverageadvisor mode=inventory
| table family data_source_name inventory_match supported_ta_names
```

## 10.3 `current`

Usage : lecture de la couverture ES active, quand ES est détecté correctement.

```spl
| attackcoverageadvisor mode=current limit=100
| table detection_name mitre_attack_ids technique_count reason
```

## 10.4 `potential`

Usage : activations potentielles avec la télémétrie déjà présente.

```spl
| attackcoverageadvisor mode=potential include_partial=true limit=50
| table detection_name data_source_name technique_count reason recommendation
```

## 10.5 `gaps`

Usage : sources manquantes à prioriser.

```spl
| attackcoverageadvisor mode=gaps limit=20
| table data_source_name technique_count detection_count reason recommendation supported_ta_names
```

## 10.6 `full`

Usage : extraction complète pour analyse ou export.

```spl
| attackcoverageadvisor mode=full limit=100
```

---

## 11. Messages de restitution recommandés

## 11.1 Message technique neutre

> Nous avons construit un assessment sur la base de la télémétrie réellement observée dans Splunk, puis nous avons croisé cet existant avec le catalogue de détections et de data sources pour identifier ce qui est déjà exploitable, ce qui serait activable dans ES, et ce qui dépend encore de la collecte.

## 11.2 Message technique si ES n’est pas détecté

> Ce rapport n’est pas une preuve de couverture ES active. C’est un DSA++ classique, construit sur des données réelles, qui sert à projeter ce que ES débloquerait à partir de l’existant.

## 11.3 Message commercial si ES n’est pas détecté

> Avec les données que vous avez déjà dans Splunk, ES permettrait d’activer immédiatement une partie significative de la couverture par simple clic, avant même un chantier de collecte plus large.

## 11.4 Message de transition vers la collecte

> La valeur immédiate est déjà forte, mais le prochain palier dépend de quelques sources structurantes qu’il faut prioriser dans le plan d’onboarding.

---

## 12. Limites à connaître

L’utilisateur technique doit connaître les limites suivantes.

## 12.1 La lecture `current` n’est pas encore la partie la plus robuste de la V1

Le mode `current` dépend :

- de la détection correcte d’ES,
- de la visibilité REST,
- du matching avec le catalogue embarqué,
- et des annotations live quand elles existent.

Donc la lecture de couverture active doit être présentée avec prudence tant que ce point n’est pas entièrement durci.

## 12.2 Le matching n’est pas un audit contractuel

Le moteur calcule une valeur directionnelle, crédible pour l’assessment, mais pas une preuve contractuelle d’activation.

## 12.3 Le catalogue ne couvre pas tout le custom content client

Le TA s’appuie sur le snapshot embarqué du catalogue dérivé de `security_content`. Les contenus custom du client hors matching peuvent rester partiellement invisibles dans la logique actuelle.

## 12.4 Le mode dégradé n’est pas une erreur

Le mode DSA++ classique ne doit pas être présenté comme un échec du dashboard.

Au contraire, il constitue un **mode d’usage normal** pour :

- l’avant-vente,
- le partner enablement,
- le consulting d’assessment,
- la qualification avant adoption ES.

---

## 13. FAQ rapide

### Q, Est-ce de la vraie donnée ?

**Oui, en partie.**

- l’observé est réel,
- la projection ES est calculée sur cet observé réel.

### Q, Est-ce un dashboard ES live ?

**Pas forcément.**

S’il n’y a pas de lecture `current` fiable, il faut parler de **projection de valeur ES**, pas de couverture active.

### Q, Est-ce utile sans ES ?

**Oui.**

C’est précisément l’intérêt du **DSA++ classique**.

### Q, Quelle est la meilleure phrase à utiliser ?

> Avec les données que vous avez déjà, ES débloquerait immédiatement une partie significative de la couverture. Le reste dépend d’un plan de collecte ciblé.

---

## 14. Livrables à remettre après usage

Après utilisation de l’outil, il est recommandé de produire :

1. une capture de la **Synthèse**,
2. la shortlist des **activations rapides**,
3. la shortlist des **sources à onboarder**,
4. un paragraphe de conclusion structuré :
   - constat,
   - valeur immédiate,
   - gaps,
   - next steps.

---

## 15. Résumé opérateur en une phrase

> **Le DSA est un assessment réel sur la télémétrie observée, enrichi d’une projection de valeur ES et d’un plan de collecte priorisé.**

---

## 16. Références workspace

- Dashboard live : `TA-attack-coverage-advisor/default/data/ui/views/attack_coverage_advisor_command_center.xml`
- Générateur : `scripts/create_attack_coverage_dashboard.py`
- README technique du TA : `TA-attack-coverage-advisor/README.md`
- Package : `generated/attack_coverage_advisor/TA-attack-coverage-advisor_v0.1.0.tgz`

