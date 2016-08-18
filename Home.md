2016/08/11 
To Do List:
1. Remove core class (Format and Feature into core lib dir: src)
2. Format class must obey the single duty principle. Just take charge of 
  formatting data source to FE built in Feature Object.
3. VectorSource accept Feature Objects as data source. 
  and call forRender fucntion to format feature to coordinates.
4. add new Array(VectorSource.featurecollections) to store the input Features!! previous VectorSource.features work as rendering data source.
5. Provide addFeature function to dynamically push New Feature to featurecollections.