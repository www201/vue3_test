<template>
  <Demo @hello="showHelloMsg" msg="发财发财" who="你！">
   <template v-slot:school>
   <span>尚硅谷</span>
   </template>
  </Demo>
</template>

<script>
import Demo from './components/Demo';
export default {
  name: 'App',
  components:{Demo},
  setup(){
    
    function showHelloMsg(value){
      alert(`我是App组件,你触发了hello事件,我收到的数据是:${value}`)
    }

    return {
      showHelloMsg
    }
  }
}
</script>
