2016/08/11 
**To Do List:**

* Remove core class (Format and Feature into core lib dir: src)

* **Format** class must obey the single duty principle. Just take charge of 
  formatting data source to FE built in Feature Object.

* **VectorSource** accept Feature Objects as data source. 
  and call forRender fucntion to format feature to coordinates.

* add new Array(VectorSource.featurecollections) to store the input Features!! previous VectorSource.features work as rendering data source.

* Provide **addFeature** function to dynamically push New Feature to featurecollections.