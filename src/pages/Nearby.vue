<template>
	<div class="wrap">
		<div class="head">
			<div class="back" @click="goBack">
				<img src="../assets/images/返回.png" alt="">
			</div>
			<div class="title">附近商品</div>
			<div class="location-info">
				<span class="icon">📍</span>
				<span class="text">{{currentCity}}</span>
			</div>
		</div>
		<div class="block"></div>
		
		<div class="distance-filter">
			<span 
				class="filter-item" 
				:class="{active: currentDistance === distance}" 
				v-for="distance in distanceOptions" 
				:key="distance"
				@click="filterByDistance(distance)">
				{{distance}}公里内
			</span>
		</div>
		
		<div class="goods-list" v-if="filteredGoods.length > 0">
			<div class="goods-item" v-for="(item, index) in filteredGoods" :key="item.id || index" @click="goToBuy(item)">
				<img :src="item.src" class="goods-img">
				<div class="goods-info">
					<h3 class="goods-title">{{item.title}}</h3>
					<p class="goods-desc">{{item.desc}}</p>
					<div class="goods-bottom">
						<span class="price">¥{{item.price}}</span>
						<span class="distance">{{item.distance}}公里</span>
					</div>
				</div>
				<div class="favorite-btn" @click.stop="toggleFavorite(item)">
					<img :src="isFavorite(item) ? '../assets/images/爱心_.png' : '../assets/images/赞.png'" alt="收藏">
				</div>
			</div>
		</div>
		
		<div class="empty-state" v-else>
			<img src="../assets/images/noresult.png" alt="">
			<p class="empty-text">附近暂无商品</p>
		</div>
	</div>
