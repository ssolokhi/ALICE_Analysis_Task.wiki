# O<sup>2</sup> Analysis Framework

## Data Structure 

In O<sup>2</sup> (stands for _OnlineOffline_), data is taken continuously and stored in **timeframes** - data collections for a period of 10 ms. The main difference compared to analyzing Run2 data is the absence of unambiguous track-to-vertex correspondence. For this reason the data is now represented by tables that are related by index columns. These tables can be joined to get access to additional information from subdetectors, MC, etc.

## Additional Information

For more information, please consult [the official documentation](https://aliceo2group.github.io/analysis-framework/docs/basics-tasks/Introduction.html)