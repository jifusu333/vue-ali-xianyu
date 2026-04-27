<template>
	<div class="wrap">
		<div class="head">
			<div class="back" @click="goBack">
				<img  src="../assets/images/返回.png" alt="">
			</div>
			<div class="title">宝贝详情</div>
			<div class="share">
				<span class="icon">...</span>
			</div>
		</div>
		<div class="block"></div>
		
		<div class="goods-image-wrap">
			<img :src="news.img || news.src" alt="" class="goods-image">
		</div>
		
		<div class="goods-info">
			<div class="price-row">
				<span class="price">{{news.price}}</span>
				<span class="original-price" v-if="news.originalPrice">原价 {{news.originalPrice}}</span>
			</div>
			<h1 class="goods-title">{{news.desc || news.title}}</h1>
			<div class="goods-meta">
				<span class="meta-item" v-if="news.location">📍 {{news.location}}</span>
				<span class="meta-item" v-if="news.distance">距离 {{news.distance}}公里</span>
				<span class="meta-item" v-if="news.time">{{news.time}}</span>
			</div>
		</div>
		
		<div class="seller-info" v-if="news.name || news.avatar">
			<div class="seller-avatar">
				<img :src="news.avatar || '../assets/images/头像.png'" alt="">
			</div>
			<div class="seller-detail">
				<div class="seller-name">{{news.name || '卖家'}}</div>
				<div class="seller-desc" v-if="news.add">来自 {{news.add}}</div>
			</div>
			<div class="contact-btn" @click="contactSeller">
				<span class="icon">💬</span>
				<span>聊一聊</span>
			</div>
		</div>
		
		<div class="goods-desc-section">
			<div class="section-title">宝贝描述</div>
			<div class="desc-content">
				<p>{{news.desc || news.title}}</p>
				<p v-if="news.moreDesc">{{news.moreDesc}}</p>
			</div>
		</div>
		
		<div class="messagebox">
			<p class="msg">留言</p>
			<div class="conment" v-if="!news.comments || news.comments.length === 0">
				<img src="../assets/images/yu.png" alt="" class="bg">
				<p class="nomsg">还没有人留言，还不快来抢沙发</p>
			</div>
			<div class="comment-list" v-else>
				<div class="comment-item" v-for="(comment, index) in news.comments" :key="index">
					<div class="comment-avatar">
						<img :src="comment.avatar || '../assets/images/头像.png'" alt="">
					</div>
					<div class="comment-content">
						<div class="comment-name">{{comment.name}}</div>
						<div class="comment-text">{{comment.text}}</div>
					</div>
				</div>
			</div>
		</div>
		
		<div class="input-bar" v-if="showInput">
			<input type="text" v-model="commentText" placeholder="说点什么..." @keyup.enter="sendComment">
			<button class="send-btn" @click="sendComment">发送</button>
		</div>
		
		<div class="block"></div>
		
		<div class="fixedbottom">
			<div class="action-item" @click="toggleFavorite">
				<img :src="isFavorited ? '../assets/images/爱心_.png' : '../assets/images/赞.png'" alt="">
				<span class="text">{{isFavorited ? '已收藏' : '收藏'}}</span>
			</div>
			<div class="action-item" @click="showInputBar">
				<img src="../assets/images/留言.png" alt="">
				<span class="text">留言</span>
			</div>
			<div class="buy-btn" @click="goToPay">
				<span class="text">我想要</span>
			</div>
		</div>
	</div>
