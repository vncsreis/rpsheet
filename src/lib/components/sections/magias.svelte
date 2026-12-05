<script lang="ts">
	import { globalFicha } from '#lib/ficha.svelte.ts';
	import { getLabel } from '#lib/labels.svelte.ts';
	import { ChevronDown, ChevronUp, Icon, PencilSquare, Trash } from 'svelte-hero-icons';
	import ModalMagia from '../ui/modals/modalMagia.svelte';
	import ModalConfirm from '../ui/modals/modalConfirm.svelte';
	import { fade, slide } from 'svelte/transition';

	let levels = $derived.by(() => new Set(globalFicha.ficha.magias.map((magia) => magia.nivel)));
	let levelsOpen = $state([...new Set(globalFicha.ficha.magias.map((magia) => magia.nivel))]);
	function toggleLevel(level: number) {
		if (!levelsOpen.includes(level)) {
			levelsOpen.push(level);
		} else {
			levelsOpen = levelsOpen.filter((i) => i !== level);
			magiasOpen = magiasOpen.filter((magia) => globalFicha.ficha.magias[magia].nivel !== level);
			console.log(magiasOpen);
		}
	}

	// TODO: unir pmsPreparado no handleUsoMagia
	let pmsPreparados = $derived.by(() => {
		if (!globalFicha.ficha.prepararMagias) {
			return 0;
		}

		return globalFicha.ficha.magias.reduce((acc, magia) => {
			const pm = magia.nivel * magia.usos;

			return acc + pm;
		}, 0);
	});

	let magiasOpen = $state([]);
	function toggleMagia(index: number) {
		if (!magiasOpen.includes(index)) {
			magiasOpen.push(index);
		} else {
			magiasOpen = magiasOpen.filter((i) => i !== index);
		}
	}

	function handleUsoMagia(magiaIndex: number, usos: number) {
		const pmGasto = usos * globalFicha.ficha.magias[magiaIndex].nivel;

		const totalPmGasto = globalFicha.ficha.magias.reduce((acc, magia, i) => {
			if (i === magiaIndex) {
				return acc;
			}

			const pm = magia.nivel * magia.usos;

			return acc + pm;
		}, 0);

		if (totalPmGasto + pmGasto <= globalFicha.ficha.pm.total) {
			globalFicha.ficha.magias[magiaIndex].usos = usos;
		}
	}

	function removeMagia(magiaIndex: number) {
		globalFicha.ficha.magias.splice(magiaIndex, 1);
		magiasOpen = magiasOpen
			.filter((i) => i !== magiaIndex)
			.map((i) => (i > magiaIndex ? i - 1 : i));
	}

	$effect(() => {
		if (!globalFicha.ficha.prepararMagias) {
			for (const magia of globalFicha.ficha.magias) {
				magia.usos = 0;
			}
		}
	});
</script>

<fieldset
	class="flex w-full flex-col flex-wrap justify-center gap-4 rounded-md border-2 border-base-300 bg-base-100 p-6"
