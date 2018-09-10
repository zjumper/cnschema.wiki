### 1. summary属性和desc属性的区别是什么？

【Peng】：很多类型同时拥有summary和desc属性，并且其内容通常重复度比较高（desc包含summary内容），可否只保留一个？

### 2. sub_type属性的作用

【Peng】：根据数据和补充说明，sub_type属性的意义是标识对象的行业分类或分类标签，用cnschema的category属性对应是否合适？

### 3. publication类型及其has_technology属性

【Peng】：从补充说明来看，publication的语义更接近于“期刊”这个概念，而不是学术界通常所说的“发表的论文或著作（Publication）”。cnschema中定义了Periodical概念 http://cnschema.org/Periodical ， 是否语义上更匹配？如果还不准确，也可以构造一个新的CreativeWork的子类类表示。

另外，如果publication是期刊的话，用has_technology属性表示其关注的领域，似乎语义上有些歧义。因为并不是某期刊“拥有”某技术，而是它“关注”某技术。

### 4. Technology和Algorithm类型的关系

【Peng】：严格来说，technology技术和algorithm算法并没有必然的上下位关系吧？比如排序算法，很难说它是一种什么技术。通常我们理解都是说算法是数学、逻辑等理论研究的产物，而技术则一定是相对成熟稳定的操作方法、工艺等。我觉得完全可以把这两者的概念独立开，但是设计属性，让两者产生关联。


### 5. UseCase和Example的区别

【Peng】：对于产品（Product）的应用案例来说，Use Case和Example所表达的内容基本相同，是否可以合并成一个？比如UseCase？Example感觉过于宽泛，不够精确，容易引起误解。