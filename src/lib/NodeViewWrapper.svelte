<script lang="ts" generics="T extends keyof SvelteHTMLElements = 'div'">
  import { getContext, onMount, tick } from 'svelte';
  import type { SvelteHTMLElements } from 'svelte/elements';

  import { TIPTAP_NODE_VIEW } from './context.js';
  import type { TiptapNodeViewContext } from './types.js';

  type Props = SvelteHTMLElements[T] & {
    as?: T;
  };

  const { as = 'div' as T, children, ...rest }: Props = $props();

  const { onDragStart } = getContext<TiptapNodeViewContext>(TIPTAP_NODE_VIEW);
  let element: HTMLElement | undefined;

  onMount(async () => {
    await tick();
    if (element) element.style.whiteSpace = 'normal';
  });
</script>

<svelte:element this={as} bind:this={element} data-node-view-wrapper="" role="none" {...rest} ondragstart={onDragStart}>
  {#if children}
    {@render children()}
  {/if}
</svelte:element>
