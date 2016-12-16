Codename Bulgur
===

Bulgur lets you make *data presentations* through commented maps, graphs or timelines, then export your presentation wherever you want on the web.

WIP ...

# Application Vocabulary

Bulgur makes *data presentations*, which aim at making an argumentative point through the presentation of one or several datasets.

## Data presentation = visualizations + slides

A *data presentation* is composed of one or several *visualizations* and some slides that make use of them.

## Visualization = dataset + vis type

Visualizations are defined by the combination of a dataset and a visualization type.

## Slide = views + comment

*Data presentations* are made of *slides*, which each associate a particular state of the presentation's visualizations and a comment made of markdown/html content.

## View = visualization + parameters + data mapping

The particular state of a visualization is called a *view*. A view is defined by a set of parameters for displaying the visualization : parameters such as color palettes, algorithmic settings (e.g. gravity for a network), and with data mapping (translations between data genuine dimensions and visualization-related dimensions). 

Therefore, to insist on the specificity of that vocabulary choice, a view corresponds to a precise picture, a visualization does not as is it more abstract and just define the invariant parameters for the views being displayed in the presentation.
