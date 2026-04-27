<template>
	<div class="wrap">
		<div class="head">
			<div class="back" @click="goBack">
				<img src="../assets/images/返回.png" alt="">
			</div>
			<div class="title">我的收藏</div>
			<div class="edit-btn" @click="toggleEdit" v-if="favorites.length > 0">
				{{isEditMode ? '完成' : '编辑'}}
			</div>
		</div>
		<div class="block"></div>
		
		<div class="goods-list" v-if="favorites.length > 0">
			<div class="goods-item" v-for="(item, index) in favorites" :key="item.id || index">
				<div class="checkbox" v-if="isEditMode" @click="toggleSelect(index)">
					<span class="check-icon" :class="{checked: selectedIndices.includes(index)}">✓</span>
				</div>
				<div class="goods-content" @click="goToBuy(item)">
					<img :src="item.src" class="goods-img">
					<div class="goods-info">
						<h3 class="goods-title">{{item.title}}</h3>
						<p class="goods-desc">{{item.desc}}</p>
						<div class="goods-bottom">
							<span class="price">¥{{item.price}}</span>
							<div class="buy-btn" @click.stop="goToBuy(item)">立即购买</div>
						</div>
					</div>
				</div>
				<div class="favorite-btn" @click.stop="removeFromFavorites(item.id, index)">
					<img src="../assets/images/删除.png" alt="取消收藏">
				</div>
			</div>
		</div>
		
		<div class="empty-state" v-else>
			<img src="../assets/images/yu.png" alt="">
			<p class="empty-text">暂无收藏的商品</p>
			<p class="empty-tip">快去逛逛首页，收藏喜欢的商品吧~</p>
			<div class="go-home-btn" @click="goHome">去逛逛</div>
		</div>
		
		<div class="edit-bottom" v-if="isEditMode && favorites.length > 0">
			<div class="select-all" @click="toggleSelectAll">
				<span class="check-icon" :class="{checked: isAllSelected}">✓</span>
				<span class="text">全选</span>
			</div>
			<div class="delete-btn" @click="batchDelete" :class="{disabled: selectedIndices.length === 0}">
				删除({{selectedIndices.length}})
			</div>
		</div>
	</div>
</template>
<script>
import { Toast, MessageBox } from 'mint-ui'
export default {
	data() {
		return {
			isEditMode: false,
			selectedIndices: []
		}
	},
	computed: {
		favorites() {
			return this.$store.state.mutation.favorites || []
		},
		isAllSelected() {
			return this.selectedIndices.length === this.favorites.length && this.favorites.length > 0
		}
	},
	methods: {
		goBack() {
			this.$router.push({path: '/'})
		},
		goHome() {
			this.$router.push({path: '/'})
		},
		goToBuy(item) {
			this.$store.dispatch('setNews', item)
			this.$router.push({path: '/buy'})
		},
		toggleEdit() {
			this.isEditMode = !this.isEditMode
			if (!this.isEditMode) {
				this.selectedIndices = []
			}
		},
		toggleSelect(index) {
			const idx = this.selectedIndices.indexOf(index)
			if (idx > -1) {
				this.selectedIndices.splice(idx, 1)
			} else {
				this.selectedIndices.push(index)
			}
		},
		toggleSelectAll() {
			if (this.isAllSelected) {
				this.selectedIndices = []
			} else {
				this.selectedIndices = this.favorites.map((_, index) => index)
			}
		},
		removeFromFavorites(id, index) {
			MessageBox.confirm('确定要取消收藏该商品吗？').then(() => {
				this.$store.dispatch('removeFavorite', id)
				Toast('已取消收藏')
			}).catch(() => {
				// 取消删除
			})
		},
		batchDelete() {
			if (this.selectedIndices.length === 0) {
				Toast('请选择要删除的商品')
				return
			}
			MessageBox.confirm(`确定要删除选中的 ${this.selectedIndices.length} 个商品吗？`).then(() => {
				const idsToRemove = this.selectedIndices.map(idx => this.favorites[idx].id)
				idsToRemove.forEach(id => {
					this.$store.dispatch('removeFavorite', id)
				})
				this.selectedIndices = []
				this.isEditMode = false
				Toast('删除成功')
			}).catch(() => {
				// 取消删除
			})
		}
	}
}
</script>
<style lang="css" scoped>
.wrap {
	width: 100%;
	min-height: 100vh;
	background-color: #f5f5f5;
	padding-bottom: 5rem;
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
.edit-btn {
	padding: 0 1.2rem;
	font-size: 1.4rem;
	color: #333;
}
.block {
	height: 4.4rem;
}
.goods-list {
	padding: 1rem;
}
.goods-item {
	display: flex;
	align-items: center;
	background-color: #fff;
	padding: 1rem;
	margin-bottom: 1rem;
	border-radius: .5rem;
	position: relative;
	box-shadow: 0 1px 3px rgba(0,0,0,0.05);
}
.checkbox {
	width: 2.4rem;
	height: 2.4rem;
	margin-right: 1rem;
	display: flex;
	align-items: center;
	justify-content: center;
}
.check-icon {
	width: 2rem;
	height: 2rem;
	border: 1px solid #ddd;
	border-radius: 50%;
	display: flex;
	align-items: center;
	justify-content: center;
	font-size: 1.2rem;
	color: transparent;
	background-color: #fff;
}
.check-icon.checked {
	background-color: #ff5000;
	border-color: #ff5000;
	color: #fff;
}
.goods-content {
	flex: 1;
	display: flex;
	align-items: flex-start;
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
.buy-btn {
	padding: .5rem 1.2rem;
	font-size: 1.2rem;
	color: #fff;
	background-color: #ff5000;
	border-radius: 1.5rem;
}
.favorite-btn {
	width: 2.4rem;
	height: 2.4rem;
	margin-left: 1rem;
	display: flex;
	align-items: center;
	justify-content: center;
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
	padding: 6rem 2rem;
}
.empty-state img {
	width: 10rem;
	height: 10rem;
	margin-bottom: 1.5rem;
	opacity: 0.5;
}
.empty-text {
	font-size: 1.6rem;
	color: #333;
	margin-bottom: .5rem;
}
.empty-tip {
	font-size: 1.3rem;
	color: #999;
	margin-bottom: 2rem;
}
.go-home-btn {
	padding: 1rem 3rem;
	font-size: 1.5rem;
	color: #fff;
	background-color: #ff5000;
	border-radius: 2rem;
}
.edit-bottom {
	position: fixed;
	bottom: 0;
	left: 0;
	right: 0;
	height: 5rem;
	background-color: #fff;
	display: flex;
	align-items: center;
	padding: 0 1.5rem;
	border-top: 1px solid #f0f0f0;
	z-index: 100;
}
.select-all {
	display: flex;
	align-items: center;
}
.select-all .text {
	margin-left: .5rem;
	font-size: 1.4rem;
	color: #333;
}
.delete-btn {
	margin-left: auto;
	padding: .8rem 2rem;
	font-size: 1.4rem;
	color: #fff;
	background-color: #ff5000;
	border-radius: 2rem;
}
.delete-btn.disabled {
	background-color: #ccc;
}
</style>
