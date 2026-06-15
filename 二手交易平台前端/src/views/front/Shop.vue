<template>

	<div style="margin-top: 60px;">
		<!-- 校园横幅 -->
		<div class="campus-banner">
			<div class="campus-banner-inner">
				<div class="campus-banner-text">
					<h1>校园闲置，焕发新生</h1>
					<p>课本、电子、生活好物 — 在同校同学之间流转</p>
				</div>
				<div class="campus-banner-stats">
					<div class="banner-stat">
						<span class="banner-stat-num">{{total}}</span>
						<span class="banner-stat-label">在售商品</span>
					</div>
				</div>
			</div>
		</div>

		<!-- 搜索 + 排序栏 -->
		<div class="search-bar">
			<div class="search-bar-inner">
				<el-input
					style="width: 480px;"
					clearable
					size="medium"
					placeholder="搜一搜课本、电子、生活好物…"
					v-model="gname"
					class="search-input"
					@keyup.enter.native="load"
				>
					<el-button slot="append" icon="el-icon-search" @click="load">搜索</el-button>
				</el-input>
				<div class="search-sort">
					<span class="sort-label">排序：</span>
					<el-radio-group v-model="sortBy" size="small" @change="handleSortChange">
						<el-radio-button label="default">默认</el-radio-button>
						<el-radio-button label="price_asc">价格↑</el-radio-button>
						<el-radio-button label="price_desc">价格↓</el-radio-button>
						<el-radio-button label="newest">最新</el-radio-button>
					</el-radio-group>
				</div>
			</div>
		</div>

		<!-- 分类标签 -->
		<div class="category-bar">
			<div class="category-bar-inner">
				<span
					v-for="cat in categories"
					:key="cat.value"
					:class="['category-tag', { 'category-tag--active': activeCategory === cat.value }]"
					@click="handleCategoryChange(cat.value)"
				>{{cat.label}}</span>
			</div>
		</div>

		<!-- 商品网格 -->
		<div class="goods-section">
			<div class="goods-section-inner">
				<div class="goods-header">
					<span v-if="total===0">
						<el-empty :image-size="200" description="暂无相关商品"></el-empty>
					</span>
					<span v-else class="goods-count">
						共 <b>{{total}}</b> 个商品
						<span v-if="activeCategory"> · {{getCategoryLabel(activeCategory)}}</span>
					</span>
				</div>

				<el-row v-if="total>0" :gutter="16" class="goods-grid">
					<el-col
						:xs="12" :sm="8" :md="6" :lg="4"
						v-for="goods_list in goods_list"
						:key="goods_list.gid"
						class="goods-col"
					>
						<div class="goods-card" @click="goods_details(goods_list.gid)">
							<div class="goods-card-img">
								<el-image :src="goods_list.gphoto" fit="cover" class="goods-img">
									<div slot="error" class="goods-img-fallback">
										<img src="../../assets/none.jpg" />
									</div>
								</el-image>
							</div>
							<div class="goods-card-body">
								<h3 class="goods-name">{{goods_list.gname | ellipsis}}</h3>
								<div class="goods-meta">
									<span class="goods-seller">
										<i class="el-icon-user-solid"></i>
										{{goods_list.sellusername}}
									</span>
								</div>
								<div class="goods-price-row">
									<span class="goods-price">¥{{goods_list.gsellprice}}</span>
								</div>
							</div>
						</div>
					</el-col>
				</el-row>
			</div>
		</div>

		<!-- 分页 -->
		<div v-if="total>0" class="pagination-bar">
			<el-pagination
				@size-change="handleSizeChange"
				@current-change="handleCurrentChange"
				:current-page="pageNum"
				background
				:page-sizes="[12, 24, 48]"
				:page-size="pageSize"
				layout="total, sizes, prev, pager, next, jumper"
				:total="total"
			/>
		</div>

		<transition name="fade">
			<loading v-if="isLoading"></loading>
		</transition>
	</div>
</template>

