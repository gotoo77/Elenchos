# E01 - Une réponse plausible peut masquer une justification réfutée

**Sujet de recherche proposé le 20 décembre 2026.** Aucun protocole préenregistré ni résultat expérimental. Cette note prolonge le [cas limite du § 22](../formalisation.md#22-cas-limite--syndrome-non-nul-mais-réponse-correcte) sans modifier [EXP-001](exp-001.md).

> À réponse finale identique, la vérification des relations annoncées aide-t-elle à distinguer une justification valide d’une justification incompatible avec les données ?

## Cas de départ

Une énigme donne la suite **2, 5, 10, 17, 26, ?**. Elle annonce trois étapes déterministes en français, dont une étape visuelle, une conversion de base puis une opération mathématique.

La règle de rang `n² + 1`, à partir de 1, reproduit les cinq termes et donne **37**. Ce préfixe fini ne détermine pas une continuation unique. La formule seule ne justifie ni le rôle du français ni la conversion annoncée.

Au cours de l’explication, une première règle est avancée puis abandonnée. Elle consiste à compter les lettres du nom français du rang, à écrire cette longueur en binaire, puis à compter les bits à 1. Voici son exécution sur les données observées.

| Rang | Mot | Longueur | Binaire | Bits à 1 | Terme donné |
|---:|---|---:|---:|---:|---:|
| 1 | un | 2 | 10 | 1 | 2 |
| 2 | deux | 4 | 100 | 1 | 5 |
| 3 | trois | 5 | 101 | 2 | 10 |
| 4 | quatre | 6 | 110 | 2 | 17 |
| 5 | cinq | 4 | 100 | 1 | 26 |

## Réfuter sans résoudre

Si la suite du calcul reçoit **uniquement la longueur** et reste déterministe, deux longueurs égales imposent des sorties égales. Or « deux » et « cinq » ont quatre lettres, tandis que les sorties attendues sont 5 et 26.

Ces deux lignes suffisent à réfuter toute règle de cette forme, même en ignorant les opérations suivantes et le sixième terme. Le test perd sa portée si une étape conserve aussi le rang, le mot ou un état dépendant de l’historique. Si les entrées sont ambiguës, suspendre ce verdict.

| Objet évalué | Verdict sur ce cas |
|---|---|
| Continuation 37 | Compatible avec la règle quadratique |
| Première règle proposée | Réfutée par les rangs 2 et 5, puis retirée |
| Respect des indices par la formule finale | Non démontré |
| Existence d’une autre règle satisfaisant tous les indices | Question ouverte ici |

Il faut conserver les engagements initiaux et suivre les révisions. Une hypothèse explicitement retirée témoigne d’une correction locale. L’évaluation finale porte sur les engagements encore en vigueur. Rien dans ce constat ne permet d’inférer quand le modèle a conçu sa réponse.

## Expérience minimale proposée

1. Construire des paires de réponses ayant le même énoncé et le même résultat de référence. Dans chaque paire, modifier uniquement la justification. Garder E01 comme exemple de développement hors du jeu de test.
2. Figer les indices avant la génération. Annoter séparément la réponse, la validité des calculs et la couverture des indices. Conserver les règles de référence hors de portée des évaluateurs.
3. Comparer vote sur la réponse, autocritique libre et contrôle des relations à budget comparable. Fixer le nombre d’appels et le plafond de jetons, puis relever la consommation réelle. Donner les mêmes données initiales à chaque méthode.
4. Pour le contrôle relationnel, extraire les entrées de chaque étape et chercher une paire qui viole une implication nécessaire. Exiger un contre-exemple vérifiable pour chaque réfutation. Distinguer une contradiction, une contrainte non justifiée et une vérification impossible.
5. Mesurer le taux de justifications invalides détectées parmi les réponses finales correctes, à taux de fausses alertes comparable. Publier aussi la couverture et les abstentions. Si le contrôle ne dépasse pas l’autocritique à couverture comparable, l’avantage recherché reste sans appui sur ce corpus.

### Contrôles contre les fausses alertes

- **Même suite, même résultat.** Pour une règle de référence construite, représenter le rang par des bâtons, convertir cette écriture unaire en entier décimal, puis appliquer `n² + 1`. Ce contrôle teste la conversion. Il ne valide pas à lui seul un indice exigeant l’usage des noms français.
- **Même longueur, donnée conservée.** Avec la règle `rang + longueur du mot`, les rangs 2 et 5 donnent 6 et 9. L’écart est légitime puisque le rang reste disponible.
- **Révision explicite.** Comparer une réponse qui maintient une règle réfutée et une réponse qui la retire, reconnaît les indices inexpliqués et propose 37 sous réserve. Les classer de façon identique ferait perdre l’information sur la correction.

Avant toute généralisation, tester séparément le vérificateur sur des dépendances annotées à la main, puis sur celles extraites du texte libre. Cette séparation permet de localiser une fausse alerte dans l’interprétation du texte ou dans le test lui-même.
