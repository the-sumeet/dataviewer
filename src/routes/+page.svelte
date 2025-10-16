<script lang="ts">
	import { onMount } from 'svelte';
	import * as duckdb from '@duckdb/duckdb-wasm';

	type Row = Record<string, unknown>;

	let status = 'Preparing DuckDB...';
	let error: string | null = null;
	let rows: Row[] = [];

	onMount(async () => {
		try {
			// Point the bundler to the static assets we ship with the app.
			const MANUAL_BUNDLES: duckdb.DuckDBBundles = {
				mvp: {
					mainModule: '/duckdb-mvp.wasm',
					mainWorker: '/duckdb-browser-mvp.worker.js'
				},
				eh: {
					mainModule: '/duckdb-eh.wasm',
					mainWorker: '/duckdb-browser-eh.worker.js'
				}
			};

			status = 'Selecting bundle...';
			const bundle = await duckdb.selectBundle(MANUAL_BUNDLES);
			const worker = new Worker(bundle.mainWorker!, { type: bundle.workerType ?? 'module' });
			const logger = new duckdb.ConsoleLogger();
			const db = new duckdb.AsyncDuckDB(logger, worker);

			status = 'Instantiating database...';
			await db.instantiate(bundle.mainModule, bundle.pthreadWorker);

			status = 'Running sample query...';
			const connection = await db.connect();
			try {
				const result = await connection.query<{ value: number }>(
					'SELECT range as value FROM generate_series(0, 4) AS t(range)'
				);

				rows = result.toArray().map((row) => row.toJSON());
				status = 'Query complete.';
			} finally {
				await connection.close();
			}
		} catch (cause) {
			error = cause instanceof Error ? cause.message : String(cause);
			status = 'DuckDB failed to start.';
		}
	});
</script>

<main class="wrapper">
	<h1>DuckDB WASM Data Viewer</h1>
	<p>{status}</p>

	{#if error}
		<p class="error">Error: {error}</p>
	{:else if rows.length}
		<table>
			<thead>
				<tr>
					{#each Object.keys(rows[0]) as column}
						<th>{column}</th>
					{/each}
				</tr>
			</thead>
			<tbody>
				{#each rows as row, i}
					<tr>
						{#each Object.values(row) as value}
							<td>{value as number}</td>
						{/each}
					</tr>
				{/each}
			</tbody>
		</table>
	{/if}
</main>

<style>
	.wrapper {
		display: flex;
		flex-direction: column;
		gap: 1rem;
		max-width: 640px;
		margin: 4rem auto;
		padding: 0 1rem;
	}

	h1 {
		margin: 0;
		font-size: 1.75rem;
	}

	table {
		border-collapse: collapse;
		min-width: 240px;
	}

	th,
	td {
		border: 1px solid #d0d7de;
		padding: 0.5rem 0.75rem;
		text-align: center;
	}

	.error {
		color: #d92d20;
		font-weight: 600;
	}
</style>
