<template>
	<header class="navbar">
		<nav class="navbar__inner" aria-label="Main navigation">
			<RouterLink class="navbar__logo" to="/" aria-label="LARQ home">
			</RouterLink>

			<button
				class="navbar__toggle"
				type="button"
				:aria-expanded="isOpen"
				aria-controls="main-menu"
				aria-label="Toggle navigation"
				@click="isOpen = !isOpen"
			>
				<span></span>
				<span></span>
				<span></span>
			</button>

			<div id="main-menu" class="navbar__menu" :class="{ 'navbar__menu--open': isOpen }">
				<RouterLink v-for="item in links" :key="item.label" class="navbar__link" :to="item.to" @click="handleClick(item.to)">
					{{ item.label }}
				</RouterLink>
			</div>
		</nav>
	</header>
</template>

<script setup>
import { ref } from 'vue'
const isOpen = ref(false)
const counterEmit = defineEmits(['changeCounter'])

function handleClick(value) {
	counterEmit('changeCounter', value)
	isOpen.value = false
}
const links = [
	{ label: 'About Me', to: 0 },
	{ label: 'My Skills', to: 1 },
	{ label: 'My Projects', to: 2 },
	{ label: 'Contact Me', to: 3}
]
</script>

<style scoped>
.navbar {
	position: sticky;
	top: 0;
	z-index: 20;
}
.navbar * {
    color: #fff;
}
.navbar__inner {
	display: flex;
	align-items: center;
	justify-content: space-between;
	max-width:  var(--content-width, 1280px);
	min-height: 76px;
	margin: 0 auto;
	padding: 0 24px;
}

.navbar__logo {
	color: #fffefe;
	font-size: 1.5rem;
	font-weight: 700;
	letter-spacing: .18em;
	text-decoration: none;
}

.navbar__menu {
	display: flex;
	align-items: center;
	gap: 32px;
}

.navbar__link,
.navbar__action {
	color: #ffffff;
	font-size: .9rem;
	text-decoration: none;
}

.navbar__link:hover { color: #777; }

.navbar__action {
	padding: 12px 20px;
	color: #fff;
	background: #111;
	border-radius: 999px;
}

.navbar__toggle {
	display: none;
	padding: 8px;
	border: 0;
	background: transparent;
	cursor: pointer;
}

.navbar__toggle span {
	display: block;
	width: 24px;
	height: 2px;
	margin: 5px 0;
	background: #f7f5f5;
}

@media (max-width: 700px) {
	.navbar__inner { min-height: 64px; }
	.navbar__toggle { display: block; }
	.navbar__menu {
		position: absolute;
		top: 64px;
		right: 0;
		left: 0;
		display: none;
		flex-direction: column;
		align-items: stretch;
		gap: 0;
		padding: 12px 24px 24px;
		background: #1b1b1b;
		border-bottom: 1px solid #408f41;
		box-shadow: 0 12px 24px rgba(0, 0, 0, 0.35);
	}
	.navbar__menu--open { display: flex; }
	.navbar__link, .navbar__action { padding: 14px 0; }
	.navbar__action { text-align: center; }
}
</style>
