# Mise en situation
Votre cliente, Béatriz, est une bioinformaticienne spécialisée dans l'exécution de logiciels spécialisés en génomique pour étudier les liens de parenté dans des groupes d'individus. Dernièrement elle éprouve des problèmes de performance quand elle exécute les fonctions IBS et MDS du logiciel libre [Plink](http://pngu.mgh.harvard.edu/~purcell/plink/), créé par l'Université Harvard, sur de grandes cohortes de patients.

Pour ce TP vous devez comprendre le code source des fonctions IBS (qui sert à trouver le lien de parenté dans un groupe de personnes) et MDS (qui sert à visualiser ces données) avec l'objectif de le migrer sur une plateforme qui permet l'exécution distribué sur plus d'une machine avec la plateforme [Spark](https://spark.apache.org/). Pour ce faire, un dépôt [GitHub](https://github.com/GELOG/plink) qui contiens tous les composants nécessaires vous a été préparé.

Béatriz s'attend que vous fassiez le travaux de maintenance suivants:

1. Semaine 1: Recette de compilation Plink avec un éditeur C/C++ cross-platform (+familiariser avec Docker, +tutoriel)
2. Semaine 2: Identification des fonctions C/C++ à migrer (liste fichiers + noms des fonctions)
3. Semaine 3: (Code) Importation d'un _dataset_ génomique au format text (PED/BED/FAM) dans Spark (RDD)
4. Semaine 4: (Algo) Plan algorithmic pour implanter la fonctionnalité de clustering dans Spark
5. Semaine 5: (Code) Calcul de la matrice "**pairwise IBS metrics**"
6. Semaine 6: (Code) Pouvoir sauvegarder et charger la matrice entre plusieurs exécutions
7. Semaine 7: (Code) Analyse de clustering sur la matrice + pouvoir utiliser diverses contraintes
8. Semaine 8: (Code) Génération d'une matrice mds-plot
9. Semaine 9: (Code) T.B.D.
10. Semaine 10: (Code) T.B.D.
12. Semaine 12: Présentation finale