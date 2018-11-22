# 开发规约
## 数据访问的基本原则
1. 基础的Model操作，JPA实现
2. 能够使用JPA动态查询方法匹配实现的，JPA实现 findByNameEqAndAgeGreateThen 问题点： And、Or的组合，优先级 没有办法
3. 复杂条件查询，And、Or组合 qslQuery实现，规避@Query的使用(尽可能不使用)
4. 动态条件查询 qslQuery实现，规避@Query的使用
5. 聚合查询（Sum、Count类） qslQuery实现，规避@Query的使用 使用自定义Bean进行结果返回

## Repository开发的基本原则
Repository的继承
1. 不使用CrudReposity等复杂的实现
2. 使用基础的Repository进行自己定义，有关JPA的操作需 要显式声明使用
Repository的返回数据类型
1. 没有特殊情况，对于数据实体使用Model进行返回
2. 对于聚合类，使用中间Bean作为返回

## DTO和Model和Bean的关系
1. 关于前端接口，使用DTO和Bean（聚合类）进行数据表现
2. DTO和Model之间使用Convertor进行转换
3. 平台内部组件之间（Controller、Service之间，Service内部之间）传递参数可以使用自定义的Bean
4. 聚合类的数据结果承载使用自定义Bean

## Module的引入
1. 对于不同业务组件，使用Module进行分割（业务上包隔离）
2. Module有自己的Model、Repository、Bean、Service、Controller、DTO、Convertor
3. Module之间可以通过其他Module的Repository进行Model的查询引用
4. 禁止项： Module之间不可以通过其他Module的Repository进行Model的更新操作；需要使用其他Module的Service进行更新操作（以业务为接口进行封装）

## REST接口编写规则
参考链接 REST API 编写规范

## 开发流程
