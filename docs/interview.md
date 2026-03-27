# 面试常见追问（精简）

以下用第一人称整理，回答时按真实参与度裁剪。

**Q：项目整体架构？**  
Spring Boot + Spring Cloud Alibaba，网关 + 认证 + 核心业务（Market）+ 公共模块；Nacos、OpenFeign、MyBatis、Redis 等按实际使用说明。

**Q：Maven 与 POM？**  
Maven 管依赖与标准构建生命周期；POM 描述项目、依赖、插件与资源。

**Q：几十上百个指标怎么处理？**  
基础指标 SQL 聚合；衍生指标 Java 算；高频读可走预计算或缓存；产出给前端图表与导出。

**Q：做过哪些后端优化？**  
联合索引与执行计划、SQL 改写、分页与批量读写、热点预计算表、Redis 缓存、EasyExcel 流式导出。

**Q：怎么保证指标合理？**  
抽样与 SQL/Java 双算对账、指标间恒等式校验、异常波动打标、缓存与 DB 定期对齐。

**Q：如果重做一版会改什么？**  
缓存策略更细（冷热分层或动态过期）、实时或准实时链路、Redis 高可用、指标规则配置化等——按你真实思考说一两点即可。

**Q：参考过哪些资料？**  
官方文档（EasyExcel、Spring Boot Redis、Spring Cloud Alibaba）、《高性能 MySQL》等，据实列举。
