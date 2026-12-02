<template>
    <div id="skillz_container">
        <button id="skillz_card" style="display: flex; flex-direction: row; align-items: center;" @click="handleClick(true)"><p>Go</p><span><img src="../assets/Go.png"/></span></button>
        <button id="skillz_card" style="display: flex; flex-direction: row; align-items: center;"><p>Rust</p><span><img src="../assets/rust-dark.svg"/></span></button>
        <button id="skillz_card" style="display: flex; flex-direction: row; align-items: center;"><p>HTML</p><span><img src="../assets/html-5.png"/></span></button>
        <button id="skillz_card" style="display: flex; flex-direction: row; align-items: center;"><p>TypeScript</p><span><img src="../assets/typescript.png"/></span></button>
    
    </div>
</template>


<script setup>
const gopherEmit = defineEmits(['changeGopher'])

function handleClick(value) {
    gopherEmit("changeGopher", value)
}
</script>
<style>
    #skillz_container {
        margin-top: 2rem;
        display: grid;
        grid-template-columns: repeat(2, minmax(100px, 1fr));
        gap: 1rem;  
    }
    #skillz_container p {
        padding: 1rem;
        width: 50px;
        }
    #skillz_container img {
        width: 25px;
        height: 25px;
    }
    #skillz_card {
        white-space: nowrap;
        background-color: #1e1e1e;
        border: 1px solid #333;
        border-radius: 5px;
        padding: 0.5rem;
        cursor: pointer;
        transition: background-color 0.3s ease, transform 0.3s ease;
    }
    #skillz_card:hover {
        border:#335 solid 1px;
        transform: scale(1.011);
        cursor: default;
    }
    #skillz_card span {
        margin-left: 12rem;
    }
</style>