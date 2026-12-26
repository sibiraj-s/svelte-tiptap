<script lang="ts">
  import { onDestroy, onMount, tick } from 'svelte';
  import type { ComponentInputProps } from './types.js';

  type Props = ComponentInputProps<{}>;

  const { editor, children, class: className }: Props = $props();
  let element: HTMLElement;

  // `options.element` can also be a `{ mount }` object or a function, only an Element holds the editor nodes
  const getMountedElement = (): Element | null => {
    const target = editor?.options.element;
    return target instanceof Element ? target : null;
  };

  const init = async () => {
    await tick();
    if (!element) {
      return;
    }

    if (!editor?.options.element) {
      return;
    }

    if (editor.contentElement) {
      return;
    }

    // eslint-disable-next-line svelte/no-dom-manipulating
    element.append(...Array.from(getMountedElement()?.childNodes || []));
    editor.setOptions({ element });

    editor.contentElement = element;
  };

  onMount(init);

  onDestroy(() => {
    if (!editor) {
      return;
    }

    editor.contentElement = null;

    const mountedElement = getMountedElement();
    if (!mountedElement?.firstChild) {
      return;
    }

    const newElement = document.createElement('div');
    newElement.append(...Array.from(mountedElement.childNodes));

    editor.setOptions({
      element: newElement,
    });
  });
</script>

<div bind:this={element} class={className}></div>

{#if children}
  {@render children()}
{/if}
