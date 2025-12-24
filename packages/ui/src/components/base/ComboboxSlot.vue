<template>
	<component
		:is="item.type === 'link' ? 'a' : 'span'"
		ref="element"
		:href="item.type === 'link' && !item.disabled ? item.href : undefined"
		:target="item.type === 'link' && !item.disabled ? item.target : undefined"
		:role="listbox ? 'option' : 'menuitem'"
		:aria-selected="listbox && selected"
		:aria-disabled="item.disabled || undefined"
		:data-focused="focused"
		class="flex items-center gap-2.5 cursor-pointer rounded-xl px-3 py-2 text-left transition-colors duration-150 hover:bg-surface-5 focus:bg-surface-5 select-none"
		:class="optionClasses"
		tabindex="-1"
		@click="handleClick"
		@mouseenter="handleMouseEnter"
	>
		<slot name="item" :item="item" :selected="selected">
			<div class="grid grid-cols-[1fr_auto] gap-2 items-center w-full">
				<div class="flex items-center gap-2 min-w-0">
					<component :is="item.icon" v-if="item.icon" class="h-5 w-5 shrink-0" />
					<span
						class="font-semibold leading-tight truncate"
						:class="
							listbox && selected ? 'text-brand' : selected ? 'text-contrast' : 'text-primary'
						"
					>
						{{ item.label }}
					</span>
				</div>
				<CheckIcon v-if="selected && listbox" class="shrink-0 h-5 w-5 text-brand" />
			</div>
		</slot>
	</component>
</template>

<script setup lang="ts" generic="T, M = undefined">
import { CheckIcon } from '@modrinth/assets'
import { computed, useTemplateRef } from 'vue'

import type { DropdownOption } from './combobox-types'

const element = useTemplateRef<HTMLAnchorElement | HTMLSpanElement>('element')

const props = defineProps<{
	item: DropdownOption<T, M>
	selected: boolean
	focused: boolean
	listbox: boolean
}>()

const emit = defineEmits<{
	click: [item: DropdownOption<T, M>]
	mouseenter: []
}>()

const optionClasses = computed(() => [
	props.item.class,
	{
		'bg-surface-5':
			(props.listbox && props.selected) || (props.focused && !(props.listbox && props.selected)),
		'text-brand': props.selected,
		'cursor-not-allowed opacity-50 pointer-events-none': props.item.disabled,
	},
])

function handleClick() {
	if (!props.item.disabled && props.item.type !== 'divider') {
		emit('click', props.item)
	}
}

function handleMouseEnter() {
	if (!props.item.disabled) {
		emit('mouseenter')
	}
}

defineExpose({
	focus: () => element.value?.focus(),
	scrollIntoView: (options?: ScrollIntoViewOptions) => element.value?.scrollIntoView(options),
})
</script>
