<script lang="ts">
	import { FontAwesomeIcon } from '@fortawesome/svelte-fontawesome';
	import { faRotate } from '@fortawesome/free-solid-svg-icons';

	const DEFAULT_COLOUR = 'hsl(0, 0%, 100%)';
	const KEYBOARD_ROWS = ['1234567890', 'QWERTYUIOP', 'ASDFGHJKL;', 'ZXCVBNM,./'];
	const KEYBOARD_KEYS = KEYBOARD_ROWS.join('');

	function randomColor() {
		const h = Math.random() * 360;
		const s = 40 + Math.random() * 20;
		const l = 40 + Math.random() * 16;
		return `hsl(${h}, ${s}%, ${l}%)`;
	}

	function hue(color: string) {
		return parseFloat(color.match(/hsl\(([\d.]+)/)![1]);
	}

	let folderName = $state(sessionStorage.getItem('folderName') ?? '');
	let folderInput: HTMLInputElement;

	let keyboardMode = $state(false);
	function handleKeydown(event: KeyboardEvent) {
		if (event.ctrlKey || event.metaKey || event.altKey) return;

		if (event.key === 'Enter') {
			folderInput.blur();
			event.preventDefault();
			keyboardMode = !keyboardMode;
			return;
		}

		if (event.key === 'Escape' || event.key === 'Backspace') {
			if (event.key === 'Backspace' && document.activeElement === folderInput) return;

			if (keyboardMode) {
				keyboardMode = false;
			}
			event.preventDefault();
			folderName = '';
			folderInput.focus();
			return;
		}

		if (event.key.length !== 1) return;

		if (event.key === ']') {
			event.preventDefault();
			shuffleColours();
			return;
		}

		if (keyboardMode) {
			const key = event.key.toUpperCase();
			const index = KEYBOARD_KEYS.indexOf(key);

			if (index !== -1) {
				event.preventDefault();
				selected = colours[index];
				return;
			}
		}

		if (document.activeElement === folderInput) return;

		folderName = event.key;
		folderInput.focus();
		folderInput.setSelectionRange(1, 1);

		event.preventDefault();
	}

	let colours: string[] = $state(
		Array.from({ length: 40 }, randomColor).sort((a, b) => hue(a) - hue(b))
	);
	function shuffleColours() {
		colours = Array.from({ length: 40 }, randomColor).sort((a, b) => hue(a) - hue(b));
		selected = colours[Math.floor(Math.random() * colours.length)];
	}

	let selected = $state(
		sessionStorage.getItem('selected') ?? colours[Math.floor(Math.random() * colours.length)]
	);
	if (!colours.includes(selected)) {
		const index = Math.floor(Math.random() * colours.length);
		colours[index] = selected;
		colours.sort((a, b) => hue(a) - hue(b));
	}

	$effect(() => {
		sessionStorage.setItem('selected', selected);
	});
	$effect(() => {
		sessionStorage.setItem('folderName', folderName);
	});

	let favicon = $derived(
	`data:image/svg+xml,${encodeURIComponent(`
		<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">
			<path
				d="M7 13 Q7 9 12 9 H27 L34 17 H52 Q58 17 58 23 V49 Q58 55 52 55 H12 Q7 55 7 49 Z"
				fill="${selected}"
				stroke="white"
				stroke-width="3"
				stroke-linejoin="round"
			/>
			<path
				d="M7 23 Q7 19 12 19 H52 Q58 19 58 25 V49 Q58 55 52 55 H12 Q7 55 7 49 Z"
				fill="${selected}"
				stroke="white"
				stroke-width="3"
				stroke-linejoin="round"
			/>
		</svg>
	`)}`
);
</script>

<svelte:window onkeydown={handleKeydown} />
<svelte:head>
	<title>{folderName || 'New Folder'}</title>

	<script>
		const colour = sessionStorage.getItem('selected');
		if (colour) {
			document.documentElement.style.backgroundColor = colour;
			document.body.style.backgroundColor = colour;
		}
	</script>

	<link rel="icon" type="image/svg+xml" sizes="any" href={favicon} />
</svelte:head>

<div class="container" style:background={selected}>
	<input
		bind:this={folderInput}
		class="text"
		type="text"
		id="folder"
		name="folder"
		placeholder="New Folder"
		bind:value={folderName}
	/>

	<div class={['grid', { 'keyboard-mode': keyboardMode }]}>
		{#each colours as colour, i}
			<button
				class="colour-button"
				style:background={colour}
				aria-label={keyboardMode ? `${KEYBOARD_KEYS[i]}: ${colour}` : colour}
				aria-pressed={selected === colour}
				onclick={() => {
					selected = colour;
				}}
			>
				{#if keyboardMode}
					<span class="key-label text">{KEYBOARD_KEYS[i]}</span>
				{/if}
			</button>
		{/each}
	</div>

	<button class="refresh" onclick={shuffleColours}>
		<FontAwesomeIcon icon={faRotate} />
		<span class="text">Shuffle colours</span>
		<span class="key-label text">]</span>
	</button>
</div>

<style>
	.text {
		font-family: system-ui, sans-serif;
	}

	.container {
		display: flex;
		flex-direction: column;
		width: 100vw;
		width: 100dvw;
		height: 100vh;
		height: 100dvh;
		align-items: center;
		justify-content: center;
		gap: 1vh;
		transition: background 200ms;
	}

	#folder {
		border: none;
		text-align: center;
		font-size: 30pt;
		background: none;
		color: white;
		opacity: 0.8;
		transition: opacity 150ms;
	}

	#folder:focus {
		outline: none;
	}

	.grid {
		display: grid;
		grid-template-columns: repeat(10, 1fr);
		grid-template-rows: repeat(4, 1fr);
		gap: 8px;
		width: min(90vw, 500px);
	}

	.grid.keyboard-mode {
		gap: 8px;
	}

	.keyboard-mode .colour-button:nth-child(n + 1):nth-child(-n + 10) {
		transform: translateX(-18px);
	}

	.keyboard-mode .colour-button:nth-child(n + 11):nth-child(-n + 20) {
		transform: translateX(-6px);
	}

	.keyboard-mode .colour-button:nth-child(n + 21):nth-child(-n + 30) {
		transform: translateX(6px);
	}

	.keyboard-mode .colour-button:nth-child(n + 31):nth-child(-n + 40) {
		transform: translateX(18px);
	}

	.key-label {
		font-size: clamp(12px, 2.5vw, 18px);
		font-weight: 700;
		color: white;
		opacity: 0.6;
		pointer-events: none;
	}

	.colour-button {
		aspect-ratio: 1;
		border: none;
		border-radius: 8px;
		cursor: pointer;
		transition: transform 150ms;
	}

	.colour-button:hover {
		transform: scale(1.1);
	}

	.colour-button[aria-pressed='true'] {
		border: 1px solid white;
	}

	.refresh {
		display: flex;
		align-items: center;
		gap: 8px;
		padding: 10px 16px;
		border: 1px solid white;
		border-radius: 8px;
		background: transparent;
		color: white;
		opacity: 0.6;
		font: inherit;
		cursor: pointer;
		transition: transform 150ms;
		justify-content: center;
	}

	.refresh:hover {
		transform: scale(1.05);
	}
</style>
