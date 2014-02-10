L'extension duplique la donnée dans une couche mémoire.** De ce fait, vos étiquettes sont déconnectées des modifications de votre source de données d'origine. **
Si vous souhaitez les mettre à jour, deux solutions sont possible, à peser en fonction du travail d'étiquetage par rapport aux quantités de modification de la couche source:

1.** Mettre à jour la couche d'étiquette par jointure avec l'ancienne couche de donnée:**
- Très pratique pour des couches avec uniquement des mises à jours, **sans insertions ou suppressio**n. Très simple pour modifier par exemple le libellé de l'étiquette. 
- Ne permet pas simplement d'ajouter de nouvelles étiquettes
- pour supprimer des étiquettes, après la jointure, supprimer les étiquettes non jointes. 

2. Recréer une couche d'étiquette et récupérer les anciennes propriétés d'étiquettes personnalisées par jointure
- permet de gérer toutes les mises à jour (ajouts, suppressions, mises à jour)
- **Nécessite une opération de mise à jour pour chaque champ d'étiquetage modifié (LblX, LblY, Size, Color... )**

