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

## Model设计
采用技术: Spring Data JPA
* ORM技术, 屏蔽数据库和SQL, 开发直接面向业务领域, 根据业务直接推演出的模型, 任何人都很容易理解.
* 基于注释的数据库表结构映射, 无需写建表SQL, 自动建表.
* 配合辅助代码生成工具, 有极高的开发效率
技术难点之一: Model之间的关联关系需要深入理解后才能设计出合理的模型
* 一对一(OneToOne)
* 一对多(OneToMany)
* 多对一(ManyToOne)
* 多对多(ManyToMany)
技术难点之二: Model的继承, 支持三种类型, 没有优劣之分, 需要根据业务选择最适合的策略
* 每类一表策略
* 所有类共享一表策略
* 子类关联策略
Model类清单举例:
```
/**
 * 服务器数据模型
 */
@Entity
public class Server {

    @Id @GeneratedValue
    private PK id;

    /**
     * 所属集群
     */
    @ManyToOne
    private Cluster cluster;

    /**
     * 服务器编号
     */
    @NotBlank
    @Length(max = 20)
    @Column(unique = true, nullable = false, length = 20)
    private String no;

    /**
     * 服务器名称
     */
    @NotBlank
    @Length(max = 200)
    @Column(unique = true, nullable = false, length = 200)
    private String name;

    /**
     * 服务器IP
     */
    @NotBlank
    @Length(max = 100)
    @Column(unique = false, nullable = false, length = 100)
    private String ip;
}
/**
 * 服务器集群数据模型
 */
@Entity
public class Cluster {

    @Id @GeneratedValue
    private PK id;

    /**
     * 集群内的服务器列表
     */
    @OneToMany(mappedBy = "cluster")
    private List<Server> servers = new ArrayList<>();

    /**
     * 集群编号
     */
    @NotBlank
    @Length(max = 20)
    @Column(unique = true, nullable = false, length = 20)
    private String no;

    /**
     * 集群名称
     */
    @NotBlank
    @Length(max = 100)
    @Column(unique = false, nullable = false, length = 100)
    private String name;
}
```
## Repository实现
采用技术: Spring Data JPA + QueryDSL
* 简化查询逻辑, 只需声明接口, 无需代码实现.
* 复杂查询无缝支持SQL
* 采用通用查询框架QueryDSL,构建类型安全的SQL查询语句,适合动态组合条件查询
SpringDataJPA支持多种创建查询的方式, 下面逐个讲解
### 基于方法名创建查询
常用查询关键字：And,Or,Between, LessThan, GreaterThan,Like,OrderBy,Asc,Desc ...

常用查询
```
List<User> findByLastname(String lastname);

// Enables the distinct flag for the query
List<Person> findDistinctPeopleByLastnameOrFirstname(String lastname, String firstname);

// Enabling ignoring case for an individual property
List<Person> findByLastnameIgnoreCase(String lastname);
// Enabling ignoring case for all suitable properties
List<Person> findByLastnameAndFirstnameAllIgnoreCase(String lastname, String firstname);

// Enabling static ORDER BY for a query
List<Person> findByLastnameOrderByFirstnameAsc(String lastname);
List<Person> findByLastnameOrderByFirstnameDesc(String lastname);

// Enabling dynamic order for a query
List<User> findByLastname(String lastname, Sort sort);

// 分页（包含排序）
Page<User> findByLastname(String lastname, Pageable pageable);
```
关联对象的属性作为查询条件
```
Server 中的 Cluster中有name，按name查询
List<Server> findByClusterName(String clusterName);
```

