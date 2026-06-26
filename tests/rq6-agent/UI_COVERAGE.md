# UI Coverage (Progress: 27/27)
Legend: [ ] not yet tested  -  [x] test written and passing  -  [~] intentionally skipped (reason)

## Navigation
- [x] `/` - Home index page — grid of route links, click navigates to correct page
- [x] `/:pathMatch(.*)*` - 404 Not Found — shows 404 message, "Go Home" link returns to /

## Animate Presence
- [x] `/animate-presence` - Basic toggle show/hide with AnimatePresence exit animation
- [x] `/animate-presence/group-animatepresence` - LayoutGroup + AnimatePresence expand/collapse pre element
- [x] `/animate-presence/multi-motion` - 3 motion divs, onExitComplete callback (#exit-status)
- [x] `/animate-presence/nested-motion` - Nested parent/child/grandchild motion toggle
- [x] `/animate-presence/v-show-shared-layout` - v-show shared layout, animation state tracking (#small-box, #large-box)
- [x] `/animate-presence/variants` - Variants with stagger list show/hide

## Directive
- [x] `/directive` - 8 sections: props extraction, binding, initial:false, hover/press, variants, inView, reactive x move, mount/unmount
- [x] `/directive/preset` - v-fade-in, v-slide-up, v-scale-in presets, override, toggle mount/unmount

## Drag
- [x] `/drag` - Drag box within container constraints (.cursor-move)
- [x] `/drag/constraints-animation` - Two drag boxes (drag-box-1 with constraints, drag-box-2 with snapToOrigin)
- [x] `/drag/drag-scroll-while-drag` - Drag inside scrollable container and window scroll drag
- [x] `/drag/drag-snap-to-origin` - snap-to-origin-box, drag/snap-back counters increment on drag

## Gestures
- [x] `/gestures` - Box responds to hover and tap (.cursor-pointer present)
- [x] `/gestures/hover` - Sidebar menu toggle, 5 list items, open/close via button

## Layout
- [x] `/layout/layout-mount` - Toggle shows #container + #layout-child (100×100px), hide removes them

## Scroll
- [x] `/scroll-horizontal` - Horizontal scroll container (300×100px), scrollX + scrollXProgress values, update on scroll
- [x] `/scroll-presets` - ScrollOffset.Enter preset, scrollYProgress displayed, updates on scroll
- [x] `/scroll-reactive` - Toggle y/x axis (current-axis indicator), scroll values update on container scroll
- [x] `/scroll-test` - Motion component as container/target, scrollY/progress values, scroll triggers update

## Misc
- [x] `/dynamic-variant` - toggle-btn and motion-btn present, toggle changes whileInView variant
- [x] `/pop-layout` - Add item button increments data-key, popLayout checkbox, popLayout mode add/remove items
- [x] `/reorder/auto-scroll` - Vertical (items 0/1/2) and horizontal (1-A/2-B/3-C) reorder lists with containers
- [x] `/test` - v-motion mount/unmount toggle with nested layout-ids
- [x] `/transition-arc` - 4 arc sections: ping-pong button (ping-box), rotate button, axis button (step counter), layout swap button
- [x] `/home` - Empty page loads without JS error, URL resolves to /home
