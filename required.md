v-ms-required

在html标签中，直接加 v-model 和 v-ms-required ，会自动去监听 这个表单元素的值，如果是自定义组建的话需要写成
v-ms-required=“{key:'name'}”
类似这样
```
<tree-combox  name="gc_pid" :data="categoryTree" :value.sync="goodsCategory.gc_pid" select-type="All" value-field="gc_id" display-field="gc_name" v-ms-required="{key:'goodsCategory.gc_pid'}"></tree-combox>
```
