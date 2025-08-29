<template>
    <h2>当前求和为:{{ sum }}</h2>
    <button @click="sum++">点我+1</button>
    <hr>
    <h2>当前点击时鼠标坐标为：x：{{ point.x }}，y：{{ point.y }}</h2>
</template>

<script>
import { ref } from 'vue'
import usePoints from '../hooks/usePoints'
export default {
    name: 'Demo',
    setup() {
        //数据
        let sum = ref(0)
        const point = usePoints()

        //返回一个对象（常用）
        return {
            sum,
            point
        }
    }

}
</script>
