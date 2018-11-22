### 级联操作 “cascade=All” 的使用场景
* 主表和关联表有“强烈”的所属关系。
* 在业务上有[关联表] 从属于 [主表] 的含义。
* 主表删除， 关联的子表数据也连带删除。
如果满足上面的条件，可以在主表的Model上使用级联操作注释， 简化代码流程。

“cascade=All” 的作用
* 主表新建操作级联新建从表数据
* 主表更新操作级联更新、新建或删除从表数据
* 主表删除操作级联删除从表数据

“制片商” 和 “制片商的股份” 代码举例, 变更点仅在主表Model、主表Convertor和主表DTO：
* 一个“制片商”有多条“制片商股份”
* 新建“制片商”时，同时创建多条“制片商股份”
* 更新“制片商”时，同时新建、更新或删除其“制片商股份”信息
* 删除“制片商”时，其“制片商股份”也一并删除

Model设计
```
/**
 * 制片商
 *
 * @author CCW
 */
@Getter
@Setter
@Entity
public class Producer extends AbstractAuditModel {

    private static final long serialVersionUID = 1L;

    // ① 关联的“制片商股份”需要 Cascade 注释
    @OneToMany(mappedBy = "producer", cascade = CascadeType.ALL)
    private List<ProducerShareholder> shareholders = new ArrayList<>();

    /**
     * 名称
     */
    @NotBlank
    @Length(max = 128)
    @Column(nullable = false, length = 128)
    private String name;

    /**
     * 法人
     */
    @NotBlank
    @Length(max = 50)
    @Column(nullable = false, length = 50)
    private String legalPerson;

    /**
     * 不可用
     */
    private boolean disabled = false;

    /**
     * 法人登记证书编号
     */
    @NotBlank
    @Length(max = 128)
    @Column(nullable = false, length = 128)
    private String legalPersonCerNum;

    /**
     * 法人登记证书有效期至
     */
    @Temporal(value = TemporalType.DATE)
    private Date legalPersonCerValidDate;

    /**
     * 电话
     */
    @Length(max = 64)
    @Column(length = 64)
    private String mobile;

    /**
     * 电子邮件
     */
    @NotBlank
    @Length(max = 64)
    @Column(nullable = false, length = 64)
    private String email;

    /**
     * 地址
     */
    @Length(max = 512)
    @Column(length = 512)
    private String address;

    /**
     * 经营范围
     */
    @Length(max = 512)
    @Column(length = 512)
    private String businessScope;

    /**
     * 业务联系人
     */
    @Length(max = 64)
    @Column(length = 64)
    private String contactPerson;

}
```

制片商股份 model
```
/**
 * 制片商股份
 *
 * @author CCW
 */
@Getter
@Setter
@Entity
public class ProducerShareholder extends AbstractAuditModel {

    private static final long serialVersionUID = 6751284295866740352L;

    @NotNull
    @ManyToOne
    private Producer producer;

    /**
     * 名称
     */
    @NotBlank
    @Length(max = 50)
    @Column(nullable = false, length = 50)
    private String shareholderName;

    /**
     * 国籍
     */
    @Length(max = 20)
    @Column(length = 20)
    private String shareholderBelongs;

    /**
     * 参股比例
     */
    private BigDecimal ratio;

}
```

Repository 实现没有特殊要求，略

