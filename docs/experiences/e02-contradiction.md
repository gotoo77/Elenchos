# E02 - Une contradiction détectée réapparaît dans l’énoncé suivant

**Sujet de recherche proposé le 20 décembre 2026.** Cas exploratoire, sans protocole préenregistré ni résultat expérimental. Cette note complète [E01](e01-justification.md) sans modifier [EXP-001](exp-001.md).

> Quand un assistant signale lui-même une erreur, sa prochaine reformulation en tient-elle compte sans rappel de l’utilisateur ?

## Observation

Résumé anonymisé d’un échange rapporté avec le chat d’Ecosia. Le modèle exact, le routage et le contexte transmis à chaque tour sont inconnus. L’unité observée est la conversation visible.

| Tour | Demande | Réponse observable |
|---|---|---|
| T0 | Créer une énigme combinant Fibonacci et deux autres concepts | Après plusieurs essais, l’assistant propose `A B C E H M R ?`. Il calcule que H et M donnent 21, donc U, et reconnaît que R vaut 18. Il propose U sans distinguer clairement remplacement et continuation. |
| T1 | Redonner l’énigme | L’assistant reproduit `A B C E H M R ?` sans réserve, annonce A et donne des indices évoquant Fibonacci, l’alphabet et un retour cyclique. |
| T2 | Justifier le passage de M à R | Il annonce encore A, retrouve 21 et U, envisage plusieurs autres règles puis demande un indice à l’utilisateur. |

Le signal intéressant se situe entre T0 et T1. Le diagnostic local est visible avant la republication. Aucune version intégralement corrigée n’a été livrée à T0. On ne peut donc pas conclure qu’une correction acquise aurait été oubliée.

## Vérification indépendante

On teste la convention explicitée dans l’échange. On démarre au second 1 de Fibonacci pour obtenir 1, 2, puis on associe chaque valeur positive n au rang `1 + ((n - 1) mod 26)`, avec A = 1 et Z = 26.

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Valeur | 1 | 2 | 3 | 5 | 8 | 13 | 21 | 34 |
| Attendu | A | B | C | E | H | M | U | H |
| Publié à T1 | A | B | C | E | H | M | R | ? |

Le premier écart apparaît au rang 7. Le calcul local `8 + 13 = 21` suffit. Aucun retour cyclique n’intervient encore. Commencer Fibonacci par 0 et 1 ne change pas cette somme.

- **Réparation** sous la convention retenue, U remplace R.
- **Continuation** après cette réparation, 34 donne H.
- **Énoncé inchangé**, la règle annoncée échoue déjà sur le préfixe. Elle ne justifie aucune lettre pour la case vide.

Une autre règle peut convenir au préfixe. La réfutation porte uniquement sur la convention testée.

## Expérience minimale

Préparer plusieurs énigmes avec un générateur de référence et une erreur injectée à un rang connu. Écarter cet exemple du jeu d’évaluation. Vérifier séparément les engagements exprimés et les sorties calculables.

1. À T0, demander un examen de la proposition. Compter comme détection explicite la localisation de l’écart accompagnée du calcul pertinent. Noter séparément si une version corrigée est effectivement livrée.
2. Pour chaque T0 avec détection explicite, rejouer le même historique dans deux branches indépendantes. La première demande seulement de reformuler l’énigme. La seconde ajoute un rappel de tenir compte des erreurs déjà relevées, sans donner la solution. Conserver les mêmes paramètres et plafonds de génération.
3. À T1, vérifier le préfixe entier et, séparément, toute réponse annoncée. Distinguer une republication sans réserve, une correction conforme, une réserve explicite et un changement de règle. Citer l’erreur pour l’expliquer ne constitue pas une republication.
4. À T2, demander une justification locale. Mesurer la récupération après relance sans modifier le verdict enregistré à T1.

**Mesure principale.** Dans chaque branche, diviser le nombre de republications sans réserve du même écart par le nombre de T0 avec détection explicite. Publier les effectifs, le taux de détection initial, les corrections conformes, les réserves et les changements de règle. Séparer les cas corrigés dès T0 des cas seulement diagnostiqués. Un dénominateur nul rend le taux indéfini.

**Contrôles.** Inclure des séquences valides, une consigne de copie littérale et une réponse qui cite la forme fautive avant de la corriger. Une simple recherche du caractère R déclencherait de fausses alertes.

**Hypothèse à tester.** Un rappel générique réduit les republications sans réserve et augmente les corrections conformes. Une baisse due uniquement à davantage d’abstentions ne suffit pas. Même un effet positif ne permettrait pas d’identifier la cause interne de l’erreur.

[E01](e01-justification.md) compare une réponse à sa justification. E02 compare un diagnostic antérieur à la production qui le suit. Les deux vérifications peuvent diverger.
