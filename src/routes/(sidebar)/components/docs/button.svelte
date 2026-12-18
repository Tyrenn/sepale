<script module lang="ts">
	/**
	 * The hand-written half of this page: what the component is, what each
	 * of its classes does, and what its props mean. WHICH classes exist is
	 * not written here — that is read back from the active family's compiled
	 * CSS (src/lib/generated/components.ts), so a page cannot claim a class
	 * the family does not ship.
	 *
	 * `namespaces` is the one piece of structure: it says which classes
	 * belong here. Nothing else can know that `.title` is part of `text`.
	 */
	import type { ComponentDoc } from '../doc.js';

	export const DOC: ComponentDoc = {
		namespaces: ["btn"],
		description:
			"The thing you press. Sized from its own font-size, so a button in a larger context grows without a breakpoint.",
		classes: {
			"btn-active": "Draw it as the current choice without it being pressed.",
			"btn-disabled": "For an <a>, which cannot carry the disabled attribute.",
			"btn-ripple": "Arm the press wave; the wave itself is drawn by the component.",
			"btn-ripple-wave": "One wave, positioned at the press point and removed once the family's motion on it has run (at once if it draws none).",
			"btn-loading": "Work under way: set by the loading prop, which also renders the spinner, marks the button busy and disabled.",
			"btn-block": "Full width of its container.",
			"btn-wide": "Wider than its content, without filling the row."
		},
		props: {
			Button: [
				{
					name: "active",
					type: "boolean",
					default: "false",
					description: "Draw the button as if it were the current choice."
				},
				{
					name: "ripple",
					type: "boolean",
					default: "false",
					description: "Expanding wave from the pointer on press."
				},
				{
					name: "loading",
					type: "boolean",
					default: "false",
					description: "Work under way after the press: a spinner, aria-busy, and no second press until it is done."
				},
				{
					name: "loadingAt",
					type: "'start' | 'end'",
					default: "'start'",
					description: "Where the spinner goes: before the label or after it. It takes the place of the icon on that side, if there is one, so the button keeps its width."
				},
				{
					name: "loadingSize",
					type: "'xs' | 'sm' | 'md' | 'lg' | 'xl'",
					default: "'xs'",
					description: "The size of the spinner, to match the icon it replaces."
				},
				{
					name: "href",
					type: "string",
					description: "Renders an <a> instead of a <button>."
				},
				{
					name: "onpointerdown",
					type: "(event: PointerEvent & { currentTarget: EventTarget & HTMLElement }) => void",
					description: "Ours: the element may be a <button> or an <a>, so the inherited overloaded signature cannot type it — and the ripple rides on it."
				}
			]
		}
	};
</script>

<script lang="ts">
	import Section from '../../Section.svelte';
	import {
		Button
	} from '$lib/index.js';
