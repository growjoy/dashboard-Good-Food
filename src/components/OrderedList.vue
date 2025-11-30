<template>
  <div class="card">
    <h3>Most Ordered Food</h3>
    <p class="text-muted">Adipisicing elit, sed do eiusmod tempor</p>

    <div style="margin-top:14px;">
      <div class="item" v-for="food in foods" :key="food.name">
        <img :src="food.img" class="thumb" />
        <div>
          <div style="font-weight:700;">{{ food.name }}</div>
          <div class="text-muted">IDR {{ food.price }}</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data(){ return {
    foods:[
      { name:'Fresh Salad Bowl', price:'45.000', img:'https://i.imgur.com/hp7G2F7.png' },
      { name:'Chicken Noodles', price:'75.000', img:'https://i.imgur.com/ZXybE8n.png' },
      { name:'Smoothie Fruits', price:'45.000', img:'https://i.imgur.com/CyXn3Dg.png' },
      { name:'Hot Chicken Wings', price:'45.000', img:'https://i.imgur.com/UMv4kBi.png' }
    ]
  }},
}
</script>
