<template>
	<div>
		<div class="w-full bg-primary lg:bg-transparent lg:container pt-12 pb-12 lg:mb-3 lg:pb-0 lg:pt-8">
			<h1 class="text-white container lg:px-0 lg:text-primary font-semibold text-3xl pb-2 border-b-2 border-primary">Skills</h1>
		</div>
		<div class="container">
			<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 lg:gap-6 -mt-12 lg:mt-8 mb-6">
				<div v-for="group of groups" :key="group.slug"
					 class="bg-white text-primary px-5 py-4 rounded-lg bg-gradient-to-bl group hover:from-primary hover:to-primary-lighter hover:text-white transition duration-200 shadow-md cursor-default">
					<h2 class="text-gray-500 group-hover:text-white text-sm mb-3">{{ group.title }}</h2>
					<ul class="flex flex-wrap gap-2">
						<li v-for="item in group.items" :key="item"
							class="rounded-md px-3 py-1 bg-primary bg-opacity-10 group-hover:bg-white group-hover:bg-opacity-25 transition duration-200 font-semibold">{{ item }}</li>
					</ul>
				</div>
			</div>
			<p class="leading-snug mb-4">My main skills revolve around frontend development: building products, and the component libraries and design systems behind them, with AI tools as a core part of how I develop. I complement this with backend, mobile and infrastructure experience from the products I built as a freelancer.</p>
		</div>
	</div>
</template>

<script>
export default {
	name: "skills",
	async asyncData({ $content }) {
		const groups = await $content('skills')
			.sortBy('order', 'asc')
			.fetch()

		return { groups }
	}
}
</script>

<style scoped>

</style>
