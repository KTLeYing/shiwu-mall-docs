# 商品多规格 SKU 设计方案

## 范围与兼容

商品最多3个规格维度，每维最多10个值，最多100个SKU组合；规格名最多16字、规格值最多32字，首尾空格归一化后不重复。后台生成组合并批量填写售价、库存，支持单个SKU启停。金额为整数分，库存为非负整数。无规格商品继续使用原默认SKU，升级不改变已有SKU ID、购物车归属和订单历史

## 请求和响应合同

沿用`POST /api/admin/product/save`，增加`specifications:[{name,values:string[]}]`、`skus:[{id?,specValues:string[],price,stock,status:1|0}]`；原price/stock字段继续兼容旧单规格客户端。规格顺序对应specValues，组合不重复，每行必须来自定义值集合；缺失组合允许不售卖。商品版本统一保护整次编辑

详情`GET /api/{admin|h5}/product/detail/{id}`增加`specifications`、`skus`和`maxPrice`、`totalStock`；SKU行返回`id,name,specValues,price,stock,reservedStock,status,statusDesc`。H5只返回启用SKU，后台返回全部。原skuId、price、stock作为代表SKU和最低售价/可售库存兼容字段，不作为结算依据。列表按商品分页，一商品一行，价格筛选与排序按启用SKU最低价；分类/上下架规则不变

购物车增加skuName；订单试算、明细和库存列表增加skuName，订单明细保存规格文字快照。下单按请求skuId读取该SKU真实价格、库存、归属和启用状态，不能再拿商品代表SKU与请求比较。立即购买前端验证所选SKU属于当前商品。再次购买按商品ID跳详情重新选规格，不复用历史价格

## 持久化与并发

商品增加specifications_json保存维度定义，SKU增加spec_key、spec_values_json、status；唯一键从product_id改为(product_id,spec_key)，组合键采用长度前缀编码避免分隔符冲突。新旧脚本同时维护，已有MySQL使用可重复product_sku_upgrade.sql，保留原数据且默认规格键为空字符串。订单明细增加sku_name快照，旧数据填默认规格

商品编辑先分类→商品→按ID排序SKU加锁。原SKU的组合身份不可改绑，修改组合新增SKU；移除仅停用，不删除SKU，有预占时不得停用。库存上下界仍包含预占；禁用SKU不允许新加购/下单，但已创建订单的支付/取消/超时/退款继续处理。查询/列表不能因多SKU JOIN倍增。历史商品删除继续遵守待支付/待退款保护，不破坏快照

## 页面和验收

后台规格输入、组合生成、批量售价库存、行内必填/重复提示，表格内滚动；H5显示可选值、选中价格库存，缺货/无效组合禁用购买。商品图片仍最多10张

验证旧单规格兼容、多维组合、重复/越权SKU拒绝、编辑冲突、多SKU价格筛选去重、购物车两规格独立、订单快照、支付取消退款各SKU库存正确、多实例并发最后库存。完成双端真实接口和浏览器选择规格下单流程
