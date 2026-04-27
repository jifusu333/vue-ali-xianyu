<template>
	<div class="goodsbox">
        <ul class="goodslist">
	        <li v-for="(data, index) in goodslist" :key="data.id || index">
	          <div class="item" @click="goToBuy(data)">
	            <img :src="data.src" class="typelist-img">
	            <div class="info">
	              <p class="typelist-title">{{data.title}}</p>
	              <p class="typelist-desc">{{data.desc}}</p>
	              <div class="bottom-info">
	                <span class="price">¥{{data.price}}</span>
	                <span class="location" v-if="data.location">{{data.location}}</span>
	              </div>
	            </div>
	          </div>
	          <div class="favorite-btn" @click.stop="toggleFavorite(data, index)">
	            <img :src="isFavorite(data) ? '../assets/images/爱心_.png' : '../assets/images/赞.png'" alt="收藏">
	          </div>
	    	</li>    
        </ul>
	</div>
</template>
<script>
	export default {
		props: {
       	 goodslist: {
       	 	type: Array
       	 }
       },
       methods: {
         goToBuy(data) {
           this.$store.dispatch('setNews', data)
           this.$router.push({path: '/buy'})
         },
         isFavorite(item) {
           const favorites = this.$store.state.mutation.favorites || []
           return favorites.some(fav => fav.id === item.id)
         },
         toggleFavorite(item, index) {
           const favorites = this.$store.state.mutation.favorites || []
           const isFav = favorites.some(fav => fav.id === item.id)
           
           if (isFav) {
             this.$store.dispatch('removeFavorite', item.id)
           } else {
             this.$store.dispatch('addFavorite', item)
           }
         }
       }
	}
</script>
<style style="css" scoped>
*{
	margin: 0;
	padding: 0;
}
ul,li{
	list-style: none;
}
.item{
	text-decoration: none;
	display: flex;
	align-items: flex-start;
}
.goodsbox{
	padding-top: .4rem;
    border-bottom: .8rem solid #f3f3f3;   
}
.goodslist{
    width: 98%;
    height: auto;
    margin: auto;
    overflow: hidden;
}
.goodslist li{
    position: relative;
    display: flex;
    align-items: flex-start;
    padding: 1rem;
    border-bottom: 1px solid #f0f0f0;
    background-color: #fff;
}
.goodslist li:last-child {
    border-bottom: none;
}
.typelist-img{
    width: 8rem;
    height: 8rem;
    border-radius: .4rem;
    object-fit: cover;
    flex-shrink: 0;
}
.info {
    flex: 1;
    margin-left: 1rem;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    min-height: 8rem;
}
.typelist-title{
    font-size: 1.5rem;
    color: #333;
    font-weight: 500;
    margin-bottom: .4rem;
    line-height: 1.4;
    display: -webkit-box;
    -webkit-box-orient: vertical;
    -webkit-line-clamp: 2;
    overflow: hidden;
}
.typelist-desc{
    color: #999;
    font-size: 1.2rem;
    margin-bottom: .6rem;
    display: -webkit-box;
    -webkit-box-orient: vertical;
    -webkit-line-clamp: 1;
    overflow: hidden;
}
.bottom-info {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
.price {
    font-size: 1.8rem;
    color: #ff5000;
    font-weight: 600;
}
.location {
    font-size: 1.1rem;
    color: #999;
    background-color: #f5f5f5;
    padding: .2rem .5rem;
    border-radius: .2rem;
}
.favorite-btn {
    position: absolute;
    right: 1rem;
    bottom: 1rem;
    width: 2.4rem;
    height: 2.4rem;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    z-index: 10;
}
.favorite-btn img {
    width: 2rem;
    height: 2rem;
}
</style>
