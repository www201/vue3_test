<template>
    <h4>当前求和为：{{ sum }}</h4>
    <button @click="sum++">点我++</button>&nbsp;
    <h2>姓名:{{ name }}</h2>
    <h2>年龄:{{ age }}</h2>
    <h2>薪资:{{ job.j1.salary }}k</h2>
    <h2 v-show="person.car">车辆信息:{{ person.car }}</h2>
    <button @click="name += '~'">修改姓名</button>&nbsp;
    <button @click="age++">增长年龄</button>&nbsp;
    <button @click="job.j1.salary++">点我涨薪</button>&nbsp;
    <button @click="showRawPerson">输出最原始的person</button>&nbsp;
    <button @click="addCar">给人添加一台车</button>&nbsp;
    <button v-show="person.car" @click="person.car.name+='$K'">换车名</button>&nbsp;
    <button v-show="person.car" @click="changPrice">价格++</button>&nbsp;
</template>

<script>
import { reactive, toRefs, ref,toRaw, markRaw} from 'vue'

export default {
    name: 'Demo',
    setup() {
        //数据
        let sum = ref(0)
        let person = reactive({
            name: '张三',
            age: 18,
            job: {
                j1: {
                    salary: 20
                }
            }
        })

        function showRawPerson(){
            const p=toRaw(person)
            p.age++
            console.log(p);
           // console.log(person);
        }

        function addCar(){
           let car={name:'奔驰',price:40}
           person.car=markRaw(car)
        }

        function changPrice(){
            person.car.price++
            console.log(person.car.price)
        }

        //返回一个对象（常用）
        return {
            sum,
            ...toRefs(person),
            person,
            showRawPerson,
            addCar,
            changPrice
        }
    }
}
</script>
