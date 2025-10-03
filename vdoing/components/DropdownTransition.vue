<template>
  <transition
    name="dropdown"
    @enter="exportHeight"
    @after-enter="unexportHeight"
    @before-leave="exportHeight"
  >
    <slot />
  </transition>
</template>

<script>
export default {
  name: 'DropdownTransition',

  methods: {
    exportHeight (items) {
      // explicitly export height so that it can be transitioned
      items.style.height = items.scrollHeight + 'px'
    },

    unexportHeight (items) {
      items.style.height = ''
    }
  }
}
</script>

<style lang="stylus">
.dropdown-enter, .dropdown-leave-to
  height 0 !important
</style>