<script>
	import Loading from '/src/components/loading.vue'
	export default {
		components:{ 
			Loading  
		},
		data() {
			return {
				isLoading: true,
				goods_list: [],
				total: 0,
				pageNum: 1,
				pageSize: 12,
				gname: "",
				sortBy: "default",
				activeCategory: "",
				categories: [
					{ label: "全部", value: "" },
					{ label: "📚 教材教辅", value: "教材" },
					{ label: "💻 电子产品", value: "电子" },
					{ label: "🏠 生活用品", value: "生活" },
					{ label: "👗 服饰鞋包", value: "服饰" },
					{ label: "⚽ 运动户外", value: "运动" },
					{ label: "🎸 其他好物", value: "其他" },
				],
			}
		},
		created() {
			this.load()
		},
		filters: {
		    ellipsis (value) {
		        if (!value) return ''
		        if (value.length > 16) {
		            return value.slice(0, 16) + '...'
		        }
		        return value
		    }
		},
		methods: {
			load() {
				this.isLoading = true
				this.request.get("/goods/getGoodsPage", {
					params: {
						pageNum: this.pageNum,
						pageSize: this.pageSize,
						Gname: this.gname,
						sortBy: this.sortBy,
						category: this.activeCategory
					}
				}).then(res => {
					this.goods_list = res.data
					this.total = res.total
					
					this.isLoading = false
				})
			},
			goods_details(id) {
				this.$router.push({
					path: '/goods_details',
					query: {
						gid: id
					}
				});
				
				/* const routeData = this.$router.resolve({
					path: '/goods_details',
					query: {
						gid: id
					}
				})
				window.open(routeData.href, '_blank') */
			},
			handleSizeChange(pageSize) {
				this.pageSize = pageSize
				this.load()
			},
			handleCurrentChange(pageNum) {
				this.pageNum = pageNum
				this.load()
			},
			handleSortChange() {
				this.pageNum = 1
				this.load()
			},
			handleCategoryChange(value) {
				this.activeCategory = value
				this.pageNum = 1
				this.load()
			},
			getCategoryLabel(value) {
				const cat = this.categories.find(c => c.value === value)
				return cat ? cat.label : value
			}
		},
	}
</script>

