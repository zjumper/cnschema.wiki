### 1. summary属性和desc属性的区别是什么？

【Peng】：很多类型同时拥有summary和desc属性，并且其内容通常重复度比较高（desc包含summary内容），可否只保留一个？

【CZ】: summary为标准文字描述、定义或主体官方介绍（200字内），desc会包含完整的富文本介绍及描述信息且并没有字数限制；如只保留一个，建议保留summary

【Peng】：那最终我将summary属性映射到chschema的description属性就OK了。

【CZ】: 是的，可以；问题：如summary和desc同时出现时，是保留summary还是desc？

【Peng】：确定映射到category属性，并且优先使用summary值。

CLOSED

### 2. sub_type属性的作用

【Peng】：根据数据和补充说明，sub_type属性的意义是标识对象的行业分类或分类标签，用cnschema的category属性对应是否合适？

【CZ】: 可以的

CLOSED

### 3. publication类型及其has_technology属性

【Peng】：从补充说明来看，publication的语义更接近于“期刊”这个概念，而不是学术界通常所说的“发表的论文或著作（Publication）”。cnschema中定义了Periodical概念 http://cnschema.org/Periodical ， 是否语义上更匹配？如果还不准确，也可以构造一个新的CreativeWork的子类类表示。

【CZ】:Publications类别包含部分期刊，也包括任何的发表途径，与semanticsholar数据中的venue字段类似；在语义上与现有的cnschema中的publisher较为类似；在进行数据开放时有必要调整为更符合语义情景的名称

【Peng】：我查了一下，cnschema中publisher（出版商）只是一个属性，其值域是Organization，所以也不合适。所以，我们需要新构造一个概念，比如Venue？

【CZ】: 添加新概念，或者也可以将publisher映射为一种特殊的organization

另外，如果publication是期刊的话，用has_technology属性表示其关注的领域，似乎语义上有些歧义。因为并不是某期刊“拥有”某技术，而是它“关注”某技术。

【CZ】是的，这个字段的命名在进行数据开放时有必要进行调整

【Peng】：调整成focusTechnology如何？

【CZ】: 可以的

【Peng】：根据与其他老师的讨论，创建新的Venue概念，结合问题4的讨论，将has_technology属性映射到现有的specialty属性。

CLOSED

### 4. Technology和Algorithm类型的关系

【Peng】：严格来说，technology技术和algorithm算法并没有必然的上下位关系吧？比如排序算法，很难说它是一种什么技术。通常我们理解都是说算法是数学、逻辑等理论研究的产物，而技术则一定是相对成熟稳定的操作方法、工艺等。我觉得完全可以把这两者的概念独立开，但是设计属性，让两者产生关联。

【CZ】我们将technology类别作为一个总母类别，在其之下包括众多子分类，如：Algorithm, Model, Methodology, Task Domain, Element, Theory, Strategy..等等多种子分类（category），样例数据结构为了优化自身应用端调用使用了统一的technology label进行标注，在进行数据开放时可以调整拆分为多类具体的技术类别，如算法、模型、方法、人物领域、理论、策略、工艺等。

【Peng】：经过与OpenKG其他老师的讨论，建议把Technology和Algorithm合并到原有的Specialty概念中，再用category属性具体区分。

CLOSED

### 5. UseCase和Example的区别

【Peng】：对于产品（Product）的应用案例来说，Use Case和Example所表达的内容基本相同，是否可以合并成一个？比如UseCase？Example感觉过于宽泛，不够精确，容易引起误解。

【CZ】UseCase的作用是一个分类类别(category），Example是具体的应用案例；此两类不太适合合并，但在进行数据开放时有必要调整为更符合语义情景的名称

【Peng】：@CZ 能给出Example概念的实例数据么？样本数据里只有UseCase的实例数据。

【CZ】: 没问题，example 示例数据已递交。