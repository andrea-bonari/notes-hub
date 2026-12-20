<script lang="ts">
	import { Accordion, AccordionItem, Badge, Modal } from 'flowbite-svelte';
	import {
		ArrowUpRightFromSquareOutline,
		BookOpenOutline,
		CloseOutline,
		QuestionCircleSolid,
		SearchOutline
	} from 'flowbite-svelte-icons';
	import favicon from '$lib/assets/favicon.svg';
	import { parseCourses } from '$lib';

	let helpModal = $state(false);
	let searchQuery = $state('');
	let searchInput: HTMLInputElement | undefined = $state();

	const groups = parseCourses();
	const allCourses = groups.flatMap((group) => group.courses);
	const totalCredits = allCourses.reduce((sum, course) => sum + course.credits + (course.projectcredits ?? 0), 0);

	const normalizedQuery = $derived(searchQuery.trim().toLowerCase());

	const filteredCourses = $derived.by(() => {
		const tokens = normalizedQuery.split(/\s+/).filter(Boolean);
		if (tokens.length === 0) return groups;

		return groups
			.map((group) => ({
				...group,
				courses: group.courses.filter((course) => {
					const haystack = [
						course.name,
						course.description,
						...course.code.map((tag) => tag.code),
						`anno ${course.year}`,
						`${course.credits} cfu ${course.projectcredits ? `(${course.projectcredits} cfu)` : ''}`,
						course.isEnglish ? 'inglese english' : 'italiano'
					]
						.join(' ')
						.toLowerCase();

					return tokens.every((token) => haystack.includes(token));
				})
			}))
			.filter((group) => group.courses.length > 0);
	});

	const resultCount = $derived(
		filteredCourses.reduce((total, group) => total + group.courses.length, 0)
	);

	function clearSearch() {
		searchQuery = '';
		searchInput?.focus();
	}

	function handleWindowKeydown(event: KeyboardEvent) {
		const target = event.target as HTMLElement | null;
		const isTyping =
			target &&
			(target.tagName === 'INPUT' ||
				target.tagName === 'TEXTAREA' ||
				target.tagName === 'SELECT' ||
				target.isContentEditable);

		if (
			event.key === '/' &&
			!isTyping &&
			!helpModal &&
			!event.metaKey &&
			!event.ctrlKey &&
			!event.altKey
		) {
			event.preventDefault();
			searchInput?.focus();
		}
	}

	function handleSearchKeydown(event: KeyboardEvent) {
		if (event.key === 'Escape' && searchQuery) {
			event.preventDefault();
			searchQuery = '';
		}
	}
</script>

<svelte:window onkeydown={handleWindowKeydown} />

