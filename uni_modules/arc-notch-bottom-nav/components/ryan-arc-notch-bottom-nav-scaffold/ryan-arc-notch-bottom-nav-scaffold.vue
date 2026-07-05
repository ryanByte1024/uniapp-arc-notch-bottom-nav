<template>
	<view class="bottom-nav-scaffold">
		<view class="bottom-nav-scaffold__content" :style="contentStyle">
			<!-- #ifdef MP -->
			<slot
				name="page"
				:page="activePage"
				:index="resolvedCurrentIndex"
			/>
			<!-- #endif -->

			<!-- #ifndef MP -->
			<slot
				name="page"
				:page="activePage"
				:index="resolvedCurrentIndex"
			>
				<component
					v-if="activePage && activePage.component"
					:is="activePage.component"
					v-bind="activePage.props || {}"
				/>
			</slot>
			<!-- #endif -->
		</view>

		<RyanArcNotchBottomNav
			:items="items"
			:current-index="resolvedCurrentIndex"
			:center-action="centerAction"
			:shell-inset="shellInset"
			:theme="theme"
			:bottom-offset="bottomOffset"
			:layout="layout"
			:absolute="absoluteNavigation"
			@input="handleInput"
			@update:currentIndex="handleUpdateCurrentIndex"
			@itemTap="handleItemTap"
			@change="handleChange"
			@centerTap="handleCenterTap"
		/>
	</view>
</template>

<script>
import RyanArcNotchBottomNav from '../ryan-arc-notch-bottom-nav/ryan-arc-notch-bottom-nav.vue'

export default {
	name: 'RyanArcNotchBottomNavScaffold',
	components: {
		RyanArcNotchBottomNav
	},
	data() {
		return {
			safeAreaBottomPx: 0
		}
	},
	props: {
		value: {
			type: Number,
			default: undefined
		},
		currentIndex: {
			type: Number,
			default: 0
		},
		items: {
			type: Array,
			default() {
				return []
			}
		},
		pages: {
			type: Array,
			default() {
				return []
			}
		},
		centerAction: {
			type: Object,
			default() {
				return null
			}
		},
		shellInset: {
			type: Number,
			default: 24
		},
		theme: {
			type: Object,
			default() {
				return {}
			}
		},
		bottomOffset: {
			type: Number,
			default: 0
		},
		layout: {
			type: Object,
			default() {
				return {}
			}
		},
		contentPaddingBottom: {
			type: Number,
			default: 0
		},
		absoluteNavigation: {
			type: Boolean,
			default: true
		}
	},
	computed: {
		resolvedCurrentIndex() {
			if (typeof this.value === 'number') {
				return this.value
			}
			return this.currentIndex
		},
		activePage() {
			return this.pages[this.resolvedCurrentIndex] || null
		},
		contentStyle() {
			const fallbackPadding = this.layout && this.layout.height ? this.layout.height : 172
			const contentPaddingPx = uni.upx2px(this.contentPaddingBottom || fallbackPadding)
			return {
				paddingBottom: `${contentPaddingPx + this.safeAreaBottomPx}px`
			}
		}
	},
	mounted() {
		this.refreshSafeAreaInset()
		if (typeof uni.onWindowResize === 'function') {
			uni.onWindowResize(this.refreshSafeAreaInset)
		}
	},
	beforeDestroy() {
		if (typeof uni.offWindowResize === 'function') {
			uni.offWindowResize(this.refreshSafeAreaInset)
		}
	},
	methods: {
		refreshSafeAreaInset() {
			try {
				const systemInfo = uni.getSystemInfoSync()
				const safeAreaInsets = systemInfo.safeAreaInsets || {}
				this.safeAreaBottomPx = safeAreaInsets.bottom || 0
			} catch (error) {
				this.safeAreaBottomPx = 0
			}
		},
		handleInput(index) {
			this.$emit('input', index)
		},
		handleUpdateCurrentIndex(index) {
			this.$emit('update:currentIndex', index)
		},
		handleItemTap(payload) {
			this.$emit('itemTap', payload)
		},
		handleChange(payload) {
			this.$emit('change', payload)
		},
		handleCenterTap(payload) {
			this.$emit('centerTap', payload)
		}
	}
}
</script>

<style lang="scss" scoped>
.bottom-nav-scaffold {
	position: relative;
	min-height: 100%;
}

.bottom-nav-scaffold__content {
	min-height: 100%;
	box-sizing: border-box;
}
</style>
