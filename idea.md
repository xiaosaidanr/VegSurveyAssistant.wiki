## idea
* 上传的方式：可以把所有的数据库操作单独用一个数据表记录下来，字段包括用户ID、操作、数据库名、数据唯一ID、操作时间等，上传的时候遍历此表去查询需要上传的操作
* 针对样方属于样方的情况：建立plot_plot的中间数据表，包括id，parent_id，parent_type，child_id，child_type，create_at，update_at，upload_at，delete_at字段（未完!!!!!!!!!!!!!!!!!!!）
* 腾讯bugly热更新