限制查询条数关键字 first 或 top
```
User findFirstByOrderByLastnameAsc();
User findTopByOrderByAgeDesc();
List<User> findFirst10ByLastname(String lastname, Sort sort);
```
Count 聚合查询
```
Long countByLastname(String lastname);
```
删除 delete、remove
```
Long deleteByLastname(String lastname);
List<User> removeByLastname(String lastname);
```
基于SQL的查询
@Query 的基本用法
```
@Query("select u from User u where u.emailAddress = ?1")
User findByEmailAddress(String emailAddress);

@Query("select u from User u where u.firstname like %?1")
List<User> findByFirstnameEndsWith(String firstname);

@Query("select u from User u where u.firstname like %?1")
Page<User> findByFirstnameEndsWith(String firstname, Pageable pageable);
```
@Query 使用 SpEL 表达式 【entityName】代替实际的Entity名，优点是Entity改名也不影响
```
@Query("select u from #{#entityName} u where u.lastname = ?1")
List<User> findByLastname(String lastname);
```
@Query 自定义结果集
```
@Query("SELECT NEW mypackage.EmployeeDetail(COUNT(e), e.name, e.salary) FROM Employee e GROUP BY e.name, e.salary")
List<EmployeeDetail> findByLastname(String lastname);
```
### 基于QueryDSL的动态查询
基于编程式的拼接查询条件,实现类型安全的SQL查询

首先声明自定义接口
```
/**
 * MovieCodeRepositoryCustom
 */
public interface MovieCodeRepositoryCustom {
    Page<MovieCode> searchAll(final Searchable searchable, final Pageable pageable);
}
```
实现上面的接口
```
@Repository
public class MovieCodeRepositoryImpl extends AbstractRepository
        implements MovieCodeRepositoryCustom {

    @Override
    protected Class<?> getModelClass() {
        return MovieCode.class;
    }

    @Override
    public Page<MovieCode> searchAll(final Searchable searchable, final Pageable pageable) {
        final QMovieCode qMovieCode = QMovieCode.movieCode;
        final BooleanBuilder where = new BooleanBuilder();

        // 影片编码
        if (searchable.hasKey("filmCode")) {
            where.and(qMovieCode.filmCode.contains(searchable.getStrValue("filmCode")));
        }
        //影片发布名称
        if (searchable.hasKey("filmName")) {
            where.and(qMovieCode.filmName.contains(searchable.getStrValue("filmName")));
        }
        //影片名称
        if (searchable.hasKey("name")) {
            where.and(qMovieCode.movieGrabInfo.name.contains(searchable.getStrValue("name")));
        }
        //影片类别
        if (searchable.hasKey("cate")) {
            where.and(qMovieCode.movieGrabInfo.cate.eq(searchable.getIntValue("cate")));
        }
        final Page<MovieCode> modelPage = super.search(where, pageable, qMovieCode);
        return modelPage;
    }
}
```

***

## Service 业务逻辑层实现
采用技术: Spring Core 和 String Transaction
Service层主要实现业务逻辑, 框架层面能做的,主要在对象的依赖注入和事务的支撑
以一个简单的例子结束本层的介绍

