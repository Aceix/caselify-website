<script setup lang="ts">
import { cn } from '@/lib/utils'
import { ChevronDown, X } from 'lucide-vue-next'
import { injectSelectRootContext, SelectIcon, SelectTrigger, type SelectTriggerProps, useForwardProps } from 'reka-ui'
import { computed, type HTMLAttributes, inject } from 'vue'

const props = defineProps<SelectTriggerProps & { class?: HTMLAttributes['class'] }>()

const delegatedProps = computed(() => {
  const { class: _, ...delegated } = props

  return delegated
})

const forwardedProps = useForwardProps(delegatedProps)

const context = injectSelectRootContext()
const isClearable = inject('clearable', computed(() => false))

const hasValue = computed(() => {
  const value = context?.modelValue?.value
  return value !== undefined && value !== null && value !== ''
})

function handleClear(e: Event) {
  e.stopPropagation()
  if (context?.modelValue) {
    context.modelValue.value = undefined
  }
}
</script>

<template>
  <SelectTrigger
    v-bind="forwardedProps"
    :class="cn(
      'flex h-9 w-full items-center justify-between whitespace-nowrap rounded-md border border-input bg-transparent px-3 py-2 text-sm shadow-sm ring-offset-background data-[placeholder]:text-muted-foreground focus:outline-none focus:ring-1 focus:ring-ring disabled:cursor-not-allowed disabled:opacity-50 [&>span]:truncate text-start',
      props.class,
    )"
  >
    <slot />
    <SelectIcon as-child>
      <div class="flex items-center gap-1">
        <X
          v-if="hasValue && isClearable"
          class="w-4 h-4 opacity-50 hover:opacity-100 shrink-0 cursor-pointer text-muted-foreground"
          @pointerdown.stop
          @click.stop="handleClear"
        />
        <ChevronDown class="w-4 h-4 opacity-50 shrink-0" />
      </div>
    </SelectIcon>
  </SelectTrigger>
</template>