<div class="w-full max-w-5xl">
	<Modal
		title="Che cos'è questo sito?"
		form
		bind:open={helpModal}
		class="w-[calc(100vw-1.5rem)] max-w-none rounded-[0.9rem] border border-gray-700 bg-gray-800 text-gray-200 outline-none sm:w-auto sm:max-w-lg sm:rounded-2xl"
		classes={{
			header:
				'flex items-center justify-between border-b border-gray-700 px-4 py-[0.9rem] sm:px-5 sm:py-4 [&_h3]:text-[1.05rem] [&_h3]:font-semibold [&_h3]:text-white',
			body: 'max-h-[calc(100dvh-8rem)] overflow-y-auto p-4 sm:max-h-[75vh] sm:p-5',
			close:
				'ml-0 inline-flex h-10 w-10 flex-none items-center justify-center p-0 text-gray-400 hover:text-white sm:h-auto sm:w-auto sm:p-2'
		}}
	>
		<div
			class="flex flex-col gap-4 text-sm leading-[1.65] text-gray-300 sm:text-[15px] [&_p]:m-0 [&_p+p]:mt-[0.7rem]"
		>
			<section>
				<p>
					Questo sito è un archivio pubblico che raccoglie gli appunti dei miei corsi universitari.
					L'obiettivo è organizzare e rendere facilmente accessibili le informazioni raccolte
					durante il mio percorso di studi, condividendole con altri studenti.
				</p>
				<p>
					Credo che la conoscenza debba essere accessibile a tutti e spero che questo progetto possa
					essere una risorsa utile per chiunque stia affrontando gli stessi corsi. Se trovi
					interessanti questi materiali, condividili con i tuoi amici e compagni di corso!
				</p>
			</section>

			<hr class="m-0 w-full border-gray-600/60" />

			<section>
				<h4 class="mb-2 text-[0.7rem] font-semibold tracking-[0.09em] text-primary-500 uppercase">
					Segnalazioni e contributi
				</h4>
				<p>
					Gli appunti sono stati realizzati principalmente per uso personale e potrebbero contenere
					errori, imprecisioni o informazioni mancanti. Se noti qualcosa da correggere o integrare,
					puoi aprire una issue su
					<a
						href="https://github.com/andrea-bonari/notes-hub"
						target="_blank"
						rel="noopener noreferrer"
						class="text-sky-400 underline underline-offset-2 hover:text-primary-500"
						>questo repository GitHub</a
					>.
				</p>
				<p>
					In alternativa, puoi contribuire direttamente effettuando un fork del repository del corso
					(li trovi
					<a
						href="https://github.com/orgs/andrea-bonari/repositories"
						target="_blank"
						rel="noopener noreferrer"
						class="text-sky-400 underline underline-offset-2 hover:text-primary-500">qui</a
					>), aggiungendo i tuoi appunti e aprendo una pull request. Ogni contributo sarà esaminato
					e, se ritenuto idoneo, integrato nel progetto.
				</p>
			</section>

			<hr class="m-0 w-full border-gray-600/60" />

			<section>
				<h4 class="mb-2 text-[0.7rem] font-semibold tracking-[0.09em] text-primary-500 uppercase">
					In sviluppo
				</h4>
				<p>
					Sto lavorando a una mappa completa del percorso di studi in Ingegneria Informatica, che
					raccolga tutti i corsi e le materie correlate, collegandoli ai rispettivi appunti e alle
					risorse disponibili.
				</p>
				<p>
					Il progetto è ancora in fase di sviluppo, ma l'obiettivo è creare un punto di riferimento
					che permetta di esplorare facilmente l'intero percorso universitario.
				</p>
			</section>
		</div>
	</Modal>

	<header class="mb-8 flex flex-col items-center text-center">
		<img
			src={favicon}
			alt=""
			class="mb-4 h-12 w-12 drop-shadow-[0_10px_26px_rgba(254,121,93,0.3)]"
		/>
		<div class="flex items-center gap-2.5">
			<h1 class="text-3xl font-bold tracking-tight text-white sm:text-4xl">Benvenuto su Notes</h1>
			<button
				type="button"
				class="-m-2.5 inline-flex items-center justify-center rounded-full p-2.5 text-gray-400 transition-[color,transform] duration-150 ease-in-out hover:scale-[1.06] hover:text-primary-500 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary-500"
				onclick={() => (helpModal = true)}
				aria-label="Che cos'è questo sito?"
			>
				<QuestionCircleSolid class="h-5 w-5" />
			</button>
		</div>
		<p class="mt-3 max-w-md text-sm leading-relaxed text-gray-400 sm:text-[15px]">
			Gli appunti dei miei corsi universitari, raccolti in un unico posto.
		</p>
	</header>

	<div class="group/search relative mb-4 flex items-center">
		<span
			class="pointer-events-none absolute left-[1.1rem] flex text-gray-400 transition-colors duration-150 group-focus-within/search:text-primary-500"
			aria-hidden="true"
		>
			<SearchOutline class="h-5 w-5" />
		</span>
		<label for="course-search" class="sr-only">Cerca corso</label>
		<input
			id="course-search"
			bind:this={searchInput}
			bind:value={searchQuery}
			onkeydown={handleSearchKeydown}
			type="search"
			placeholder="Cerca corso..."
			autocomplete="off"
			spellcheck="false"
			class="w-full rounded-3xl border border-gray-600/65 bg-[rgba(55,65,81,0.55)] py-[0.85rem] pr-13 pl-12 text-base text-white transition-[border-color,background-color,box-shadow] duration-150 placeholder:text-gray-400 focus:border-[rgba(254,121,93,0.7)] focus:bg-[rgba(55,65,81,0.75)] focus:ring-[3px] focus:ring-[rgba(254,121,93,0.12)] focus:outline-none"
		/>
		{#if searchQuery}
			<button
				type="button"
				class="absolute right-[0.65rem] inline-flex items-center justify-center rounded-lg p-[0.55rem] text-gray-400 transition-[color,background-color] duration-150 hover:bg-gray-600/45 hover:text-white focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary-500 max-sm:min-h-9 max-sm:min-w-9"
				onclick={clearSearch}
				aria-label="Cancella ricerca"
			>
				<CloseOutline class="h-4 w-4" />
			</button>
		{/if}
	</div>

	<div class="mb-3 flex min-h-5 items-center justify-between gap-3 px-1.5 text-xs text-gray-500">
		{#if normalizedQuery}
			<p aria-live="polite">
				{resultCount}
				{resultCount === 1 ? 'corso trovato' : 'corsi trovati'} per
				<span class="text-gray-300">“{searchQuery.trim()}”</span>
			</p>
		{:else}
			<p aria-live="polite">{allCourses.length} corsi · {totalCredits} CFU</p>
			<p class="hidden sm:block">Seleziona un corso per vedere il programma</p>
		{/if}
	</div>

	{#if filteredCourses.length > 0}
		<div
			class="overflow-hidden rounded-2xl border border-gray-700/70 bg-gray-800/35 shadow-[0_18px_45px_rgba(0,0,0,0.18)]"
		>
			<Accordion flush multiple>
				{#each filteredCourses as course (course.name)}
					{@const credits = course.courses.reduce(
						(sum, item) => sum + item.credits + (item.projectcredits || 0),
						0
					)}
					<AccordionItem
						open
						classes={{
							button:
								'flex w-full items-center justify-between gap-3 border-b border-gray-700/70 bg-[rgba(31,41,55,0.65)] px-[1.1rem] py-[0.95rem] text-left font-semibold text-gray-100 transition-colors duration-150 hover:bg-[rgba(55,65,81,0.55)] max-sm:px-[0.9rem] [&>svg]:shrink-0',
							content: 'border-b border-gray-700/60 p-0 last:border-b-0'
						}}
					>
						{#snippet header()}
							<span class="flex min-w-0 flex-1 items-center justify-between gap-3">
								<span class="flex min-w-0 items-center gap-[0.6rem]">
									<span
										class="inline-flex h-7 w-7 flex-none items-center justify-center rounded-lg bg-[rgba(254,121,93,0.12)] text-primary-500"
									>
										<BookOpenOutline class="h-4.5 w-4.5" />
									</span>
									<span class="min-w-0 font-semibold wrap-anywhere">{course.name}</span>
								</span>
								<span class="flex-none text-xs font-normal whitespace-nowrap text-gray-400">
									{course.courses.length}
									{course.courses.length === 1 ? 'corso' : 'corsi'}<span class="hidden sm:inline">
										· {credits} CFU</span
									>
								</span>
							</span>
						{/snippet}

						<Accordion flush multiple>
							{#each course.courses as it (it.name)}
								<AccordionItem
									classes={{
										button:
											'flex w-full items-center justify-between gap-2 border-b border-gray-700/45 bg-transparent px-[1.1rem] py-[0.7rem] text-left font-medium text-gray-300 transition-colors duration-150 hover:bg-[rgba(55,65,81,0.35)] max-sm:px-[0.9rem] max-sm:py-[0.65rem] [&>svg]:shrink-0',
										content: 'border-b border-gray-700/45 p-0'
									}}
								>
									{#snippet header()}
										<span
											class="flex min-w-0 flex-1 flex-wrap gap-x-3 gap-y-[0.55rem] justify-end"
										>
											<span class="flex min-w-0 flex-[1_1_160px] items-center gap-[0.65rem]">
												<img
													src={it.flag}
													alt={it.isEnglish ? 'Corso in inglese' : 'Corso in italiano'}
													class="h-[1.35rem] w-[1.35rem] flex-none rounded-full object-cover shadow-[0_0_0_1px_rgba(255,255,255,0.08)]"
												/>
												<span class="min-w-0 font-medium wrap-anywhere text-gray-100"
													>{it.name}</span
												>
												<span class="hidden flex-wrap items-center gap-2 sm:flex">
													{#each it.code as tag (tag.code)}
														<Badge rounded color={tag.color} class="text-[0.65rem]"
															>{tag.code}</Badge
														>
													{/each}
													{#if it.isWIP}
														<Badge rounded color="yellow" class="text-[0.65rem]"
															>In preparazione</Badge
														>
													{/if}
													{#if it.projecturl}
														<Badge rounded color="primary" class="text-[0.65rem]">Progetto</Badge>
													{/if}
												</span>
											</span>

											<span
												class="ml-auto flex max-w-full flex-none flex-wrap items-center gap-2 pl-3 max-sm:ml-0 max-sm:pl-0"
											>
												{#if it.isNotAvailable}
													<span
														class="inline-flex cursor-not-allowed items-center gap-[0.35rem] rounded-lg bg-gray-700 px-3 py-[0.35rem] text-[0.8rem] font-medium whitespace-nowrap text-gray-400 max-sm:min-h-9 max-sm:px-[0.85rem] max-sm:py-[0.45rem] max-sm:text-[0.82rem]"
														aria-disabled="true"
														>Apri<ArrowUpRightFromSquareOutline
															class="h-3.5 w-3.5 opacity-75"
														/></span
													>
												{:else}
													{#if it.url}
														<a
															href={it.url}
															target="_blank"
															rel="external noopener noreferrer"
															class="inline-flex items-center gap-[0.35rem] rounded-lg bg-sky-900 px-3 py-[0.35rem] text-[0.8rem] font-medium whitespace-nowrap text-white transition-[background-color,transform] duration-150 hover:bg-sky-800 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary-500 active:translate-y-px max-sm:min-h-9 max-sm:px-[0.85rem] max-sm:py-[0.45rem] max-sm:text-[0.82rem]"
															onclick={(event) => event.stopPropagation()}
														>
															<span>Apri</span>
															<ArrowUpRightFromSquareOutline class="h-3.5 w-3.5 opacity-75" />
														</a>
													{/if}
												{/if}

												{#if it.isProjectNotAvailable}
													<span
														class="inline-flex cursor-not-allowed items-center gap-[0.35rem] rounded-lg bg-gray-700 px-3 py-[0.35rem] text-[0.8rem] font-medium whitespace-nowrap text-gray-400 max-sm:min-h-9 max-sm:px-[0.85rem] max-sm:py-[0.45rem] max-sm:text-[0.82rem]"
														aria-disabled="true"
														>Apri progetto<ArrowUpRightFromSquareOutline
															class="h-3.5 w-3.5 opacity-75"
														/></span
													>
												{:else}
													{#if it.projecturl}
														<a
															href={it.projecturl}
															target="_blank"
															rel="external noopener noreferrer"
															class="inline-flex items-center gap-[0.35rem] rounded-lg bg-sky-900 px-3 py-[0.35rem] text-[0.8rem] font-medium whitespace-nowrap text-white transition-[background-color,transform] duration-150 hover:bg-sky-800 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary-500 active:translate-y-px max-sm:min-h-9 max-sm:px-[0.85rem] max-sm:py-[0.45rem] max-sm:text-[0.82rem]"
															onclick={(event) => event.stopPropagation()}
														>
															<span>Apri progetto</span>
															<ArrowUpRightFromSquareOutline class="h-3.5 w-3.5 opacity-75" />
														</a>
													{/if}
												{/if}
											</span>
										</span>
									{/snippet}

									<div class="px-[1.1rem] py-4 max-sm:px-[0.9rem] max-sm:pb-[0.9rem]">
										<div class="mb-3 flex flex-wrap items-center gap-2 sm:hidden">
											{#each it.code as tag (tag.code)}
												<Badge rounded color={tag.color} class="text-[0.65rem]">{tag.code}</Badge>
											{/each}
											{#if it.isWIP}
												<Badge rounded color="yellow" class="text-[0.65rem]">In preparazione</Badge>
											{/if}
											{#if it.projecturl}
												<Badge rounded color="primary" class="text-[0.65rem]">Progetto</Badge>
											{/if}
										</div>
										<p class="m-0 text-sm leading-[1.6] wrap-anywhere text-gray-400">
											{it.description}
										</p>
									</div>
								</AccordionItem>
							{/each}
						</Accordion>
					</AccordionItem>
				{/each}
			</Accordion>
		</div>
	{:else}
		<div
			class="flex flex-col items-center rounded-2xl border border-gray-700/70 bg-gray-800/35 px-5 py-12"
		>
			<span
				class="mb-[0.9rem] inline-flex h-12 w-12 items-center justify-center rounded-full bg-gray-700/45 text-gray-400"
				aria-hidden="true"
			>
				<SearchOutline class="h-6 w-6" />
			</span>
			<h2 class="text-lg font-semibold text-white">Nessun corso trovato</h2>
			<p class="mt-1.5 max-w-sm text-center text-sm leading-relaxed text-gray-400">
				Prova a cercare con un altro termine oppure azzera la ricerca per vedere tutti i corsi.
			</p>
			<button
				type="button"
				class="mt-4 rounded-[0.6rem] bg-sky-900 px-4 py-2 text-[0.85rem] font-medium text-white transition-colors hover:bg-sky-800 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary-500 max-sm:min-h-10 max-sm:px-[1.1rem] max-sm:py-[0.55rem]"
				onclick={clearSearch}>Azzera ricerca</button
			>
		</div>
	{/if}
</div>
