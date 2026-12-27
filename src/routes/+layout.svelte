<script lang="ts">
	import { afterNavigate, goto } from '$app/navigation';
	import { page } from '$app/state';
	import { setContext, untrack } from 'svelte';
	import duration from 'dayjs/plugin/duration';
	import dayjs from 'dayjs';
	import relativeTime from 'dayjs/plugin/relativeTime';
	import autoAnimate from '@formkit/auto-animate';
	import IconMoon from '@lucide/svelte/icons/moon';
	import IconSun from '@lucide/svelte/icons/sun';

	import '../app.css';
	import type { LayoutProps } from './$types';
	import { resolve } from '$app/paths';
	import type { Path } from '$app/types';

	dayjs.extend(duration);
	dayjs.extend(relativeTime);

	if (typeof window != 'undefined') {
		console.log(`
	|-----------------------------------------------------|
	| Hello. If you want to check the code, you can find  |
	| it here.                                            |
	| https://github.com/AhmadMayo/website                |
	|-----------------------------------------------------|
	`);
	}

	const { data, children }: LayoutProps = $props();

	const canonicalURL = $derived(`${page.url.origin}${page.url.pathname}`);

	let themeMode = $state<'light' | 'dark'>(
		untrack(() => data.initialThemeMode),
	);
	$effect.pre(() => {
		document.documentElement.setAttribute('data-mode', themeMode);
		document.cookie = `theme-mode=${themeMode}; path=/`;
	});

	let contentContainer: HTMLElement;

	afterNavigate(({ shallow }) => {
		if (shallow) {
			return;
		}

		setTimeout(() => {
			contentContainer.scrollTo({ top: 0, behavior: 'smooth' });
		}, 100);
	});

	const allRoutes: Array<{ label: string; url: Path }> = [
		{ label: 'About Me', url: 'about' },
		{ label: 'My Experience', url: 'experience' },
		{ label: 'My Skills', url: 'skills' },
		{ label: 'Remember Snake?', url: 'snake' },
	];
	const menuRoutes = $derived(
		allRoutes.filter((route) => route.url != page.url.pathname),
	);
	let selectionIndex = $state(0);
	let linksParentEl: HTMLUListElement | undefined;
	$effect(() => {
		const el = linksParentEl?.children[selectionIndex]?.querySelector(
			'.selection-link',
		) as HTMLAnchorElement | null;

		if (!el) {
			return;
		}
		el?.focus();
	});

	let selected = $state<null | number>(null);
	$effect(() => {
		void page.url;
		selected = null;
		selectionIndex = 0;
	});

	setContext('linksMenu', linksMenu);
</script>

<svelte:head>
	<link
		rel="canonical"
		href={canonicalURL}
	/>
</svelte:head>

<svelte:window
	onkeydown={(event) => {
		if (!linksParentEl) {
			return;
		}

		if (event.ctrlKey || event.shiftKey || event.altKey) {
			return;
		}

		if (event.key == 'Backspace') {
			window.history.back();
			return;
		}

		if (event.key == 'a') {
			goto(resolve('/about'));
			return;
		}

		if (event.key == 'e') {
			goto(resolve('/experience'));
			return;
		}

		if (event.key == 's') {
			goto(resolve('/skills'));
			return;
		}

		if (event.key == 'Enter' || event.key == 'ArrowRight') {
			if (selected != null) {
				return;
			}

			event.preventDefault();
			selected = selectionIndex;
			return;
		}

		const isScrolledToBottom =
			Math.abs(
				contentContainer.scrollHeight -
					contentContainer.scrollTop -
					contentContainer.clientHeight,
			) < 1;

		if (event.key == 'ArrowUp') {
			if (isScrolledToBottom && selectionIndex != 0) {
				event.preventDefault();
				event.stopPropagation();
				selectionIndex =
					(menuRoutes.length + selectionIndex - 1) % menuRoutes.length;
			} else {
				contentContainer.scrollTo({
					top: contentContainer.scrollTop - 100,
					behavior: 'smooth',
				});
			}
			return;
		}

		if (event.key == 'ArrowDown') {
			if (isScrolledToBottom) {
				event.preventDefault();
				event.stopPropagation();
				selectionIndex = (selectionIndex + 1) % menuRoutes.length;
			} else {
				contentContainer.scrollTo({
					top: contentContainer.scrollTop + 100,
					behavior: 'smooth',
				});
			}
			return;
		}
	}}
