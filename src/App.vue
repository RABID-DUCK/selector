<script setup>
import { ref } from "vue";
import database from "./database.json";

const data = ref(database);
const leftItems = ref([]);
const rightItem = ref(null);
const maxLength = 6;

const isActive = (item) => {
  return leftItems.value.some(i => i.id === item.id);
}

const addLeftItem = (item) => {
  if (leftItems.value.length === 6 && !isActive(item)) return;

  const index = leftItems.value.findIndex(i => i.id === item.id)

  if (index !== -1) {
    leftItems.value.splice(index, 1);
  } else {
    leftItems.value.push(item);
  }
}
</script>

<template>
  <div class="selected-items-wrapper">
   <div class="select-left-wrap">
     <div class="select-left-wrapper">
       <template v-if="leftItems.length > 0">
         <div v-for="item in leftItems" :key="item.id" class="item">
           {{ item.name }}
         </div>
       </template>
     </div>

     <div class="quantity">{{ leftItems.length }} / {{ maxLength }}</div>
   </div>

    <div class="selected-right-wrapper">
      <div v-if="rightItem" class="item">
        {{ rightItem.name }}
      </div>
    </div>
  </div>

  <div class="items-list-wrapper">
    <div class="items-left">
      <template v-if="data?.left">
        <div v-for="item in data.left" :key="item.id" @click="addLeftItem(item)" :class="['item', 'item-in-list', { active: isActive(item) }]">
          {{ item.name }}
        </div>
      </template>
    </div>

    <div class="items-right">
      <template v-if="data?.right">
        <div v-for="item in data.right" :key="item.id" :class="['item item-in-list', rightItem?.id === item.id && 'active']" @click="rightItem = item">
          {{ item.name }}
        </div>
      </template>
    </div>
  </div>
</template>