<script module lang="ts">
	/**
	 * What .btn is made of, classified. The props follow the families the
	 * project registers: a family's `.css.d.ts` narrows them to what it ships
	 * (variants.ts, ADR 0015).
	 *
	 * AXES are mutually exclusive and named after what they impact. FLAGS are
	 * independent booleans. PARTS are class names the component renders itself
	 * and never exposes. The build fails if a .btn-* class in a family's CSS
	 * appears in none of the three.
	 */
	export const PREFIX = 'btn';

	export const AXES = {
		color: ['primary', 'secondary', 'accent', 'neutral', 'info', 'success', 'warning', 'error'],
		size: ['xxs', 'xs', 'sm', 'md', 'lg', 'xl', 'xxl', 'xxxl'],
		shape: ['square', 'circle'],
		width: ['wide', 'block'],
		/* The fill/border/text treatments. daisyUI ships them as flat
		   combinations rather than as orthogonal axes — `dash` is `outline`
		   plus a dashed border — so they are one axis, and `variant` is the
		   name we keep for an exclusive group with no better one. */
		variant: ['outline', 'dash', 'soft', 'ghost', 'link', 'classic', 'surface'],
		/* sunflower only: the hard shadow is the family, so moving or removing
		   it is its own axis and combines with everything above. */
		shadow: ['none', 'reverse']
	} as const;

	export const FLAGS = {
		active: 'Draw the button as if it were the current choice.'
	} as const;
	/* `ripple` is a part for now, not a flag: its prop carries behaviour (the
	   waves), so it is written by hand below, and offered whether or not the
	   family ships .btn-ripple. It leaves Button for an
	   attachment later. */
	/* `loading` is a part as well: its prop carries behaviour (busy, no
	   second press, the indicator), the class only lets a family dress it. */
	export const PARTS = ['ripple', 'ripple-wave', 'disabled', 'loading'] as const;
</script>

<script lang="ts">
	import type { Snippet } from 'svelte';
	import type { HTMLAnchorAttributes, HTMLButtonAttributes } from 'svelte/elements';
	import { applyAxes, cx, type AxisProps } from '../variants.js';
	import { settled } from '../motion.js';
	import Loading from './Loading.svelte';

	// `size` is ours — the HTML attribute of the same name is a character
	// count our CSS overrides anyway. Any axis whose name collides with an
	// attribute of the element we render must be Omitted like this, or renamed.
	interface Props
		extends AxisProps<typeof AXES, typeof FLAGS, typeof PREFIX>,
			Omit<HTMLButtonAttributes & HTMLAnchorAttributes, 'size' | 'color' | 'onpointerdown'> {
		/** Expanding wave from the pointer on press. */
		ripple?: boolean;
		/** Work under way after the press: a spinner, the button busy and out
		    of reach until it is done (no second press). */
		loading?: boolean;
		/** Where the spinner goes: before the label or after it. It takes the
		    place of the icon on that side, if there is one, so the button
		    keeps its width. */
		loadingAt?: 'start' | 'end';
		/** The size of the spinner (Loading's), to match the icon it replaces. */
		loadingSize?: 'xs' | 'sm' | 'md' | 'lg' | 'xl';
		/** Renders an <a> instead of a <button>. */
		href?: string;
		class?: string;
		children?: Snippet;
		/* Ours, because the ripple rides on it: the element may be a <button>
		   or an <a>, so the inherited overloaded signature cannot type it. */
		onpointerdown?: (event: PointerEvent & { currentTarget: EventTarget & HTMLElement }) => void;
	}

	// The axes are deliberately NOT destructured: they travel in `axes` and are
	// resolved by name against the AXES block. That is what keeps this half of
	// the file free of any axis by name — drop an axis up there and
	// nothing down here has to know.
	let {
		ripple = false,
		loading = false,
		loadingAt = 'start',
		loadingSize = 'xs',
		disabled = false,
		href,
		onpointerdown,
		class: klass = '',
		children,
		...axes
	}: Props = $props();

	let applied = $derived(applyAxes(PREFIX, AXES, FLAGS, axes));

	let classes = $derived(
		cx(
			PREFIX,
			applied.classes,
			ripple && `${PREFIX}-ripple`,
			loading && `${PREFIX}-loading`,
			// An <a> cannot be disabled, so the class carries what the attribute
			// would have: it is the only way the two states cannot drift apart.
			href && (disabled || loading) && `${PREFIX}-disabled`,
			klass
		)
	);

	// Live ripple waves; each renders a .btn-ripple-wave positioned at the
	// press point and removed once the family's motion on it has run.
	let waves = $state<{ id: number; x: number; y: number; size: number }[]>([]);
	let waveId = 0;

	function press(e: PointerEvent & { currentTarget: EventTarget & HTMLElement }) {
		if (ripple) {
			const rect = e.currentTarget.getBoundingClientRect();
			const x = e.clientX - rect.left;
			const y = e.clientY - rect.top;
			// Radius reaching the farthest corner, so the wave always covers it.
			const r = 2 * Math.hypot(Math.max(x, rect.width - x), Math.max(y, rect.height - y));
			waves.push({ id: waveId++, x, y, size: r });
		}
		onpointerdown?.(e);
	}
</script>

{#snippet body()}
	{#if loading && loadingAt === 'start'}
		<Loading variant="spinner" size={loadingSize} aria-hidden="true" />
	{/if}
	{@render children?.()}
	{#if loading && loadingAt === 'end'}
		<Loading variant="spinner" size={loadingSize} aria-hidden="true" />
	{/if}
	{#each waves as wave (wave.id)}
		<span
			class={`${PREFIX}-ripple-wave`}
			style="--ripple-x:{wave.x}px;--ripple-y:{wave.y}px;--ripple-size:{wave.size}px"
			use:settled={() => (waves = waves.filter((w) => w.id !== wave.id))}
		></span>
	{/each}
{/snippet}

{#if href}
	<a
		{...applied.rest}
		href={disabled || loading ? undefined : href}
		class={classes}
		aria-disabled={disabled || loading ? 'true' : undefined}
		aria-busy={loading || undefined}
		onpointerdown={press}
	>
		{@render body()}
	</a>
{:else}
	<button {...applied.rest} class={classes} disabled={disabled || loading} aria-busy={loading || undefined} onpointerdown={press}>
		{@render body()}
	</button>
{/if}