/>

<div class="flex h-dvh w-full grow items-stretch justify-center px-8 py-24">
	<div
		data-theme="modern"
		class="
			console
			bg-surface-900 grid
			max-w-4xl grow basis-0
			grid-cols-1 grid-rows-[1fr_8rem] p-2 md:grid-rows-[1fr_12rem]
		"
	>
		<main
			bind:this={contentContainer}
			use:autoAnimate={{}}
			class="col-start-1 col-end-2 row-start-1 row-end-2 flex flex-col gap-4 overflow-auto bg-white p-2 text-black transition-colors duration-200 dark:bg-black dark:text-white"
		>
			{@render children()}
		</main>
		<footer
			class="col-start-1 col-end-2 row-start-2 row-end-3 flex items-center justify-around text-white"
		>
			<!-- Arrows -->
			<div
				class="
					grid h-24 w-24
					grid-cols-[35%_10%_10%_10%_35%] grid-rows-[35%_10%_10%_10%_35%]
					text-gray-600
				"
			>
				<!-- Left -->
				<div
					class="button col-start-1 col-end-3 row-start-2 -row-end-2 transition ease-out"
				>
					<button
						class="
							block h-full w-full
							bg-current
							[clip-path:polygon(0%_0%,65%_0%,100%_50%,65%_100%,0%_100%)]
						"
						aria-label="Left Arrow"
						onclick={() => {
							window.dispatchEvent(
								new KeyboardEvent('keydown', { key: 'ArrowLeft' }),
							);
						}}
					>
					</button>
				</div>
				<!-- Up -->
				<div
					class="button col-start-2 -col-end-2 row-start-1 row-end-3 transition ease-out"
				>
					<button
						class="
							h-full w-full
							bg-current
							[clip-path:polygon(0%_0%,100%_0%,100%_65%,50%_100%,0%_65%)]
						"
						aria-label="Arrow Up"
						onmousedown={() => {
							window.dispatchEvent(
								new KeyboardEvent('keydown', { key: 'ArrowUp' }),
							);
						}}
					>
					</button>
				</div>
				<!-- Right -->
				<div
					class="button -col-start-3 -col-end-1 row-start-2 -row-end-2 transition ease-out"
				>
					<button
						class="
							block h-full w-full
							bg-current
							[clip-path:polygon(0%_50%,35%_0%,100%_0%,100%_100%,35%_100%)]
						"
						aria-label="Arrow Right"
						onclick={() => {
							window.dispatchEvent(
								new KeyboardEvent('keydown', { key: 'ArrowRight' }),
							);
						}}
					></button>
				</div>
				<!-- Down -->
				<div
					class="button col-start-2 -col-end-2 -row-start-3 -row-end-1 transition ease-out"
				>
					<button
						class="
							h-full w-full
							bg-current
							[clip-path:polygon(0%_35%,50%_0%,100%_35%,100%_100%,0%_100%)]
						"
						aria-label="Arrow Down"
						onmousedown={() => {
							window.dispatchEvent(
								new KeyboardEvent('keydown', { key: 'ArrowDown' }),
							);
						}}
					></button>
				</div>
			</div>
			<nav
				class="flex flex-col items-start gap-2 sm:flex-row sm:gap-4 lg:gap-12"
			>
				{#snippet internalLinkButton({
					href,
					label,
					ariaLabel,
				}: {
					href: Path;
					label: string;
					ariaLabel: string;
				})}
					<div class="flex items-center gap-2 sm:flex-col lg:gap-4">
						<a
							class="button block h-4 w-8 bg-gray-600"
							href={resolve(href)}
							aria-label={ariaLabel}
						></a>
						<span class="text-xs">{label}</span>
					</div>
				{/snippet}

				{@render internalLinkButton({
					href: 'about',
					label: 'A',
					ariaLabel: 'About',
				})}
				{@render internalLinkButton({
					href: 'experience',
					label: 'E',
					ariaLabel: 'Experience',
				})}
				{@render internalLinkButton({
					href: 'skills',
					label: 'S',
					ariaLabel: 'Skills',
				})}
				<label
					class="
						bg-surface-950 flex h-5
						w-9
						items-center rounded-full
						inset-shadow-sm inset-shadow-black
						{themeMode == 'light' ? 'gap-0' : 'gap-5'}
						transition-all
					"
				>
					<input
						type="checkbox"
						class="hidden h-1 w-1"
						onchange={() => {
							themeMode = themeMode == 'light' ? 'dark' : 'light';
						}}
					/>
					<div class="w-0"></div>
					<div
						class="grid h-4 w-4 place-items-center rounded-full bg-white text-black"
					>
						{#if themeMode == 'light'}
							<IconSun size="12" />
						{/if}
						{#if themeMode == 'dark'}
							<IconMoon size="12" />
						{/if}
					</div>
				</label>
			</nav>

			<div
				class="grid h-20 w-20 grid-cols-[45%_5%_5%_45%] grid-rows-[45%_5%_5%_45%]"
			>
				<a
					aria-label="github account"
					href="https://github.com/AhmadMayo"
					target="_blank"
					class="
						button col-start-2
						col-end-5 row-start-1 row-end-4 grid
						place-items-center overflow-hidden
						rounded-full bg-white p-1 transition ease-out
					"
					ondragstart={(event) => {
						event.preventDefault();
					}}
				>
					<enhanced:img
						src="/static/github-8bit.png"
						alt="github account"
						class="h-full w-full object-cover"
					></enhanced:img>
				</a>
				<a
					aria-label="linkedin account"
					href="https://www.linkedin.com/in/ahmad-mayo/"
					target="_blank"
					class="
						button col-start-1
						col-end-4 row-start-2 row-end-5 grid
						place-items-center overflow-hidden
						rounded-full bg-white p-2 transition ease-out
					"
					ondragstart={(event) => {
						event.preventDefault();
					}}
				>
					<enhanced:img
						src="/static/linkedin-8bit.webp"
						alt="linkedin account"
						class="h-full w-full object-cover"
					></enhanced:img>
				</a>
			</div>
		</footer>
	</div>
</div>

{#snippet linksMenu()}
	<nav>
		<ul bind:this={linksParentEl}>
			{#each menuRoutes as { label, url }, index (index)}
				<li>
					<a
						class="
								relative
								focus:outline-none
								{selectionIndex == index ? 'text-primary-800 dark:text-primary-500' : ''}
								{selected == index ? 'selected' : ''}
								selection-link
								ps-4
								{selectionIndex == index ? 'before:opacity-100' : 'before:opacity-0'}
							"
						href={resolve(url)}
						onfocus={() => {
							selectionIndex = index;
						}}
						onclick={(event) => {
							event.preventDefault();
							selected = index;
						}}
						onanimationend={() => {
							goto(resolve(url));
						}}
					>
						{label}
					</a>
				</li>
			{/each}
		</ul>
	</nav>
{/snippet}

<style lang="postcss">
	@reference "tailwindcss";

	.console {
		--outer-border-color: var(--color-tertiary-900);
		--inner-border-color: var(--color-tertiary-700);
		/* --outer-border-color: rgba(var(--color-tertiary-900) / 1);
		--inner-border-color: rgba(var(--color-tertiary-700) / 1); */
		--pixel-size: 0.25rem;
		--shadow-x: -3px;
		--shadow-y: 3px;

		/*
			Pixelated border radius
			Reference: https://codepen.io/fallwestmike/pen/ezOGJK
		*/
		box-shadow:
			/*
				Inner border layer
			*/
			calc(var(--pixel-size) * -2) 0 0 0 var(--inner-border-color),
			calc(var(--pixel-size) * 2) 0 0 0 var(--inner-border-color),
			0 calc(var(--pixel-size) * -1) 0 var(--pixel-size)
				var(--inner-border-color),
			0 var(--pixel-size) 0 var(--pixel-size) var(--inner-border-color),
			0 calc(var(--pixel-size) * -4) 0 0 var(--inner-border-color),
			0 calc(var(--pixel-size) * 4) 0 0 var(--inner-border-color),
			0 calc(var(--pixel-size) * -6) 0 calc(var(--pixel-size) * -1)
				var(--inner-border-color),
			0 calc(var(--pixel-size) * 6) 0 calc(var(--pixel-size) * -1)
				var(--inner-border-color),
			0 calc(var(--pixel-size) * -8) 0 calc(var(--pixel-size) * -2)
				var(--inner-border-color),
			0 calc(var(--pixel-size) * 8) 0 calc(var(--pixel-size) * -2)
				var(--inner-border-color),
			0 calc(var(--pixel-size) * -11) 0 calc(var(--pixel-size) * -4)
				var(--inner-border-color),
			0 calc(var(--pixel-size) * 11) 0 calc(var(--pixel-size) * -4)
				var(--inner-border-color),
			0 calc(var(--pixel-size) * -14) 0 calc(var(--pixel-size) * -6)
				var(--inner-border-color),
			0 calc(var(--pixel-size) * 14) 0 calc(var(--pixel-size) * -6)
				var(--inner-border-color),
			/*
				Outer border layer
			*/ calc(var(--pixel-size) * -3) 0 0 0
				var(--outer-border-color),
			calc(var(--pixel-size) * 3) 0 0 0 var(--outer-border-color),
			0 0 0 calc(var(--pixel-size) * 2) var(--outer-border-color),
			0 calc(var(--pixel-size) * -3) 0 var(--pixel-size)
				var(--outer-border-color),
			0 calc(var(--pixel-size) * 3) 0 var(--pixel-size)
				var(--outer-border-color),
			0 calc(var(--pixel-size) * -5) 0 0 var(--outer-border-color),
			0 calc(var(--pixel-size) * 5) 0 0 var(--outer-border-color),
			0 calc(var(--pixel-size) * -7) 0 calc(var(--pixel-size) * -1)
				var(--outer-border-color),
			0 calc(var(--pixel-size) * 7) 0 calc(var(--pixel-size) * -1)
				var(--outer-border-color),
			0 calc(var(--pixel-size) * -9) 0 calc(var(--pixel-size) * -2)
				var(--outer-border-color),
			0 calc(var(--pixel-size) * 9) 0 calc(var(--pixel-size) * -2)
				var(--outer-border-color),
			0 calc(var(--pixel-size) * -12) 0 calc(var(--pixel-size) * -4)
				var(--outer-border-color),
			0 calc(var(--pixel-size) * 12) 0 calc(var(--pixel-size) * -4)
				var(--outer-border-color),
			0 calc(var(--pixel-size) * -15) 0 calc(var(--pixel-size) * -6)
				var(--outer-border-color),
			0 calc(var(--pixel-size) * 15) 0 calc(var(--pixel-size) * -6)
				var(--outer-border-color),
			/*
				Inset shadow
			*/ var(--shadow-x) var(--shadow-y) 0 #000000 inset;
	}

	.button {
		--shadow-x: -3px;
		--shadow-y: 3px;

		filter: drop-shadow(var(--shadow-x) var(--shadow-y) 0 #000000);
		touch-action: manipulation;
		user-select: none;
	}
	.button:active {
		--shadow-x: -1.5px;
		--shadow-y: 1.5px;
	}

	.selection-link:before {
		--size: 3px;
		--color: currentColor;
		content: '';
		left: 0;
		top: calc(50% - 0.5rem + 1px);
		position: absolute;
		width: var(--size);
		height: var(--size);
		box-shadow:
			var(--size) var(--size) 0 0 var(--color),
			calc(var(--size) * 2) calc(var(--size) * 2) 0 0 var(--color),
			var(--size) calc(var(--size) * 3) 0 0 var(--color);
	}

	.selected {
		animation: selection 0.5s 2 linear;
	}
	@keyframes selection {
		0% {
			opacity: 1;
		}

		50% {
			opacity: 0;
		}

		100% {
			opacity: 1;
		}
	}
</style>
