<script>
	export default {
		onLaunch: function() {
			console.log('App Launch')
		},
		onShow: function() {
			console.log('App Show')
		},
		onHide: function() {
			console.log('App Hide')
		}
	}
</script>

<style>
	/*每个页面公共css */
	@import './common/uni.css';
	page,
	view{
		display:flex;
	}
	
	/* 修改全局水印样式 - 替换原来的水印样式 */
	page {
		position: relative;
		min-height: 100vh;
	}
	
	page::after {
		content: "";
		position: fixed;
		top: 0;
		left: 0;
		width: 200%;
		height: 200%;
		background-image: 
			repeating-linear-gradient(
				-25deg,
				transparent,
				transparent 40px,
				rgba(0, 0, 0, 0.08) 40px,
				rgba(0, 0, 0, 0.08) 80px
			);
		pointer-events: none;
		z-index: 9999;
	}
	
	page::before {
		content: "李琛凯";
		position: fixed;
		top: 50%;
		left: 50%;
		transform: translate(-50%, -50%) rotate(-25deg);
		font-size: 140rpx;
		font-weight: bold;
		color: rgba(0, 0, 0, 0.5);
		pointer-events: none;
		z-index: 10000;
		white-space: nowrap;
		text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
	}
</style>