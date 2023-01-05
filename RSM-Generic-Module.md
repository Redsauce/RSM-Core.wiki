### Description
The generic module allows to display all the elements of various types of items, in a tree structure.  
The hierarchy of the tree is determined by the properties of type identifier and multi-identifier that, within one type of item, refer to another.

### Configuration
In order to enable generic modules in RSM we must map the following system properties using the Relationships RSM module:

**configuration.module.genericModule.name**  
It is the name that the module will have for the user in RSM.

**configuration.module.genericModule.description**  
It is a brief description that will appear under the title

**configuration.module.genericModule.logo**  
It is the logo that the module will show to the user.

**configuration.module.genericModule.base**  
It is the number of the type of item that will be the first level inside the tree.  
It could be several different types of items. In this case the values will be separated by commas.

**configuration.module.genericModule.allowed**  
It is a list of numbers, separated by commas, that represents all the types that will be represented in the tree, including those that form the first level.

**configuration.module.genericModule.ignoredProperties**  
These are the property numbers, separated by commas, that will not be taken into account when building the tree.  
By default the module uses all the properties of the allowed item types to build the tree; with this parameter we can make the module ignore certain properties, such as those that can give rise to circular relationships (an item type with a property that refers to itself).