首先声明服务接口
```
/**
 * 集群服务接口
 */
public interface ClusterService {

    /**
     * 根据ID获取资源
     *
     * @param model
     * @return Id所指向的资源实例
     * @throws 当Id所指向的资源不存在时，抛CustomRuntimeException异常
     */
    Cluster getCluster(Long id);

    /**
     * 创建
     *
     * @param model
     * @return 创建后的对象
     */
    Cluster createCluster(Cluster model);

    /**
     * 更新
     *
     * @param model
     * @return 修改后的对象
     */
    Cluster updateCluster(Cluster model);

    /**
     * 删除
     *
     * @param id
     * @return
     */
    void deleteCluster(Long id);

    /**
     * 添加服务器到集群
     *
     * @param clusterId
     * @param serverId
     */
    void addServer(Long clusterId, Long serverId);

    /**
     * 从集群移除服务器
     *
     * @param clusterId
     * @param serverId
     */
    void removeServer(Long clusterId, Long serverId);
}
```
然后定义接口实现类
```
/**
 * ClusterService 实现类
 */
@Service         // ①  @Service注解标明这是一个Service实现
@Transactional   // ②  @Tansactional注解,实现对事务的支持
public class ClusterServiceImpl implements ClusterService {
    // ③ 自动注入依赖的对象
    @Autowired
    private ClusterRepository clusterRepository;
    @Autowired
    private ServerService serverService;
    @Autowired
    private ClusterNotificationService clusterNotificationService;

    @Override
    public Cluster getCluster(@NonNull final Long id) {
        final Cluster model = this.clusterRepository.findOne(id);
        if (model == null) {
            throw new CustomRuntimeException("404", String.format("查找的资源[%s]不存在.", id));
        }
        return model;
    }

    @Override
    public Cluster createCluster(final Cluster model) {
        return this.clusterRepository.save(model);
    }

    @Override
    public Cluster updateCluster(final Cluster model) {
        return this.clusterRepository.save(model);
    }

    @Override
    public void deleteCluster(@NonNull final Long id) {
        this.clusterRepository.delete(id);
    }

    @Override
    public void addServer(final Long clusterId, final Long serverId) {
        final Cluster cluster = this.getCluster(clusterId);
        final Server server = this.serverService.getServer(serverId);
        if (server.getType() != cluster.getServerType()) {
            throw new CustomRuntimeException("406", "服务器的类型与集群不符, 不能添加.");
        }
        server.setCluster(cluster);
        server.setStatus(ServiceStatus.offline); // 默认离线
        this.serverService.updateServer(server);
    }

    @Override
    public void removeServer(final Long clusterId, final Long serverId) {
        final Cluster cluster = this.getCluster(clusterId);
        final Server server = this.serverService.getServer(serverId);
        if (server.getStatus() != ServiceStatus.offline) {
            throw new CustomRuntimeException("406", "上线的服务器不能移除集群, 请先将服务器下线再移除.");
        }
        if (server.getCluster() != cluster) {
            throw new CustomRuntimeException("406", "服务器不在该集群, 不能执行操作.");
        }
        server.setStatus(null);
        server.setCluster(null);
        this.serverService.updateServer(server);
    }
}
```

***

## Controller 和 Convertor实现 (MVC层)
采用技术: Spring MVC, 支持多种View视图, 默认返回Json格式数据
Controller和Convertor层是很薄的一层,主要对请求数据进行简单的属性校验, 并将请求调度给具体的业务处理.

