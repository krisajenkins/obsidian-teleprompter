<template>
  <div
    class="control-panel-view"
    :aria-label="tooltip"
    :data-tooltip-position="tooltipPosition"
    :class="{
      vertical: isVertical,
      horizontal: isHorizontal,
      compact: isCompact,
      disabled: !!disabled,
    }"
  >
    <component
      :is="component"
      v-if="component"
    />
  </div>
</template>

<script setup lang="ts">
import { useProvideControlStore } from '@/features/control/store/control.store'
import type { PluggableControl } from '@/features/control/types'
import { computed, toRefs } from 'vue'
import { usePanelStore } from '@/features/panel/store/panel.store'
import { PanelAlignment } from '@/features/panel/constants'

interface Props {
  item: PluggableControl
}

const props = defineProps<Props>()

const { item } = toRefs(props)

const {
  components,
  state: controlState,
  disabled
} = useProvideControlStore(item)

const {
  getIsCompact,
  isVertical,
  isHorizontal,
  tooltipLocation,
  state: panelState,
} = usePanelStore<PluggableControl>()

const justify = computed(() => {
  switch (panelState.value.alignment) {
    case PanelAlignment.LEFT:
      return 'flex-start'
    case PanelAlignment.RIGHT:
      return 'flex-end'
    default:
      return 'center'
  }
})

const isCompact = computed(() => getIsCompact({ width: 120, height: 80 }))

const component = computed(() =>
  isCompact.value
    ? components.getPanelCompactView()
    : components.getPanelView(),
)

const controlDesc = computed(() => typeof disabled.value === 'string'
  ? disabled.value
  : controlState.value.desc
)

// Use Obsidian's own tooltips (driven by aria-label, as setTooltip() does)
// rather than v-tooltip or a native title attribute: Vuetify overlays don't
// render in popout windows, and native title tooltips show unreliably there.
// Only set in the compact (icon-only) layout, where the label isn't visible.
const tooltip = computed(() =>
  isCompact.value
    ? [controlState.value.label, controlDesc.value].filter(Boolean).join('\n')
    : undefined,
)

// Place the tooltip on the side away from the panel's edge of the view.
const tooltipPosition = computed(
  () => tooltipLocation.value.split(' ')[0] as 'top' | 'bottom' | 'left' | 'right',
)
</script>

<style scoped lang="scss">
.control-panel-view {
  > :deep(.v-btn),
  :deep(.control-btn) {
    border-radius: 0;
    box-shadow: none;
    background: inherit;
    .v-btn__content {
      overflow: hidden;
      width: 100%;
      height: 100%;
      padding: 0.8em;
    }
  }

  &.disabled {
    opacity: 0.5;
    position: relative;
    &:after {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
    }
  }

  &.horizontal {
    //border-right: 1px solid rgba(var(--mono-rgb-100), 0.08);
    height: 100%;
    > :deep(.v-btn) {
      height: 100%;
    }

    &:not(.compact) {
      > :deep(*) {
        min-width: 165px;
        height: 100% !important;
        flex-shrink: 1;
        > .v-btn {
          height: 100% !important;
          flex-shrink: 1;
        }
      }
    }
  }

  &.vertical {
    width: 100%;
    //border-bottom: 1px solid rgba(var(--mono-rgb-100), 0.08);
    > :deep(.v-btn),
    :deep(.control-btn) {
      width: 100%;
      justify-content: v-bind(justify) !important;
    }
  }
}
</style>
