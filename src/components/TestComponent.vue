<template>
        <div class = "Header">
            <h1>Учетные записи
                <button @click="showModal = true" class="AddButton">+</button>
                <UserModalComponent
                :visible="showModal"
                @close="showModal = false"
                @create="handleCreateUser"/>
            </h1>                   
        </div>
        <div class = "SupportMessage">
            <h2>
                <img src="../assets/faq.png" width="20" height="20">
                <div class="MessageText">
                    для указания нескольких меток для одной пары логин/пароль используйте разделитель ;
                </div>
            </h2>
        </div>
        <div class="TableHeader">         
            <table>
                <th>Метка</th>
                <th>Тип записи</th>
                <th>Логин</th>
                <th>Пароль</th>
            </table>
        </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import UserModalComponent from './UserModel.vue'
import { AddUser } from './UserCardComponent.vue'
import { User } from './UserCardComponent.vue'

const showModal = ref(false)

const handleCreateUser = (user: { tags: string, accountType: string, login: string ,password: string}) => {
    const newUser = ref<User>({login: user.login, password: user.password, accountType: user.accountType, tags: user.tags});
    AddUser(newUser.value);
}
</script>

<style scoped>
.MessageText{
    padding-left: 5px;
}
.SupportMessage h2{
    display: flex;
    align-items: center; 
    background-color: rgb(201, 201, 201);
    padding-right: 5px;
    padding: 2px;
    border: 1px solid black ;
    padding-left: 5px;
    border-radius: 7px;
    font-size: 20px;
    font-weight: normal;
}
.Header h1{
    text-align: left;
    padding-left: 1%;   
    font-weight: bold;
    color: rgb(0, 0, 0);
}
.Header{
    width: 140%;
    margin-left: -120px;
    margin-top: -70px;
    border: 6px color rgb(72, 72, 72);
    padding: 5px;
    padding-left: 15px;
    background-color: rgb(72, 72, 72);
}
.TableHeader{
    padding: 0 20px;
}
table {
    width: 88%;
    margin-top: 10px;
    margin-left: 3%;
}
th{
    width: 10%;
    text-align: center;
    font-weight:bold;
}
.AddButton {
    border-radius: 5px;
    border: 1px solid rgb(100, 100, 100);
    background-color: rgb(120, 120, 120);
    font-size: 30px;
    width: 50px;
    height: 50px;
    cursor: pointer;
}
</style>