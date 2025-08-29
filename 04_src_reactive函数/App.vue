<template>
  <h1>一个人的信息</h1>
  <h2 v-show="person.name">姓名:{{ person.name }}</h2>
  <h2>年龄:{{ person.age }}</h2>
  <h2>工作：{{ person.job.type }}</h2>
  <h2>薪水：{{ person.job.salary }}</h2>
  <h2>爱好:{{ person.hobby }}</h2>
  <h2 v-show="person.sex">性别:{{ person.sex }}</h2>
  <h2>测试一下:{{ person.a.b.c }}</h2>
  <button @click="changeInfo">修改个人信息</button>
  <button @click="addSex">添加一个sex属性</button>
  <button @click="deleteName">删除一个name属性</button>
</template>

<script>
import { reactive } from 'vue'
export default {
  name: 'App',
  setup() {
    //数据
    let person = reactive({
      name: '张三',
      age: 18,
      job: {
        type: '前端工程师',
        salary: '30k'
      },
      hobby:['抽烟','喝酒','烫头'],
      a:{
        b:{
          c:666
        }
      }
    })


    //方法
    function changeInfo() {
      person.name = '李斯',
      person.age= 25
      //console.log(job);
      person.job.type = 'UI设计师'
      person.job.salary = '45k'
      person.hobby[0] = '睡觉'
      person.a.b.c=9999
    }

    function addSex(){
      person.sex='女'
    }

    function deleteName(){
      delete person.name 
    }

    //返回一个对象（常用）
    return {
      person,
      changeInfo,
      addSex,
      deleteName
    }

  }
}
</script>