要求熟悉掌握常用的注解
@RestController
@RequestMapping (地址映射)
@PathVariable (http请求路径中包含的参数)
@RequestBody (http请求body的数据)
@Valid (对http请求body的数据执行校验)
@RequestParam (请求的参数 Http请求的参数 URL中 ? 后面的参数)
@RequestHeader (Http请求中header的参数)
代码举例:
Controller
```
/**
 * Cluster的管理接口
 *
 * @author auto
 */
@Slf4j
@RestController
@RequestMapping("/w/clusters")
public class ClusterController {
    @Autowired
    private ClusterService clusterService;
    @Autowired
    private ClusterRepository clusterRepository;
    @Autowired
    private ClusterConvertor clusterConvertor;

    /**
     * 取得分页数据
     *
     * @param pageable 分页+排序参数
     * @return 分页数据
     */
    @RequestMapping(method = {RequestMethod.GET, RequestMethod.POST})
    public PageResultDTO<ClusterDTO> page(final Pageable pageable,
            @RequestParam(required = false) final ServerType serverType) {
        Page<Cluster> models = null;
        if (serverType == null) {
            models = this.clusterRepository.findAll(pageable);
        } else {
            models = this.clusterRepository.findAllByServerType(serverType, pageable);
        }
        return this.clusterConvertor.toResultDTO(models);
    }

    /**
     * 取得详细数据
     *
     * @param id 资源ID
     * @return 资源详细
     */
    @RequestMapping(value = "/{id}", method = RequestMethod.GET)
    public ResultDTO<ClusterDTO> get(@PathVariable final Long id) {
        final Cluster model = this.clusterService.getCluster(id);
        return this.clusterConvertor.toResultDTO(model);
    }

    /**
     * 新建操作
     *
     * @param clusterDTO 新建资源的DTO
     * @return 新建资源
     */
    @RequestMapping(method = RequestMethod.POST)
    public ResultDTO<ClusterDTO> create(@RequestBody @Valid final ClusterDTO clusterDTO) {
        Cluster model = this.clusterConvertor.toModel(clusterDTO);
        model = this.clusterService.createCluster(model);
        if (ClusterController.log.isInfoEnabled()) {
            ClusterController.log.info("{} instance {} was created.", Cluster.class.getSimpleName(), model.getId());
        }
        return this.clusterConvertor.toResultDTO(model);
    }

    /**
     * 更新操作
     *
     * @param clusterDTO 更新资源的DTO
     * @return 更新后资源
     */
    @RequestMapping(value = "/{id}", method = RequestMethod.PUT)
    public ResultDTO<ClusterDTO> update(@PathVariable final Long id, @RequestBody @Valid final ClusterDTO clusterDTO) {
        clusterDTO.setId(id);
        final Cluster model = this.clusterConvertor.toModel(clusterDTO);
        this.clusterService.updateCluster(model);
        if (ClusterController.log.isInfoEnabled()) {
            ClusterController.log.info("{} instance {} was updated.", Cluster.class.getSimpleName(), model.getId());
        }
        return this.clusterConvertor.toResultDTO(model);
    }

    /**
     * 删除操作
     *
     * @param Id 资源ID
     * @return
     */
    @RequestMapping(value = "/{id}", method = RequestMethod.DELETE)
    public ResultDTO<Void> delete(@PathVariable final Long id) {
        this.clusterService.deleteCluster(id);
        if (ClusterController.log.isInfoEnabled()) {
            ClusterController.log.info("{} instance {} was deleted.", Cluster.class.getSimpleName(), id);
        }
        return ResultDTO.success();
    }
}
```
Convertor
```
/**
 * ClusterConvertor
 */
@Component
public class ClusterConvertor extends AbstractConvertor<Cluster, ClusterDTO> {

    @Autowired
    private ClusterService clusterService;
    @Autowired
    private IdGenerator noGenerator;

    @Override
    public Cluster toModel(final ClusterDTO dto) {
        if (dto.isNew()) {//新增
            return this.constructModel(dto);
        } else {//更新
            return this.updateModel(dto);
        }
    }

    @Override
    public ClusterDTO toDTO(final Cluster model) {
        if (model == null) {
            return null;
        }
        final ClusterDTO dto = new ClusterDTO();
        dto.setId(model.getId());
        if (model.getServers() != null) {
            dto.setServers(model.getServers().size());
            model.getServers().forEach(server -> {// 计算在线的服务器数和没有响应的服务器数
                if (server.getStatus() == ServiceStatus.online) {
                    dto.setServers(dto.getServers() + 1);
                }
                if (server.getRunningStatus() == RunningStatus.noresponse) {
                    dto.setNoresponseServers(dto.getNoresponseServers() + 1);
                }
            });
        }
        dto.setNo(model.getNo());
        dto.setName(model.getName());
        dto.setDomain(model.getDomain());
        dto.setHost(model.getHost());
        dto.setServerType(model.getServerType());
        dto.setRestPort(model.getRestPort());
        return dto;
    }

    // 构建新Model
    private Cluster constructModel(final ClusterDTO dto) {
        final Cluster model = new Cluster();
        model.setNo(this.noGenerator.generateCode());
        model.setName(dto.getName());
        model.setDomain(dto.getDomain());
        model.setHost(dto.getHost());
        model.setServerType(dto.getServerType());
        model.setRestPort(dto.getRestPort());

        return model;
    }

    // 更新Model
    private Cluster updateModel(final ClusterDTO dto) {
        final Cluster model = this.clusterService.getCluster(dto.getId());
        model.setName(dto.getName());
        model.setDomain(dto.getDomain());
        model.setHost(dto.getHost());
        model.setServerType(dto.getServerType());
        model.setRestPort(dto.getRestPort());

        return model;
    }
}
```
## 代码自动生成工具包
为了简化开发流程，bizfuse提供了代码自动生成的工具包，能根据model自动生成相应的Repository、Service、DTO、Convertor类的模板代码。 开发人员需要在模板代码的基础上适当修改和裁剪，已满足具体业务需求

