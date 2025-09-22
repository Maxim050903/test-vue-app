<template>
    <div v-for="(user) in users" :key="user.login"  class="user-card">    
    <div class="checkLocal" v-if="user.accountType === 'Локальная'"> 
      <input tags="tags" v-model="user.tags" type="text" style="width: 23%;"/>
      <input accounType="accountType" v-model="user.accountType" type="text" style="width: 23%;"/>
      <input login="login" v-model="user.login" type="text" style="width: 23%;"/>
      <input v-model="user.password" password="password" type="password" style="width: 23%;"/>
      <button class="ButtonDelete" @click="deleteUser(user.login)"><img src="../assets/tresh.png" width="30" height="30"></button>
    </div>
    <div class="checkLocal" v-else>
      <input tags="tags" v-model="user.tags" type="text" style="width: 23%;"/>
      <input accounType="accountType" v-model="user.accountType" type="text" style="width: 23%;"/>
      <input login="login" v-model="user.login" type="text" style="width: 46%;"/>
      <button class="ButtonDelete" @click="deleteUser(user.login)"><img src="../assets/tresh.png" width="30" height="30"></button>
    </div>
    </div>
</template>

<script lang="ts">
import { defineComponent, ref } from 'vue';

export interface User{
    login: string;
    password: string;
    accountType: string;
    tags: string;
}
const users = ref<User[]>([{ login: 'user1', password: 'pass1', accountType: 'Локальная', tags: 'tag1; tag2' },
        { login: 'user2', password: 'pass2', accountType: 'LPAD', tags: 'tag3' }]);

export default defineComponent({
  setup() {
    const loading = ref(false);
    
    // Функция для получения данных
    const fetchUsers = async () => {
      loading.value = true;

      // Например, получаем из API, тут для примера используем локальный массив
      // В реальности заменится на fetch или axios
      //const fetchedUsers: User[] = [
        // Тут могут быть запросы к backend
      //];
      //users = fetchedUsers;
      loading.value = false;
    };

    return {
      deleteUser,
      users,
      fetchUsers,
      loading
    };
  }
});

export function AddUser(newUser: User){
  users.value.push(newUser);
}

function deleteUser(login:string){
  users.value = users.value.filter(user => user.login !== login);
}

</script>

<style scoped>
.user-card {      
    padding: 10px;
    margin-top: 10px;  
    background-color: #898686;                
    border: 2px solid #000000;         
    border-radius: 50px; 
    width: 100%;                                      
}
.checkLocal > * {
  box-sizing: border-box;
  text-align: center;
  padding: 10px;                  
  font-size: 1.2em;               
  border: 1px solid #515151;         
  border-radius: 50px;
  margin-left: 5px;         
  outline: none;     
}
.ButtonDelete{
    background-color: transparent;
    border-color: transparent;
    cursor:pointer;
    margin-left: 0px;
    width: 30px;
    border-radius: 50px;
}
</style>