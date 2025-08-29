<template>
    <h1>一个人的信息</h1>
    <h2>姓名:{{ person.name }}</h2>
    <h2>年龄:{{ person.age }}</h2>
    <button @click="test">触发hello自定义事件</button>
    <slot name="school"></slot>
</template>

<script>
import { reactive } from 'vue'
export default {
    name: 'Demo',
    props: ['msg', 'who'],
    emits: ['hello'],
    setup(props, context) {
        // console.log('----setup-----',props);
        console.log('----setup-----', context);
        // console.log('---setup---',context.attrs) //相当与Vue2中的$attrs
        // console.log('---setup---',context.emit) //触发自定义事件的。
        console.log('---setup---',context.slots) //插槽


        //数据
        let person = reactive({
            name: '张三',
            age: 18
        })

        //方法
        function test() {
            context.emit('hello', 666)
        }

        //返回一个对象（常用）
        return {
            person,
            test
        }
    }
}
</script>