</template>
<script>
import {mapGetters,mapActions} from 'vuex'
import { Toast } from 'mint-ui'
export default {
	data () {
		return {
			news: {},
			message: '',
			show: true,
			isLogin: '',
			isFavorited: false,
			showInput: false,
			commentText: ''
		}
	},
	mounted () {
		this.isLogin = this.$store.state.mutation.isLogin
		document.documentElement.scrollTop = document.body.scrollTop = 0
		this.news = this.$store.state.mutation.news || {}
		this.show = this.$store.state.mutation.show
		this.checkFavorite()
	},
	methods: {
		goBack() {
			this.$router.push({path: '/'})
		},
		contactSeller() {
			Toast('进入聊天界面')
		},
		showInputBar() {
			this.showInput = !this.showInput
		},
		sendComment() {
			if (!this.commentText.trim()) {
				Toast('请输入留言内容')
				return
			}
			Toast('留言发送成功')
			this.commentText = ''
			this.showInput = false
		},
		checkFavorite() {
			const favorites = this.$store.state.mutation.favorites || []
			this.isFavorited = favorites.some(fav => fav.id === this.news.id)
		},
		toggleFavorite() {
			const favorites = this.$store.state.mutation.favorites || []
			this.isFavorited = favorites.some(fav => fav.id === this.news.id)
			
			if (this.isFavorited) {
				this.$store.dispatch('removeFavorite', this.news.id)
				this.isFavorited = false
				Toast('已取消收藏')
			} else {
				this.$store.dispatch('addFavorite', this.news)
				this.isFavorited = true
				Toast('已加入收藏夹')
			}
		},
		msg () {
			this.showInput = !this.showInput
		},
		star () {
			this.show = !this.show
		},
		buy () {
			this.goToPay()
		},
		goToPay() {
			if (!this.news.price) {
				this.news.price = '¥0'
				this.news.freight = '0'
			}
			if (!this.news.img && this.news.src) {
				this.news.img = this.news.src
			}
			this.$router.push({path: '/pay'})
		}
	}
}
</script>
<style lang="css" scoped>
.wrap {
	width: 100%;
	min-height: 100vh;
	background-color: #f7f7f7;
	padding-bottom: 5rem;
}
.head {
	width: 100%;
	height: 4.4rem;
	display: flex;
	align-items: center;
	background-color: #fff;
	position: fixed;
	top: 0;
	left: 0;
	right: 0;
	z-index: 100;
	border-bottom: 1px solid #f0f0f0;
}
.back {
	width: 4rem;
	height: 4rem;
	display: flex;
	align-items: center;
	justify-content: center;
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
.share {
	width: 4rem;
	height: 4rem;
	display: flex;
	align-items: center;
	justify-content: center;
	font-size: 2rem;
	color: #666;
}
.block {
	height: 4.4rem;
}
.goods-image-wrap {
	width: 100%;
	background-color: #fff;
}
.goods-image {
	width: 100%;
	height: auto;
	min-height: 20rem;
	display: block;
}
.goods-info {
	padding: 1.2rem;
	background-color: #fff;
	margin-bottom: .8rem;
}
.price-row {
	display: flex;
	align-items: baseline;
	margin-bottom: .8rem;
}
.price {
	font-size: 2.2rem;
	color: #ff5000;
	font-weight: 700;
}
.original-price {
	font-size: 1.3rem;
	color: #999;
	text-decoration: line-through;
	margin-left: .8rem;
}
.goods-title {
	font-size: 1.6rem;
	color: #333;
	font-weight: 500;
	line-height: 1.5;
	margin-bottom: .8rem;
}
.goods-meta {
	display: flex;
	flex-wrap: wrap;
}
.meta-item {
	font-size: 1.2rem;
	color: #999;
	margin-right: 1.2rem;
}
.seller-info {
	display: flex;
	align-items: center;
	padding: 1.2rem;
	background-color: #fff;
	margin-bottom: .8rem;
}
.seller-avatar {
	width: 4.5rem;
	height: 4.5rem;
	border-radius: 50%;
	overflow: hidden;
}
.seller-avatar img {
	width: 100%;
	height: 100%;
}
.seller-detail {
	flex: 1;
	margin-left: 1rem;
}
.seller-name {
	font-size: 1.5rem;
	color: #333;
	font-weight: 500;
	margin-bottom: .3rem;
}
.seller-desc {
	font-size: 1.2rem;
	color: #999;
}
.contact-btn {
	display: flex;
	align-items: center;
	padding: .6rem 1.2rem;
	border: 1px solid #ff5000;
	border-radius: 1.5rem;
	font-size: 1.3rem;
	color: #ff5000;
}
.contact-btn .icon {
	margin-right: .4rem;
}
.goods-desc-section {
	padding: 1.2rem;
	background-color: #fff;
	margin-bottom: .8rem;
}
.section-title {
	font-size: 1.5rem;
	color: #333;
	font-weight: 600;
	margin-bottom: 1rem;
	padding-bottom: .8rem;
	border-bottom: 1px solid #f0f0f0;
}
.section-title:before {
	content: "";
	display: inline-block;
	width: .4rem;
	height: 1.4rem;
	background-color: #ffda44;
	margin-right: .6rem;
	vertical-align: middle;
}
.desc-content {
	font-size: 1.4rem;
	color: #666;
	line-height: 1.8;
}
.desc-content p {
	margin-bottom: .5rem;
}
.messagebox {
	margin-top: 0;
	background-color: #fff;
	padding: 1rem 1.2rem;
	margin-bottom: .8rem;
}
.messagebox .msg {
	font-size: 1.5rem;
	color: #333;
	font-weight: 600;
	height: 4rem;
	line-height: 4rem;
	border-bottom: 1px solid #f8f8f8;
}
.msg:before {
	content: "";
	display: inline-block;
	width: .4rem;
	height: 1.1rem;
	background-color: #ffda44;
	margin-right: .4rem;
	vertical-align: baseline;
}
.conment {
	width: 100%;
	display: flex;
	flex-direction: column;
	align-items: center;
	padding: 2rem 0;
}
.conment .nomsg {
	margin-top: .6rem;
	font-size: 1.4rem;
	color: #888;
}
.bg {
	width: 6rem;
	height: 6rem;
	opacity: 0.5;
}
.comment-list {
	padding-top: 1rem;
}
.comment-item {
	display: flex;
	align-items: flex-start;
	padding: 1rem 0;
	border-bottom: 1px solid #f0f0f0;
}
.comment-item:last-child {
	border-bottom: none;
}
.comment-avatar {
	width: 3.5rem;
	height: 3.5rem;
	border-radius: 50%;
	overflow: hidden;
	flex-shrink: 0;
}
.comment-avatar img {
	width: 100%;
	height: 100%;
}
.comment-content {
	flex: 1;
	margin-left: 1rem;
}
.comment-name {
	font-size: 1.3rem;
	color: #333;
	font-weight: 500;
	margin-bottom: .4rem;
}
.comment-text {
	font-size: 1.3rem;
	color: #666;
	line-height: 1.5;
}
.input-bar {
	position: fixed;
	bottom: 5rem;
	left: 0;
	right: 0;
	display: flex;
	align-items: center;
	padding: .8rem 1rem;
	background-color: #fff;
	border-top: 1px solid #f0f0f0;
	z-index: 99;
}
.input-bar input {
	flex: 1;
	height: 3.5rem;
	padding: 0 1rem;
	font-size: 1.4rem;
	border: 1px solid #e0e0e0;
	border-radius: 1.8rem;
	outline: none;
}
.send-btn {
	width: 6rem;
	height: 3.5rem;
	margin-left: 1rem;
	font-size: 1.4rem;
	color: #fff;
	background-color: #ff5000;
	border: none;
	border-radius: 1.8rem;
}
.fixedbottom {
	position: fixed;
	bottom: 0;
	left: 0;
	right: 0;
	width: 100%;
	height: 5rem;
	display: flex;
	align-items: center;
	background-color: #fff;
	z-index: 100;
	border-top: 1px solid #f0f0f0;
}
.action-item {
	flex: 1;
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
	padding: .5rem 0;
}
.action-item img {
	width: 2.2rem;
	height: 2.2rem;
	margin-bottom: .2rem;
}
.action-item .text {
	font-size: 1.1rem;
	color: #666;
}
.buy-btn {
	flex: 1.5;
	height: 100%;
	display: flex;
	align-items: center;
	justify-content: center;
	background-color: #ff5000;
}
.buy-btn .text {
	font-size: 1.6rem;
	color: #fff;
	font-weight: 600;
}
</style>
