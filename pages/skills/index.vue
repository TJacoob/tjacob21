<template>
	<div>
		<div class="w-full bg-primary lg:bg-transparent lg:container pt-12 pb-12 lg:mb-3 lg:pb-0 lg:pt-8">
			<h1 class="text-white container lg:px-0 lg:text-primary font-semibold text-3xl pb-2 border-b-2 border-primary">Skills</h1>
		</div>
		<div class="container">
			<SkillStack :groups="groups" class="-mt-12 lg:mt-8 mb-6" />
			<p class="leading-snug mb-4">My main skills revolve around frontend development: building products, and the component libraries and design systems behind them, with AI tools as a core part of how I develop. I complement this with backend, mobile and infrastructure experience from the products I built as a freelancer.</p>
		</div>
	</div>
</template>

<script>
export default {
	name: "skills",
	async asyncData({ $content }) {
		const groups = await $content('skills').fetch()

		return { groups }
	}
}
</script>

<style scoped>

</style>
