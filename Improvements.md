# Improvements

## Vue Cli 4

As of writing this, Vue Cli 4 is in it's Release Candidate stages, from what I can tell it should work as a drop in replacement for Vue cli 3.

There will be an interactive upgrade using the global vue cli package via `vue upgrade`

there should be a pr/branch up from `ZainW` with RC3 as a starting point

## Vue 3

Vue 3 is going to be released soon....ish and will bring great improvements in mainly the size and performance areas.
It will also introduce a new composition API which should help with the creation of components.

List of things toi look out for:

- functional SFC's are dead, replace them with regular SFC's 
- Reactivity Caveats will be gone, which is AMAZING. Arrays and Objects should be easier to work with. ie use push/delete on arrays and it would just work reactively
- multiple root nodes, should be easier to create components without extra containment divs, easier usage of renderless components with multiple root level nodes
- More transparent component wrappers, ie v-bind="$attrs" should handle events and no v-model caveat of re-adding `input` and `change` events
- inherit attrs is dead, will need to bind via `v-bind="$attrs"` 
- $attrs includes all non-emitted listeners
- no more `native` event modifier
- `v-bind="attrs"` handles the magic for v-model on default html elements ir select, input etc.


Overall this is just some data taken from the talks of Chris fritz's talk and how its related to current Blaze implementation.

## Storybook

Ideally there is a better playground where both designers and coders can develop, use, test and implement components.

Storybook allows for a Hot reload environment with full scss support. creates entries for different types/styles of components and allows documentation to easily be written and accessible 


## Rollup + some rejigging

Using rollup would lower bundle sizes plus have support for ESM style loading of components

Personally am a big fan of [Bili](https://github.com/egoist/bili), when i tried this a long time ago I could not get the fonts to be packaged. Wondering if Lato and icon fonts should be installed by the user instead in a fashion they desire.

The ideal scenario is that people should have the ability to import certain components through destructuring such as `import {AoButton} from 'Blaze-vue'` and use as is


## Stylelint??

Current Stylelint implementation was pre proper vue support, either upgrading it or replacing/augmenting it with eslint=prettier is likely a good idea.

Ideally stylelint + eslint prettier works but I have no idea if it will