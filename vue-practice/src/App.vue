<script setup>
import {onMounted, ref} from "vue";

    const name= ref("Sagar Dhugana");
    const status=ref("active");
    const tasks= ref(['Task one', "TAsk two", "Task three"]);
    const newTask = ref('');

    const toggleStatus= ()=>{
      if(status.value ==="active"){
        status.value= "pending"
      }else if(status.value ==='pending'){
        status.value= "inactive"
      }else{
        status.value= "active "
      }
    };
//to add task 
    const addTask= ()=>{
      if(newTask.value.trim() !== ''){
        tasks.value.push(newTask.value);
        newTask.value= '';
      }

    };
    const deteteTask=(index)=>{
      tasks.value.splice(index,1);
    };
    onMounted(async ()=>{
      try{
        const response= await fetch('https://jsonplaceholder.typicode.com/todos');
        const data= await response.json();
        tasks.value= data.map((task)=>task.title)

      }catch(error){
        console.log(error);
      }
    });
    
 
</script>


<template>

  <h1>{{name}}</h1>
  <p v-if="status.value=== 'active'">{{ name}} is active</p>
  <p v-else-if="status.value === 'pending'">{{ name }} is pending</p>
  <p v-else>{{ name }} is inactive</p>

  <form @submit.prevent="addTask">
    <label for="newTask">Add Task</label>
    <input type="text" id="newTask" name="newTask" v-model="newTask"/><br>
    <button type="submit">Submit</button>
  </form>


  <h3>Tasks:</h3>
 <ul>
  <li v-for="(task,index) in tasks"  :key="task"><span>
    {{ task }}
  </span>
  <button @click="deteteTask(index)">x</button>
</li>
 </ul>

 <br/>

 <!-- <button v-on:click="toggleStatus">Change status</button> -->
   <button @click="toggleStatus">Change status</button>


</template>

<style scoped>
h1{
  color: rgba(255, 0, 0, 0.527)
}
</style>