>
	<legend class="font-bold">Magias</legend>
	<fieldset class="flex flex-row rounded-md border border-base-300 p-4">
		<legend class="font-bold">PM</legend>
		<div class="flex flex-col gap-4">
			<div class="flex flex-row">
				{#each Object.keys(globalFicha.ficha.pm) as k (k)}
					<label class="floating-label m-2 flex flex-col">
						<span class="text-lg">{getLabel(k)}</span>
						<input type="number" class="input" bind:value={globalFicha.ficha.pm[k]} />
					</label>
				{/each}
				{#if globalFicha.ficha.prepararMagias}
					<label class="floating-label m-2 flex flex-col">
						<span class="text-lg">Preparados</span>
						<input type="number" class="input" value={pmsPreparados} readonly />
					</label>
				{/if}
			</div>
			<div class="flex flex-row items-center gap-2">
				<input type="checkbox" class="checkbox" bind:checked={globalFicha.ficha.prepararMagias} />
				<span>Magias preparadas</span>
			</div>
		</div>
	</fieldset>
	{#each levels as level}
		<div class="mt-4 flex justify-between border-b-2 text-lg font-bold">
			<span>Nível {level}</span>
			<button onclick={() => toggleLevel(level)}>
				{#if levelsOpen.includes(level)}
					<Icon src={ChevronUp} size="20" />
				{:else}
					<Icon src={ChevronDown} size="20" />
				{/if}
			</button>
		</div>
		{#each globalFicha.ficha.magias as magia, i (i)}
			{#if magia.nivel === level && levelsOpen.includes(level)}
				<div
					class="flex w-full flex-col gap-2 rounded-md border-2 border-base-300 p-4"
					transition:fade={{ duration: 200 }}
				>
					<div class="flex w-full flex-row items-center justify-between gap-4 text-lg">
						<div class="flex max-w-2/3 flex-row items-center gap-4">
							<button onclick={() => toggleMagia(i)}>
								{#if magiasOpen.includes(i)}
									<Icon src={ChevronUp} size="20" />
								{:else}
									<Icon src={ChevronDown} size="20" />
								{/if}
							</button>
							<h2 class="font-bold">{globalFicha.ficha.magias[i].nome}</h2>
							{#if magia.requerAtivacao ?? false}
								<input
									type="checkbox"
									class="checkbox checkbox-sm checkbox-success"
									bind:checked={globalFicha.ficha.magias[i].ativo}
								/>
							{/if}
							{#if globalFicha.ficha.prepararMagias && !magiasOpen.includes(i) && globalFicha.ficha.magias[i].nivel > 0}
								<input
									type="number"
									class="input w-16 rounded-full {globalFicha.ficha.magias[i].usos > 0
										? 'border-2 border-green-800'
										: ''}"
									bind:value={() => globalFicha.ficha.magias[i].usos, (v) => handleUsoMagia(i, v)}
								/>
							{/if}
						</div>
						<div class="flex flex-row flex-nowrap gap-2">
							<button
								class="btn btn-circle btn-sm"
								onclick={() =>
									(document.getElementById('magia_modal_' + i) as HTMLDialogElement).showModal()}
							>
								<Icon src={PencilSquare} size="20" />
							</button>
							<button
								class="btn btn-circle btn-sm"
								onclick={() =>
									(
										document.getElementById('confirm_delete_magia_' + i) as HTMLDialogElement
									).showModal()}><Icon src={Trash} size="20" /></button
							>
						</div>
					</div>
					{#if magiasOpen.includes(i)}
						<div transition:slide class="flex flex-col">
							{#if globalFicha.ficha.prepararMagias && globalFicha.ficha.magias[i].nivel > 0}
								<label class="floating-label m-2 flex flex-col">
									<span class="text-lg">Usos</span>
									<input
										type="number"
										class="input"
										bind:value={() => globalFicha.ficha.magias[i].usos, (v) => handleUsoMagia(i, v)}
									/>
								</label>
							{/if}
							<div class="flex w-full flex-col rounded-md border border-base-300 bg-base-200 p-4">
								{#each ['nivel', 'tipo', 'alcance', 'duracao', 'testeRes'] as info}
									{#if magia[info]}
										<div class="flex flex-row items-center justify-between">
											<span class="font-bold">{getLabel(info)}:</span>
											<span>{globalFicha.ficha.magias[i][info]}</span>
										</div>
									{/if}
								{/each}
							</div>
							<div class="flex flex-row items-center"></div>
							<p class="text-md rounded-md p-2 whitespace-pre-line">
								{globalFicha.ficha.magias[i].descr}
							</p>
							<div class="flex flex-col gap-2">
								{#each globalFicha.ficha.magias[i].modificadores as mod, j}
									<div class="flex flex-row items-center gap-2 font-bold">
										<span
											class="h-6 w-6 rounded-md {mod.valor > 0
												? 'bg-green-800'
												: 'bg-red-800'} px-1 text-center text-sm text-white"
										>
											{mod.valor > 0 ? '+' : '-'}{Math.abs(mod.valor)}
										</span>
										<span>
											{getLabel(mod.tipo)}
										</span>
									</div>
								{/each}
							</div>
						</div>
					{/if}
					<ModalMagia magia={{ ...magia }} magiaIndex={i} />
					<ModalConfirm
						id={'confirm_delete_magia_' + i}
						prompt="Remover magia {magia.nome}?"
						confirm={() => removeMagia(i)}
					/>
				</div>
			{/if}
		{/each}
	{/each}
	<button
		class="btn ml-auto w-32 rounded-md"
		onclick={() => (document.getElementById('magia_modal_novo') as HTMLDialogElement).showModal()}
		>Nova Magia</button
	>
	<ModalMagia />
</fieldset>