引入代码生成工具的流程如下：

* 添加依赖包
```
    <dependency>
        <groupId>com.leadingsoft.bizfuse</groupId>
        <artifactId>bizfuse-source-generator</artifactId>
    </dependency>
```
* 提供两种代码生成方式，一种是工程下实现代码生成的调用类（侵入式），一种是以Java Application方式直接调用工具包里的类，分别举例如下：
// 侵入式写法，在工程顶层包下新建类（eclipse开发，拷贝粘贴下面的代码就行）
```
import com.leadingsoft.bizfuse.sourcegenerator.GeneratorStarter;

public class SourceGenerator {

    enum Output {
        file, console
    }

    /**
     * 请按照如下方式配置启动参数: <br>
     * 1. Model包路径: <br>
     * modelBasePackage=cn.com.lyg.model <br>
     * 2. Model数组，逗号分隔: <br>
     * models=User,Member,Role <br>
     * 3. 输出方式，默认控制台打印， file则输出到文件: <br>
     * output=file <br>
     * 4. 是否覆盖原文件，输出方式为file时才生效。默认不覆盖原文件: <br>
     * overrid=true <br>
     ***************** 参考配置******************* <br>
     * modelBasePackage=cn.com.lyg.model <br>
     * models=User,Member,Role <br>
     * output=file <br>
     * override=true <br>
     ***************** 参考配置******************* <br>
     */
    public static void main(final String[] args) throws ClassNotFoundException {

        /////////////////////////////////////////////////////////////////////////////
        ///// 配置参数
        /////////////////////////////////////////////////////////////////////////////
        final String modelBasePackage = "cn.lds.uap.model";
        // 多个model用逗号分割，请注意逗号间不要留空格
        final String models = "AuthenticationLog,Tenant";

        final Output output = Output.console; // console 或 file
        final boolean override = false; // 除非万不得已，默认不要覆盖本地文件

        /////////////////////////////////////////////////////////////////////////////
        ///// 调用生产代码逻辑，下面的代码不要修改
        /////////////////////////////////////////////////////////////////////////////
        GeneratorStarter.main(new String[] {
                "modelBasePackage=" + modelBasePackage,
                "models=" + models,
                "output=" + output.name(),
                "override=" + override
        });
    }

}
```
//非侵入时写法，需要对工程新建 Java Application 的运行配置
1. 选择工程，右键-> Run As -> Run Configrations...
2. 弹窗选择 Java Application 右键-> New
3. 弹窗配置 Main Class：的内容 com.leadingsoft.bizfuse.sourcegenerator.GeneratorStarter
4. Arguments Tab页配置入口参数 Program arguments
modelBasePackage=cn.com.lyg.model
models=User,Member,Role
output=file
override=false
5. 配置完成，运行即可

## 参考文档
SpringBoot 微服务框架（简化传统基于Spring框架开发配置的复杂度）
http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/
https://github.com/qibaoguang/SpringStudy
https://github.com/qibaoguang/Spring-Boot-Reference-Guide

SpringMVC + Security（安全、身份验证）
http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/
http://docs.spring.io/spring-security/site/docs/4.0.3.RELEASE/reference/htmlsingle/

JPA + Hibernate
http://docs.spring.io/spring-data/jpa/docs/1.9.2.RELEASE/reference/html/
http://www.ibm.com/developerworks/cn/opensource/os-cn-spring-jpa/index.html