# IE下date-picker数据加载问题
若对 date-picker做v-model数据绑定timeA,则在IE下更改timeA的值,date-picker数据并不发生改变,若在date=picker初始化之前赋值可以,解决方案手动赋值.方案如下
``` javascript
<el-date-picker ref='aaa' v-model='timeA'><el-date-picker>
在需要改变值处
this.$refs.aaa.userInput = '2017-01-01';
```
# IE下出现加载不出页面问题
原因:引入elementUI已在main.js中使用Vue.use,在实际写代码是会有自动引入现象,删除引用即可,实例如下
``` javascript
//mport ElInput from '../../node_modules/.../lib/ElInput'
export defalult(){
components:{
//ElInput 
}
}
即可
```
