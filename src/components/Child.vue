<template>
    <div class="child">
        <h3>我是child组件（子）</h3>
        <Son/>
    </div>
</template>

<script>
import Son from'./Son'
export default {
    name:'Child',
    components:{Son}
}
</script>

<style scoped>
.child{
    background-color: rgb(244, 143, 143);
    padding: 10px;
}
</style>