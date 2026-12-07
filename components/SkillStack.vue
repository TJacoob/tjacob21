<template>
	<div>
		<!-- Layers of a product, from the user down to the servers; the "across" group runs beside all of them -->
		<div class="flex flex-col bg-white rounded-lg shadow-md overflow-hidden" :class="compact ? 'sm:flex-row' : 'md:flex-row'">
			<div class="flex-1">
				<section v-for="(layer, i) of layers" :key="layer.slug"
						 class="px-5"
						 :class="[compact ? 'py-3' : 'py-4 lg:px-6 md:flex md:items-baseline', i > 0 ? 'border-t-2 border-secondary' : '']">
					<component :is="compact ? 'h3' : 'h2'"
							   class="text-primary font-semibold leading-tight flex-shrink-0"
							   :class="compact ? 'text-lg mb-1' : 'text-xl mb-2 md:mb-0 md:w-48'">
						{{ layer.title }}
					</component>
					<ul class="flex flex-wrap gap-x-6 gap-y-1 text-gray-800" :class="{ 'text-lg': !compact }">
						<li v-for="item in layer.items" :key="item">{{ item }}</li>
					</ul>
				</section>
			</div>
			<section v-if="across"
					 class="px-5 bg-gradient-to-b from-primary to-primary-lighter text-white"
					 :class="compact ? 'py-3 sm:w-48' : 'py-4 lg:px-6 md:w-64'">
				<component :is="compact ? 'h3' : 'h2'"
						   class="font-semibold leading-tight mb-1"
						   :class="compact ? 'text-lg' : 'text-xl md:mb-2'">
					{{ across.title }}
				</component>
				<ul :class="{ 'text-lg': !compact }">
					<li v-for="item in across.items" :key="item" class="leading-snug mb-1">{{ item }}</li>
				</ul>
			</section>
		</div>
		<!-- Groups that are not part of the stack, e.g. spoken languages -->
		<section v-for="group of aside" :key="group.slug"
				 class="bg-white rounded-lg shadow-md mt-6 px-5 py-4 lg:px-6 md:flex md:items-baseline">
			<component :is="compact ? 'h3' : 'h2'" class="text-primary font-semibold leading-tight flex-shrink-0 text-xl mb-2 md:mb-0 md:w-48">
				{{ group.title }}
			</component>
			<ul class="flex flex-wrap gap-x-6 gap-y-1 text-gray-800 text-lg">
				<li v-for="item in group.items" :key="item">{{ item }}</li>
			</ul>
		</section>
	</div>
</template>

<script>
export default {
	name: "SkillStack",
	props: {
		groups: { type: Array, required: true },
		compact: { type: Boolean, default: false },
	},
	computed: {
		layers() {
			return this.groups.filter(group => group.role === 'layer').sort((a, b) => a.order - b.order);
		},
		across() {
			return this.groups.find(group => group.role === 'across');
		},
		aside() {
			return this.groups.filter(group => group.role === 'aside');
		},
	},
}
</script>
