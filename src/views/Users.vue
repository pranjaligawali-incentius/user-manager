<template>
    <h2>User List</h2>
    <h2>Add/Edit Student</h2>
    <input v-model="newUser" placeholder="Enter Username">
    <button v-if="currentIndex==null" @click="addUser">Add</button>
    <button v-else @click="EditItem()">Save</button>
      <ul>
        <li v-for="(user,index) in users" >
        {{ user }}
        <button @click="EditUser(index)">Edit</button>
        <button @click="deleteUser(index)">Delete</button> </li>

        
        <!--<button v-else="newUser !==''" @click="editUSer">Edit</button>-->
    </ul>

   
   

</template>
<script setup>

import { ref } from 'vue'
const newUser=ref("")
const users=ref([])
const newVal=ref("")
const currentIndex=ref(null)


function addUser(){
    if(newUser.value !==""){
           users.value.push(newUser.value)
           newUser.value=""
   
}}


function EditUser(index){
    console.log(index)
   if(users.value!==''){
   newUser.value=users.value[index]; 
  
   currentIndex.value=index
   
  
   }
}
function EditItem()
{
  
  newVal.value=newUser.value;
  users.value[currentIndex.value]=newVal.value
  newUser.value=''
  newVal.value=''
  currentIndex.value=null;

}
function deleteUser(index){
    console.log(index)
    console.log(users)
    users.value.splice(index,1)

}

</script>
