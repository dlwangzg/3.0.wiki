# 开发规约
## 数据访问的基本原则
1. 基础的Model操作，JPA实现
2. 能够使用JPA动态查询方法匹配实现的，JPA实现 findByNameEqAndAgeGreateThen 问题点： And、Or的组合，优先级 没有办法
3. 复杂条件查询，And、Or组合 qslQuery实现，规避@Query的使用(尽可能不使用)
4. 动态条件查询 qslQuery实现，规避@Query的使用
5. 聚合查询（Sum、Count类） qslQuery实现，规避@Query的使用 使用自定义Bean进行结果返回