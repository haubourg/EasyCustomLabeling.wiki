***
**Warning:** manual Labeling should only be used after having tested all automated labeling placement options. 
QGIS 2 now offers advanced capacities to compute the best placement and even can tune all labels options with fields or expression. 

**Manual labeling should only be used for fixed scale use cases, since labels are "pinned" to a definite place, probably sub optimal when zooming in/out and when adding other labeled layers.** 
***

1. Open some vector data layers you want to label
2. Select the layer you need to label in layers registry (blue highlight). If you need to label only some features, select them and you will be asked to label selected objects only
3. click EasyCustomLabeling button (or via menu entry)   ![ECL_button](https://dl.dropboxusercontent.com/u/72368800/EasyCustomLabeling/ToolBar_button.png)
4. Dialog to choose the field to use for labeling (you can modify it later in layer's labeling options):
![field choice dioalog image](https://dl.dropboxusercontent.com/u/72368800/EasyCustomLabeling/field_choice_dialog.png)

5. The labeling layer is generated and added as "Label_mylayername" assuming selected layer's title is mylayername.  

![labeling layer image](https://dl.dropboxusercontent.com/u/72368800/EasyCustomLabeling/labeling_layer1.png)

You are now ready to use all labeling tools. See [How to customize labels ?](https://github.com/haubourg/EasyCustomLabeling.wiki.git)

_Note: If you have more than 500 objects in your layer or layer's selection, you will be warned of a potential huge layer. Maybe you should only label a sub selection ?_


![labeling on selection only image](https://dl.dropboxusercontent.com/u/72368800/EasyCustomLabeling/labeling_on_selection_only.png)