Service 实现，由于从表都通过主表级联操作，所有只保留主表的Service，从表没有Service
```
/**
 * ProducerService 实现类
 */
@Service
@Transactional
public class ProducerServiceImpl implements ProducerService {

    @Autowired
    private ProducerRepository producerRepository;

    @Override
    public Producer getProducer(@NonNull final Long id) {
        final Producer model = this.producerRepository.findOne(id);
        if (model == null) {
            throw new CustomRuntimeException("404", String.format("查找的资源[%s]不存在.", id));
        }
        return model;
    }

    @Override
    public Producer createProducer(final Producer model) {
        return this.producerRepository.save(model);
    }

    @Override
    public Producer updateProducer(final Producer model) {
        return this.producerRepository.save(model);
    }

    @Override
    public void deleteProducer(@NonNull final Long id) {
        this.producerRepository.delete(id);
    }
}
```
Controller 实现，由于从表都通过主表级联操作，所有只保留主表的Controller，从表没有Controller
```
/**
 * Producer的管理接口
 *
 * @author auto
 */
 @Slf4j
@RestController
@RequestMapping("/w/producers")
public class ProducerController {
    @Autowired
    private ProducerService producerService;
    @Autowired
    private ProducerRepository producerRepository;
    @Autowired
    private ProducerConvertor producerConvertor;

    /**
     * 取得分页数据
     *
     * @param pageable 分页+排序参数
     * @return 分页数据
     */
    @RequestMapping(value = "/page", method = {RequestMethod.GET, RequestMethod.POST})
    public PageResultDTO<ProducerDTO> page(final Pageable pageable) {
        final Page<Producer> models = this.producerRepository.findAll(pageable);
        return this.producerConvertor.toResultDTO(models);
    }

    /**
     * 取得详细数据
     *
     * @param id 资源ID
     * @return 资源详细
     */
    @RequestMapping(value = "/{id}", method = RequestMethod.GET)
    public ResultDTO<ProducerDTO> get(@PathVariable final Long id) {
        final Producer model = this.producerService.getProducer(id);
        return this.producerConvertor.toResultDTO(model);
    }

    /**
     * 新建操作
     *
     * @param producerDTO 新建资源的DTO
     * @return 新建资源
     */
    @RequestMapping(method = RequestMethod.POST)
    public ResultDTO<ProducerDTO> create(@RequestBody @Valid final ProducerDTO producerDTO) {
        final Producer model = this.producerConvertor.toModel(producerDTO);
        this.producerService.createProducer(model);
        if (log.isInfoEnabled()) {
            log.info("{} instance {} was created.", Producer.class.getSimpleName(), model.getId());
        }
        return this.producerConvertor.toResultDTO(model);
    }

    /**
     * 更新操作
     *
     * @param producerDTO 更新资源的DTO
     * @return 更新后资源
     */
    @RequestMapping(value = "/{id}", method = RequestMethod.PUT)
    public ResultDTO<ProducerDTO> update(@PathVariable final Long id, @RequestBody @Valid final ProducerDTO producerDTO) {
        producerDTO.setId(id);
        final Producer model = this.producerConvertor.toModel(producerDTO);
        this.producerService.updateProducer(model);
        if (log.isInfoEnabled()) {
            log.info("{} instance {} was updated.", Producer.class.getSimpleName(), model.getId());
        }
        return this.producerConvertor.toResultDTO(model);
    }

    /**
     * 删除操作
     *
     * @param Id 资源ID
     * @return
     */
    @RequestMapping(value = "/{id}", method = RequestMethod.DELETE)
    public ResultDTO<Void> delete(@PathVariable final Long id) {
        this.producerService.deleteProducer(id);
        if (log.isInfoEnabled()) {
            log.info("{} instance {} was deleted.", Producer.class.getSimpleName(), id);
        }
        return ResultDTO.success();
    }
}
```
Convertor 实现， 主表的Convertor中，转DTO和转Model时，添加对从表数据的集成
```
/**
 * ProducerConvertor
 */
@Component
public class ProducerConvertor extends AbstractConvertor<Producer, ProducerDTO> {

    @Autowired
    private ProducerService producerService;
    @Autowired
    private ProducerShareholderConvertor producerShareholderConvertor;

    @Override
    public Producer toModel(final ProducerDTO dto) {
        if (dto.isNew()) {//新增
            return this.constructModel(dto);
        } else {//更新
            return this.updateModel(dto);
        }
    }

    @Override
    public ProducerDTO toDTO(final Producer model) {
        if (model == null) {
            return null;
        }
        final ProducerDTO dto = new ProducerDTO();
        dto.setId(model.getId());
        dto.setName(model.getName());
        dto.setLegalPerson(model.getLegalPerson());
        dto.setDisabled(model.isDisabled());
        dto.setLegalPersonCerNum(model.getLegalPersonCerNum());
        dto.setLegalPersonCerValidDate(model.getLegalPersonCerValidDate());
        dto.setMobile(model.getMobile());
        dto.setEmail(model.getEmail());
        dto.setAddress(model.getAddress());
        dto.setBusinessScope(model.getBusinessScope());
        dto.setContactPerson(model.getContactPerson());

        dto.setShareholders(this.producerShareholderConvertor.toListDTO(model.getShareholders()));
        return dto;
    }

    // 构建新Model
    private Producer constructModel(final ProducerDTO dto) {
        final Producer model = new Producer();
        model.setName(dto.getName());
        model.setLegalPerson(dto.getLegalPerson());
        model.setDisabled(dto.isDisabled());
        model.setLegalPersonCerNum(dto.getLegalPersonCerNum());
        model.setLegalPersonCerValidDate(dto.getLegalPersonCerValidDate());
        model.setMobile(dto.getMobile());
        model.setEmail(dto.getEmail());
        model.setAddress(dto.getAddress());
        model.setBusinessScope(dto.getBusinessScope());
        model.setContactPerson(dto.getContactPerson());

        // 构造子表
        this.initSubModels(dto, model);
        return model;
    }

    // 更新Model
    private Producer updateModel(final ProducerDTO dto) {
        final Producer model = this.producerService.getProducer(dto.getId());
        model.setName(dto.getName());
        model.setLegalPerson(dto.getLegalPerson());
        model.setDisabled(dto.isDisabled());
        model.setLegalPersonCerNum(dto.getLegalPersonCerNum());
        model.setLegalPersonCerValidDate(dto.getLegalPersonCerValidDate());
        model.setMobile(dto.getMobile());
        model.setEmail(dto.getEmail());
        model.setAddress(dto.getAddress());
        model.setBusinessScope(dto.getBusinessScope());
        model.setContactPerson(dto.getContactPerson());

        // 构造子表
        this.initSubModels(dto, model);

        return model;
    }

    // 加载子表数据
    private void initSubModels(final ProducerDTO dto, final Producer model) {
        final List<ProducerShareholder> subModels = dto.getShareholders().stream()
                .filter(shareholderDTO -> {
                    return !shareholderDTO.isDeleted();
                }).map(shareholderDTO -> {
                    final ProducerShareholder shareholder = this.producerShareholderConvertor.toModel(shareholderDTO);
                    shareholder.setProducer(model);
                    return shareholder;
                }).collect(Collectors.toList());

        model.setShareholders(subModels);
    }
}
```
从表的Convertor略

DTO 实现， 主表的DTO中， 集成子表的DTO

```
/**
 * 制片商
 *
 * @author CCW
 */
@Getter
@Setter
public class ProducerDTO extends AbstractDTO {

    private List<ProducerShareholderDTO> shareholders;

    /**
     * 名称
     */
    @NotBlank
    @Length(max = 128)
    private String name;

    /**
     * 法人
     */
    @NotBlank
    @Length(max = 50)
    private String legalPerson;

    /**
     * 不可用
     */
    private boolean disabled = false;

    /**
     * 法人登记证书编号
     */
    @NotBlank
    @Length(max = 128)
    private String legalPersonCerNum;

    /**
     * 法人登记证书有效期至
     */
    private Date legalPersonCerValidDate;

    /**
     * 电话
     */
    @Length(max = 64)
    private String mobile;

    /**
     * 电子邮件
     */
    @NotBlank
    @Length(max = 64)
    private String email;

    /**
     * 地址
     */
    @Length(max = 512)
    private String address;

    /**
     * 经营范围
     */
    @Length(max = 512)
    private String businessScope;

    /**
     * 业务联系人
     */
    @Length(max = 64)
    private String contactPerson;

}
```