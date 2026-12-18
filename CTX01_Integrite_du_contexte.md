# CTX-01 | Quand plusieurs agents perdent la même information

Note de recherche du 18 décembre 2026. Hypothèse ouverte. Aucun résultat de performance de modèle n’est revendiqué.

## Pourquoi cette question concerne Elenchos

Si tous les agents reçoivent une version amputée du même dossier, leur accord pourrait refléter une perte commune en amont. La diversité des modèles ne garantit alors aucune diversité des preuves. Pour étudier la corrélation des erreurs, documenter séparément la provenance des entrées et celle des réponses.

Exemple construit : deux incidents sont identiques sauf pour une ligne qui désigne deux causes différentes. Si la ligne disparaît et que les entrées restantes sont identiques, les réponses seules ne permettent pas de distinguer à coup sûr les deux incidents. Il faut récupérer une observation discriminante ou s’abstenir. Répéter le vote ne recrée pas cette ligne.

## Observation préalable

Relecture hors ligne d’un export Ollama, SHA-256 `2d63cbdc7b347c0b36ca8126aae8b72431d4273cab1a885e2d0855cc495f6e01`. Le journal brut reste privé. Les numéros ci-dessous correspondent aux lignes de cet export, à partir de 1.

| Signal | Lignes | Mesure |
|---|---|---|
| Début de traitement | 868, 900, 905, 907, 911, 914 | Un contexte de 8 192 puis cinq de 4 096 |
| Réduction avant traitement | 904, 910, 913 | 7 228, 6 522 et 6 566 tokens ramenés chacun à 2 050 |
| Déplacement de contexte | 901, 902, 908, 915 | Quatre événements, dont deux pour la même tâche |
| Fin de traitement | 869, 903, 906, 909, 912, 916 | Trois indicateurs à zéro et trois à un |

Un avertissement de réduction ne porte ici aucun identifiant de tâche. La proximité temporelle ne prouve aucune attribution. Une fin à zéro ne certifie pas l’intégrité du chemin complet. Ces observations ne permettent de conclure ni à la disparition d’une consigne précise, ni à la cause d’une réponse particulière. Un pourcentage de tokens retirés ne mesure pas la perte de sens.

## Hypothèse à éprouver

À modèle, tâche et budget d’appels constants, une omission commune augmente-t-elle la fréquence des consensus faux par rapport à des omissions réparties entre agents ?

1. Construire des paires d’incidents synthétiques dont une seule preuve change la réponse vérifiable. Répartir sa position. Conserver la vérité de référence hors des entrées.
2. Comparer les dossiers complets, une omission commune et des omissions différentes de même taille par agent. Dans la dernière condition, conserver la preuve chez au moins un agent. Répartir aléatoirement les rôles et contrôler la longueur. Distinguer une suppression construite d’une troncature réelle du moteur.
3. Vérifier les entrées par construction et journaliser le contexte effectivement alloué. Une troncature supplémentaire non maîtrisée invalide la comparaison concernée. L’absence de rappel d’un témoin ne prouve pas sa suppression.
4. Garder la même règle de décision. Compter séparément les groupes unanimement faux, les réponses justes, les désaccords et les abstentions, rapportés au nombre total de groupes valides. Publier les effectifs et les paires exclues. Une simple hausse des abstentions ne démontre aucune correction.
5. Fixer avant mesure le nombre de paires, les répétitions et le seuil d’effet utile. Un effet inverse robuste contredirait l’hypothèse directionnelle. Une estimation imprécise reste indécise.

Le premier contrôle technique consiste uniquement à extraire les quatre signaux sans inventer de lien entre eux. Son succès validerait un instrument de mesure. Le protocole multi-agent reste à exécuter. Cette note complète la question expérimentale du [README](README.md) et ne change aucun protocole existant.
