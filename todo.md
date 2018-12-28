# todo
* 添加编码code字段√
* 数据转换√
* 只返回id 代替返回整个Entity 首页样点列表 样地列表 样方列表 物种列表√
* 建立照片表 √ 添加 picture_id√
* 梳理上传逻辑√
* 利用@Relation可以达到getLandWithAllPlot的效果×
* 拍照功能√
* 照片浏览功能√
* 生成Id方式修改，去掉短横杠√
* 处理样地 样方 temp_saves_tate 放弃后删除的逻辑 应该硬删除 然后触发级联删除机制 相关照片也是级联删除√
* 在update insert方法中更新update_at create_at√
* softDelete支持√
* 去掉canAddxxx的限制√
* main页面的fragment共用viewmodel√
* 建立中间表√
* 级联样方的处理√
* 根据wiki修改数据库字段√
* tempsave之后意外关闭 tempsave的保留在数据库里面怎么处理√
* 地图界面marker美化 放大
* //TODO userid1
* 设置页面
* User建立和获取
* 登录注册功能
* 上传数据功能
* 从服务器同步数据的功能
* 地图界面同时显示样地和样点数据
* 分开数据库保存picture 如果分开存的话 会触发级联删除机制 但是自动删除记录的话 记录被删除了 图片却保留了下来（本地和OSS端） 拟解决的思路就是已经传到OSS的就不通过app端进行操作 本地的可以定期自动清理或者用户选择手动清理
* 物种库