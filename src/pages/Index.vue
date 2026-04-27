<template>
	<div class="wrapper">
		<section class="header">
			<div class="scanner">
				<img src="../assets/images/二维码.png" alt="">
				<input type="file" name="file"  capture="camera">
			</div>
			<div class="search-box">
				<div class="search-icon">
					<img src="../assets/images/search.png" alt="">
				</div>
				<input type="search" 
				       placeholder="搜索宝贝/鱼塘/用户" 
				       v-model="searchKeyword"
				       @keyup.enter="handleSearch"
				       @input="handleInput">
				<span class="clear-btn" v-if="searchKeyword" @click="clearSearch">
					<img src="../assets/images/X.png" alt="">
				</span>
			</div>
			<div class="morekind" @click="category">
				<img src="../assets/images/分类.png" alt="">
			</div>
		</section>
		
		<div class="function-bar">
			<div class="function-item" @click="goToNearby">
				<span class="icon">📍</span>
				<span class="text">附近</span>
			</div>
			<div class="function-item" @click="goToFavorites">
				<span class="icon">❤️</span>
				<span class="text">收藏夹</span>
				<span class="badge" v-if="favoritesCount > 0">{{favoritesCount}}</span>
			</div>
		</div>
		
		<div class="block"></div>
		<IndexBanner></IndexBanner>
		
		<div class="search-result-tip" v-if="searchKeyword && filteredGoods.length > 0">
			搜索 "{{searchKeyword}}" 找到 {{filteredGoods.length}} 个商品
		</div>
		<div class="search-result-tip no-result" v-if="searchKeyword && filteredGoods.length === 0">
			没有找到相关商品
		</div>
		
		<IndexGoods :goodslist="filteredGoods"></IndexGoods>
		<IndexRecom :typelist="typelist"></IndexRecom>
		<IndexAd :ad="ad"></IndexAd>
		<IndexNav></IndexNav>
		<div class="block"></div>
		<NavBottom ></NavBottom>
	</div>	