</script>

	<Section
		title="Button sizes"
		subtitle="Buttons scale intrinsically with font-size — no breakpoints."
		svelte={`<Button size="xs">Xsmall</Button>
<Button size="sm">Small</Button>
<Button>Medium</Button>
<Button size="lg">Large</Button>
<Button size="xl">Xlarge</Button>`}
		html={`<button class="btn btn-xs">Xsmall</button>
<button class="btn btn-sm">Small</button>
<button class="btn">Medium</button>
<button class="btn btn-lg">Large</button>
<button class="btn btn-xl">Xlarge</button>`}
	>
		<Button size="xs">Xsmall</Button>
		<Button size="sm">Small</Button>
		<Button>Medium</Button>
		<Button size="lg">Large</Button>
		<Button size="xl">Xlarge</Button>
	</Section>

	<Section
		title="Button colors"
		svelte={`<Button color="neutral">Neutral</Button>
<Button color="primary">Primary</Button>
<Button color="secondary">Secondary</Button>
<Button color="accent">Accent</Button>
<Button color="info">Info</Button>
<Button color="success">Success</Button>
<Button color="warning">Warning</Button>
<Button color="error">Error</Button>`}
		html={`<button class="btn btn-neutral">Neutral</button>
<button class="btn btn-primary">Primary</button>
<button class="btn btn-secondary">Secondary</button>
<button class="btn btn-accent">Accent</button>
<button class="btn btn-info">Info</button>
<button class="btn btn-success">Success</button>
<button class="btn btn-warning">Warning</button>
<button class="btn btn-error">Error</button>`}
	>
		<Button color="neutral">Neutral</Button>
		<Button color="primary">Primary</Button>
		<Button color="secondary">Secondary</Button>
		<Button color="accent">Accent</Button>
		<Button color="info">Info</Button>
		<Button color="success">Success</Button>
		<Button color="warning">Warning</Button>
		<Button color="error">Error</Button>
	</Section>

	<Section
		title="Button variants"
		svelte={`<Button variant="outline" color="primary">Outline</Button>
<Button variant="dash" color="primary">Dash</Button>
<Button variant="soft" color="primary">Soft</Button>
<Button variant="ghost">Ghost</Button>
<Button variant="link">Link</Button>`}
		html={`<button class="btn btn-outline btn-primary">Outline</button>
<button class="btn btn-dash btn-primary">Dash</button>
<button class="btn btn-soft btn-primary">Soft</button>
<button class="btn btn-ghost">Ghost</button>
<button class="btn btn-link">Link</button>`}
	>
		<Button variant="outline" color="primary">Outline</Button>
		<Button variant="dash" color="primary">Dash</Button>
		<Button variant="soft" color="primary">Soft</Button>
		<Button variant="ghost">Ghost</Button>
		<Button variant="link">Link</Button>
	</Section>

	<Section
		title="Ripple"
		subtitle="Opt-in Material-style ripple — an expanding wave from the press point."
		svelte={`<Button ripple>Ripple</Button>
<Button ripple color="primary">Primary</Button>
<Button ripple color="accent" size="lg">Large</Button>
<Button ripple variant="soft" color="secondary">Soft</Button>`}
		html={`<!-- .btn-ripple clips the wave; the <Button ripple> component injects
     a .btn-ripple-wave <span> at the press point (see button.css). -->
<button class="btn btn-ripple">Ripple</button>`}
	>
		<Button ripple>Ripple</Button>
		<Button ripple color="primary">Primary</Button>
		<Button ripple color="accent" size="lg">Large</Button>
		<Button ripple variant="soft" color="secondary">Soft</Button>
	</Section>

	<Section
		title="Loading"
		subtitle="While the work the press started runs: a spinner, the button busy and out of reach. The spinner takes the place of the icon on its side (loadingAt), the button keeps its width."
		svelte={`<Button loading color="primary">Publishing</Button>
<Button loading variant="outline">Saving</Button>
<Button loading loadingAt="end" color="primary">Sign in <ChevronRight /></Button>`}
		html={`<button class="btn btn-primary btn-loading" disabled aria-busy="true">
  <span class="loading loading-spinner loading-xs" aria-hidden="true"></span>
  Publishing
</button>`}
	>
		<Button loading color="primary">Publishing</Button>
		<Button loading variant="outline">Saving</Button>
		<Button loading loadingAt="end" color="primary">Sign in <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m9 18 6-6-6-6" /></svg></Button>
	</Section>

	<Section
		title="States & widths"
		svelte={`<Button active color="primary">Active</Button>
<Button width="wide">Wide</Button>
<Button disabled>Disabled</Button>`}
		html={`<button class="btn btn-active btn-primary">Active</button>
<button class="btn btn-wide">Wide</button>
<button class="btn" disabled>Disabled</button>`}
	>
		<Button active color="primary">Active</Button>
		<Button width="wide">Wide</Button>
		<Button disabled>Disabled</Button>
	</Section>

	<Section
		title="Classic and surface"
		subtitle="dahlia only. Radix separates a raised button from a flat one drawn on a surface — two treatments the other families fold into soft and outline."
		svelte={`<Button variant="classic" color="primary">Classic</Button>
<Button variant="surface" color="primary">Surface</Button>`}
		html={`<button class="btn btn-classic btn-primary">Classic</button>
<button class="btn btn-surface btn-primary">Surface</button>`}
	>
		<Button variant="classic" color="primary">Classic</Button>
		<Button variant="surface" color="primary">Surface</Button>
		<Button variant="classic">Classic</Button>
		<Button variant="surface">Surface</Button>
	</Section>

	<Section
		title="Moving the shadow"
		subtitle="sunflower only. The hard shadow IS the family, so where it sits — or whether it sits at all — is an axis of its own, and it combines with every other one."
		svelte={`<Button color="primary">Default</Button>
<Button color="primary" shadow="reverse">Reverse</Button>
<Button color="primary" shadow="none">None</Button>`}
		html={`<button class="btn btn-primary">Default</button>
<button class="btn btn-primary btn-reverse">Reverse</button>
<button class="btn btn-primary btn-noshadow">None</button>`}
	>
		<Button color="primary">Default</Button>
		<Button color="primary" shadow="reverse">Reverse</Button>
		<Button color="primary" shadow="none">None</Button>
	</Section>
