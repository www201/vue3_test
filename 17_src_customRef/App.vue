<template>
  <input type="text" v-model="keyWord">
  <h3>{{ keyWord }}</h3>
</template>

<script>
import { ref, customRef } from 'vue';
export default {
  name: 'App',
  setup() {
    //自定义一个ref——myRef
    function myRef(value,delay) {
      let timer
      return customRef((track, trigger) => {
        return {
          get() {
            console.log(`有人从myRef这个容器中读取数据了，我要把${value}返还给他`);
            track()//通知Vue追踪返回数据——value的变化
            return value
          },
          set(newValue) {
            console.log(`有人把myRef这个容器的数据改为了：${newValue}`);
            //会抖动，定时器不断开启
          /*   setTimeout(() => {
              value = newValue
              trigger()//通知Vue重新解析模板
            }, delay) */

            //防抖，每次进来都关闭定时器
            clearTimeout(timer)
            timer=setTimeout(() => {
              value = newValue
              trigger()//通知Vue重新解析模板
            }, delay)
          }
        }
      })

    }
    // let keyWord=ref('hello')//使用Vue提供的ref
    let keyWord = myRef('hello',500)//使用自定义的ref
    return {
      keyWord
    }
  }
}
</script>