</template>
<script>
import NavBottom from '../components/NavBottom'
import IndexBanner from '../components/IndexBanner.vue'
import IndexGoods from '../components/IndexGoods.vue'
import IndexRecom from '../components/IndexRecom.vue'
import IndexAd from '../components/IndexAd.vue'
import IndexNav from '../components/IndexNav.vue'
import {mapActions} from 'vuex'
export default {
	components: {
		IndexBanner,
		IndexGoods,
		IndexRecom,
		IndexAd,
		IndexNav,
		NavBottom
	},
	data () {
			return {
			 	goodslist: [],
			    typelist: [],
			    ad: [],
			    searchKeyword: ''
			  }
	},
	computed: {
		favoritesCount() {
			return this.$store.state.mutation.favorites ? 
				   this.$store.state.mutation.favorites.length : 0
		},
		filteredGoods() {
			if (!this.searchKeyword.trim()) {
				return this.goodslist
			}
			const keyword = this.searchKeyword.toLowerCase().trim()
			return this.goodslist.filter(item => {
				const title = (item.title || '').toLowerCase()
				const desc = (item.desc || '').toLowerCase()
				return title.indexOf(keyword) !== -1 || desc.indexOf(keyword) !== -1
			})
		}
	},
	mounted () {
		this.$store.dispatch('setCurindex', 0)
		this.axios.get('https://easy-mock.com/mock/593ebbfe8ac26d795feb44f8/index/goodslist')
		        .then((response) => {
		         	this.goodslist = response.data.goodslist
        			console.log(this.goodslist)
		      })
		      .catch(function (error) {
		        console.log(error) 
		      })
		this.axios.get('https://easy-mock.com/mock/593ebbfe8ac26d795feb44f8/index/typelist')
		        .then((response) => {
		         	this.typelist = response.data.typelist
        			console.log(this.typelist)
		      })
		      .catch(function (error) {
		        console.log(error) 
		      })
		this.axios.get('https://easy-mock.com/mock/593ebbfe8ac26d795feb44f8/index/ad')
		        .then((response) => {
		         	this.ad = response.data.ad
        			console.log(this.ad)
		      })
		      .catch(function (error) {
		        console.log(error) 
		      })
	},
	methods: {
		category () {
			this.$router.push({path:'/category'})
		},
		handleSearch() {
			console.log('搜索:', this.searchKeyword)
		},
		handleInput() {
			console.log('输入:', this.searchKeyword)
		},
		clearSearch() {
			this.searchKeyword = ''
		},
		goToNearby() {
			this.$router.push({path: '/nearby'})
		},
		goToFavorites() {
			this.$router.push({path: '/favorites'})
		}
	}
}
</script>
<style scoped>
.wrapper{
	width: 100%;
	min-height:70rem;
	position: relative;
}
.wrapper .block {
	height: 4.5rem;
}
.wrapper .header{
	width: 100%;
	height: 4.5rem;
	background-color: #ffda44;
	z-index:10;
	position: fixed;
	top:0;
	display: -webkit-flex;
	display: flex;
	align-items: center;
}
.wrapper .header .scanner{
	width: 2rem;
	height: 2rem;
	margin-left: 1rem;
	margin-right: 1rem;
}
.wrapper .header .scanner img{
	width: 2rem;
	height: 2rem;
}
.wrapper .header .scanner input{
	display: none;
}
.wrapper .header .search-box{
	flex:1;
	height: 3rem;
	display: flex;
	align-items: center;
	border-radius:.4rem;
	padding: 0 1rem;
	background-color: #fff;
	position: relative;
}
.wrapper .header .search-box .search-icon {
	width: 1.8rem;
	height: 1.8rem;
	margin-right: .5rem;
}
.wrapper .header .search-box .search-icon img {
	width: 1.8rem;
	height: 1.8rem;
}
.wrapper .header .search-box input{
	flex: 1;
	border: none;
	outline: none;
	font-size: 1.3rem;
	background: transparent;
}
.wrapper .header .search-box .clear-btn {
	width: 1.6rem;
	height: 1.6rem;
	display: flex;
	align-items: center;
	justify-content: center;
}
.wrapper .header .search-box .clear-btn img {
	width: 1.4rem;
	height: 1.4rem;
}
.wrapper .header .morekind{
	width: 2rem;
	height: 2rem;
	margin-left: 1rem;
	margin-right: 1rem;
}
.wrapper .header .morekind img{
	width: 2rem;
	height: 2rem;
}
.function-bar {
	position: fixed;
	top: 4.5rem;
	left: 0;
	right: 0;
	height: 3.5rem;
	background-color: #fff;
	display: flex;
	align-items: center;
	padding: 0 1rem;
	border-bottom: 1px solid #f0f0f0;
	z-index: 9;
}
.function-bar .function-item {
	display: flex;
	align-items: center;
	padding: .5rem 1rem;
	margin-right: 1rem;
	background-color: #f5f5f5;
	border-radius: 1.5rem;
	cursor: pointer;
	position: relative;
}
.function-bar .function-item:active {
	background-color: #e8e8e8;
}
.function-bar .function-item .icon {
	font-size: 1.4rem;
	margin-right: .3rem;
}
.function-bar .function-item .text {
	font-size: 1.2rem;
	color: #333;
}
.function-bar .function-item .badge {
	position: absolute;
	top: -.3rem;
	right: -.3rem;
	min-width: 1.4rem;
	height: 1.4rem;
	line-height: 1.4rem;
	background-color: #ff5000;
	color: #fff;
	font-size: 1rem;
	text-align: center;
	border-radius: .7rem;
	padding: 0 .3rem;
}
.search-result-tip {
	padding: .8rem 1rem;
	background-color: #fff8e1;
	font-size: 1.2rem;
	color: #ff9800;
}
.search-result-tip.no-result {
	background-color: #fafafa;
	color: #999;
	text-align: center;
	padding: 2rem 1rem;
}
</style>