<style>
/* ── 校园横幅 ── */
.campus-banner {
	background: linear-gradient(135deg, #5aa9ad 0%, #3d8b8f 40%, #2d6e72 100%);
	margin: 0 auto;
	max-width: 1200px;
	border-radius: 16px;
	overflow: hidden;
}
.campus-banner-inner {
	display: flex;
	align-items: center;
	justify-content: space-between;
	padding: 48px 56px;
	background: radial-gradient(ellipse at 20% 50%, rgba(255,255,255,0.08) 0%, transparent 60%);
}
.campus-banner-text h1 {
	color: #fff;
	font-size: 32px;
	font-weight: 700;
	margin: 0 0 8px 0;
	letter-spacing: 0.02em;
}
.campus-banner-text p {
	color: rgba(255,255,255,0.8);
	font-size: 16px;
	margin: 0;
}
.banner-stat {
	text-align: center;
	background: rgba(255,255,255,0.12);
	border-radius: 12px;
	padding: 16px 32px;
	backdrop-filter: blur(4px);
}
.banner-stat-num {
	display: block;
	color: #ffd04b;
	font-size: 36px;
	font-weight: 800;
	line-height: 1.2;
}
.banner-stat-label {
	color: rgba(255,255,255,0.75);
	font-size: 14px;
}

/* ── 搜索栏 ── */
.search-bar {
	display: flex;
	justify-content: center;
	padding: 28px 0 0 0;
}
.search-bar-inner {
	display: flex;
	align-items: center;
	gap: 24px;
	max-width: 1200px;
	width: 100%;
	padding: 0 20px;
	justify-content: center;
	flex-wrap: wrap;
}
.search-input .el-input__inner {
	border-radius: 8px 0 0 8px;
}
.search-input .el-input-group__append {
	border-radius: 0 8px 8px 0;
	background: #5aa9ad;
	border-color: #5aa9ad;
	color: #fff;
	font-weight: 500;
}
.search-input .el-input-group__append:hover {
	background: #48878a;
	border-color: #48878a;
}
.sort-label {
	color: #777;
	font-size: 13px;
	margin-right: 4px;
}

/* ── 分类标签 ── */
.category-bar {
	display: flex;
	justify-content: center;
	padding: 16px 0 0 0;
}
.category-bar-inner {
	display: flex;
	gap: 8px;
	flex-wrap: wrap;
	justify-content: center;
	max-width: 1200px;
	padding: 0 20px;
}
.category-tag {
	display: inline-block;
	padding: 6px 18px;
	border-radius: 20px;
	font-size: 13px;
	color: #666;
	background: #f5f7fa;
	cursor: pointer;
	transition: all 0.2s;
	user-select: none;
}
.category-tag:hover {
	color: #5aa9ad;
	background: #e8f4f5;
}
.category-tag--active {
	color: #fff;
	background: #5aa9ad;
}
.category-tag--active:hover {
	color: #fff;
	background: #48878a;
}

/* ── 商品区域 ── */
.goods-section {
	background: #f8fafb;
	margin-top: 24px;
	padding: 32px 0 48px 0;
	min-height: 400px;
}
.goods-section-inner {
	max-width: 1240px;
	margin: 0 auto;
	padding: 0 20px;
}
.goods-header {
	padding: 0 0 20px 0;
}
.goods-count {
	color: #666;
	font-size: 14px;
}
.goods-count b {
	color: #333;
}

/* ── 商品卡片 ── */
.goods-col {
	margin-bottom: 20px;
}
.goods-card {
	background: #fff;
	border-radius: 12px;
	overflow: hidden;
	cursor: pointer;
	transition: transform 0.2s ease, box-shadow 0.2s ease;
	box-shadow: 0 1px 4px rgba(0,0,0,0.06);
}
.goods-card:hover {
	transform: translateY(-4px);
	box-shadow: 0 8px 24px rgba(0,0,0,0.1);
}
.goods-card-img {
	position: relative;
	width: 100%;
	padding-top: 100%;
	overflow: hidden;
	background: #f0f2f5;
}
.goods-img {
	position: absolute;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
}
.goods-img-fallback img {
	width: 100%;
	height: 100%;
	object-fit: cover;
}
.goods-card-body {
	padding: 12px 14px 14px 14px;
}
.goods-name {
	font-size: 14px;
	font-weight: 500;
	color: #333;
	margin: 0 0 8px 0;
	line-height: 1.5;
	display: -webkit-box;
	-webkit-line-clamp: 2;
	-webkit-box-orient: vertical;
	overflow: hidden;
	min-height: 42px;
}
.goods-meta {
	margin-bottom: 8px;
}
.goods-seller {
	font-size: 12px;
	color: #888;
}
.goods-seller i {
	margin-right: 3px;
	color: #5aa9ad;
}
.goods-price-row {
	display: flex;
	align-items: baseline;
}
.goods-price {
	font-size: 20px;
	font-weight: 700;
	color: #ff6700;
}

/* ── 分页 ── */
.pagination-bar {
	display: flex;
	justify-content: center;
	padding: 24px 0 40px 0;
	background: #f8fafb;
}

/* ── 过渡动画 ── */
.fade-enter-active, .fade-leave-active {
	transition: opacity .3s;
}
.fade-enter, .fade-leave-to {
	opacity: 0;
}

/* ── 响应式 ── */
@media (max-width: 768px) {
	.campus-banner-inner {
		flex-direction: column;
		text-align: center;
		padding: 32px 24px;
	}
	.campus-banner-text h1 {
		font-size: 24px;
	}
	.banner-stat {
		margin-top: 16px;
	}
	.search-bar-inner {
		flex-direction: column;
		gap: 12px;
	}
	.search-input {
		width: 100% !important;
	}
	.goods-section-inner {
		padding: 0 12px;
	}
}
</style>
