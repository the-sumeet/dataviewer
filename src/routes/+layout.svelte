<script lang="ts">
	import { onMount } from 'svelte';
	import { browser } from '$app/environment';
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';
	import * as NavigationMenu from '$lib/components/ui/navigation-menu/index.js';

	import ChevronRightIcon from '@lucide/svelte/icons/chevron-right';
	import Sun from '@lucide/svelte/icons/sun';
	import Moon from '@lucide/svelte/icons/moon';

	import { Button } from '$lib/components/ui/button/index.js';

	let { children } = $props();

	type Theme = 'light' | 'dark';

	let theme: Theme = $state('light');

	const applyTheme = (next: Theme) => {
		if (!browser) return;
		const root = document.documentElement;
		root.classList.toggle('dark', next === 'dark');
		root.style.colorScheme = next;
		localStorage.setItem('theme', next);
		theme = next;
	};

	const toggleTheme = () => {
		applyTheme(theme === 'light' ? 'dark' : 'light');
	};

	onMount(() => {
		if (!browser) return;
		const stored = localStorage.getItem('theme');
		const initial: Theme =
			stored === 'dark' || stored === 'light'
				? stored
				: window.matchMedia('(prefers-color-scheme: dark)').matches
					? 'dark'
					: 'light';

		applyTheme(initial);
	});
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div class="flex flex-col h-screen">
	<NavigationMenu.Root
		class="w-full max-w-none items-center justify-between border-b bg-background px-4 py-3 flex-none"
	>
		<NavigationMenu.List>
			<NavigationMenu.Item>
				<NavigationMenu.Trigger>Item One</NavigationMenu.Trigger>
				<NavigationMenu.Content>
					<NavigationMenu.Link>Link</NavigationMenu.Link>
				</NavigationMenu.Content>
			</NavigationMenu.Item>
		</NavigationMenu.List>

		<Button
			onclick={toggleTheme}
			aria-label={`Activate ${theme === 'light' ? 'dark' : 'light'} mode`}
			variant="outline"
			size="icon"
			class="size-8"
		>
			{#if theme === 'light'}
				<Sun class="size-4" />
			{:else}
				<Moon class="size-4" />
			{/if}
		</Button>
	</NavigationMenu.Root>

	<div class="flex-1 h-full overflow-y-hidden">
		{@render children?.()}
	</div>
</div>