</template>
<script>
import { Toast } from 'mint-ui'
export default {
	data() {
		return {
			currentCity: '杭州市',
			currentDistance: 5,
			distanceOptions: [1, 3, 5, 10],
			nearbyGoods: []
		}
	},
	computed: {
		filteredGoods() {
			return this.nearbyGoods.filter(item => item.distance <= this.currentDistance)
		}
	},
	mounted() {
		this.loadNearbyGoods()
	},
	methods: {
		goBack() {
			this.$router.push({path: '/'})
		},
		loadNearbyGoods() {
			this.nearbyGoods = [
				{
					id: 'nearby_1',
					title: '二手iPhone 13 Pro 256G',
					desc: '自用半年，9成新，配件齐全',
					src: '../static/img1.png',
					price: '4500',
					distance: 0.8,
					location: '西湖区'
				},
				{
					id: 'nearby_2',
					title: '小米空气净化器 Pro',
					desc: '几乎全新，只用过几次',
					src: '../static/img2.png',
					price: '1200',
					distance: 1.5,
					location: '拱墅区'
				},
				{
					id: 'nearby_3',
					title: '索尼PS5 游戏机',
					desc: '光驱版，带2个手柄和3张游戏碟',
					src: '../static/img3.png',
					price: '3800',
					distance: 2.3,
					location: '滨江区'
				},
				{
					id: 'nearby_4',
					title: '戴森吸尘器 V10',
					desc: '国行正品，配件齐全',
					src: '../static/img4.png',
					price: '2500',
					distance: 3.1,
					location: '上城区'
				},
				{
					id: 'nearby_5',
					title: 'MacBook Pro 14寸 M1 Pro',
					desc: '16G+512G，在保到明年',
					src: '../static/img5.png',
					price: '12000',
					distance: 4.5,
					location: '余杭区'
				},
				{
					id: 'nearby_6',
					title: 'Switch OLED版',
					desc: '带塞尔达和马里奥卡带',
					src: '../static/img6.png',
					price: '2000',
					distance: 6.2,
					location: '萧山区'
				},
				{
					id: 'nearby_7',
					title: 'iPad Air 4代',
					desc: '256G WIFI版，带笔',
					src: '../static/img7.png',
					price: '3500',
					distance: 8.7,
					location: '临安区'
				}
			]
		},
		filterByDistance(distance) {
			this.currentDistance = distance
			Toast(`已筛选${distance}公里内的商品`)
		},
		goToBuy(data) {
			this.$store.dispatch('setNews', data)
			this.$router.push({path: '/buy'})
		},
		isFavorite(item) {
			const favorites = this.$store.state.mutation.favorites || []
			return favorites.some(fav => fav.id === item.id)
		},
		toggleFavorite(item) {
			const favorites = this.$store.state.mutation.favorites || []
			const isFav = favorites.some(fav => fav.id === item.id)
			
			if (isFav) {
				this.$store.dispatch('removeFavorite', item.id)
				Toast('已取消收藏')
			} else {
				this.$store.dispatch('addFavorite', item)
				Toast('已加入收藏夹')
			}
		}
	}
}
</script>
<style lang="css" scoped>
.wrap {
	width: 100%;
	min-height: 100vh;
	background-color: #f5f5f5;
}
.head {
	width: 100%;
	height: 4.4rem;
	display: flex;
	align-items: center;
	background-color: #ffda44;
	position: fixed;
	top: 0;
	left: 0;
	right: 0;
	z-index: 100;
}
.back {
	width: 3rem;
	height: 3rem;
	display: flex;
	align-items: center;
	justify-content: center;
	margin-left: .5rem;
}
.back img {
	width: 2.4rem;
	height: 2.4rem;
}
.title {
	flex: 1;
	text-align: center;
	font-size: 1.6rem;
	font-weight: 600;
	color: #333;
}
.location-info {
	display: flex;
	align-items: center;
	padding: 0 1rem;
	font-size: 1.2rem;
	color: #666;
}
.location-info .icon {
	margin-right: .3rem;
}
.block {
	height: 4.4rem;
}
.distance-filter {
	display: flex;
	align-items: center;
	padding: 1rem;
	background-color: #fff;
	border-bottom: 1px solid #f0f0f0;
	overflow-x: auto;
}
.filter-item {
	flex-shrink: 0;
	padding: .5rem 1.2rem;
	margin-right: 1rem;
	font-size: 1.2rem;
	color: #666;
	background-color: #f5f5f5;
	border-radius: 1.5rem;
	cursor: pointer;
}
.filter-item.active {
	color: #fff;
	background-color: #ff5000;
}
.goods-list {
	padding: 1rem;
}
.goods-item {
	display: flex;
	align-items: flex-start;
	background-color: #fff;
	padding: 1rem;
	margin-bottom: 1rem;
	border-radius: .5rem;
	position: relative;
	box-shadow: 0 1px 3px rgba(0,0,0,0.05);
}
.goods-img {
	width: 8rem;
	height: 8rem;
	border-radius: .4rem;
	object-fit: cover;
	flex-shrink: 0;
}
.goods-info {
	flex: 1;
	margin-left: 1rem;
	display: flex;
	flex-direction: column;
	min-height: 8rem;
}
.goods-title {
	font-size: 1.5rem;
	color: #333;
	font-weight: 500;
	line-height: 1.4;
	margin-bottom: .4rem;
	display: -webkit-box;
	-webkit-box-orient: vertical;
	-webkit-line-clamp: 2;
	overflow: hidden;
}
.goods-desc {
	font-size: 1.2rem;
	color: #999;
	margin-bottom: .6rem;
	display: -webkit-box;
	-webkit-box-orient: vertical;
	-webkit-line-clamp: 1;
	overflow: hidden;
}
.goods-bottom {
	display: flex;
	justify-content: space-between;
	align-items: center;
	margin-top: auto;
}
.price {
	font-size: 1.8rem;
	color: #ff5000;
	font-weight: 600;
}
.distance {
	font-size: 1.2rem;
	color: #666;
	background-color: #f5f5f5;
	padding: .2rem .6rem;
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
	z-index: 10;
}
.favorite-btn img {
	width: 2rem;
	height: 2rem;
}
.empty-state {
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
	padding: 4rem 2rem;
}
.empty-state img {
	width: 8rem;
	height: 8rem;
	margin-bottom: 1rem;
	opacity: 0.5;
}
.empty-text {
	font-size: 1.4rem;
	color: #999;
}
</style>
