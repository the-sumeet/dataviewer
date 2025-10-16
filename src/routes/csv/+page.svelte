<script lang="ts">
	import { onMount } from 'svelte';
	import { Input } from '$lib/components/ui/input/index.js';
	import * as duckdb from '@duckdb/duckdb-wasm';

	type CellValue = string | number | boolean | null;
	type Row = Record<string, CellValue>;

	let duckDb: duckdb.AsyncDuckDB | null = null;
	let connection: duckdb.AsyncDuckDBConnection | null = null;
	let inputFilePath = $state('');
	let rows = $state<Row[]>([]);
	let status = $state<'idle' | 'loading' | 'ready' | 'error'>('idle');
	let error = $state<string | null>(null);

	const coerceValue = (value: unknown): CellValue => {
		if (value === null || value === undefined) return null;
		if (typeof value === 'bigint') return value.toString();
		if (typeof value === 'number' || typeof value === 'boolean' || typeof value === 'string') {
			return value;
		}

		return JSON.stringify(value);
	};

	const extractRows = (result: duckdb.DuckDBResult): Row[] =>
		result
			.toArray()
			.map((record) =>
				Object.fromEntries(
					Object.entries(record.toJSON() as Record<string, unknown>).map(([key, value]) => [
						key,
						coerceValue(value)
					])
				)
			);

	const stringifyRows = (value: Row[]): string => JSON.stringify(value, null, 2);

	const loadCsv = async (path: string) => {
		if (!duckDb || !connection || !path) return;

		status = 'loading';
		error = null;

		const virtualName = `input-${crypto.randomUUID()}.csv`;

		try {
			await duckDb.dropFile(virtualName).catch(() => {});

			await duckDb.registerFileURL(virtualName, path, duckdb.DuckDBDataProtocol.HTTP, false);

			const result = await connection.query(`SELECT * FROM read_csv_auto('${virtualName}')`);
			rows = extractRows(result);
			status = 'ready';
		} catch (cause) {
			error = cause instanceof Error ? cause.message : String(cause);
			status = 'error';
		}
	};

	$effect(() => {
		if (!inputFilePath || !duckDb || !connection) return;
		void loadCsv(inputFilePath);
	});

	onMount(async () => {
		try {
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

			const bundle = await duckdb.selectBundle(MANUAL_BUNDLES);
			const worker = new Worker(bundle.mainWorker!, { type: bundle.workerType ?? 'module' });
			const logger = new duckdb.ConsoleLogger();
			const db = new duckdb.AsyncDuckDB(logger, worker);

			await db.instantiate(bundle.mainModule, bundle.pthreadWorker);

			duckDb = db;
			connection = await db.connect();

			if (inputFilePath) {
				void loadCsv(inputFilePath);
			}
		} catch (cause) {
			error = cause instanceof Error ? cause.message : String(cause);
			status = 'error';
			console.error(cause);
		}
	});
</script>

<div class="flex h-full flex-col gap-4 p-3">
	<Input placeholder="CSV URL (e.g. /data/example.csv)" bind:value={inputFilePath} />

	<Input
		type="file"
		accept=".csv,text/csv"
		onchange={async (event) => {
			const file = event.currentTarget.files?.[0];
			if (!file || !duckDb || !connection) return;

			status = 'loading';
			error = null;

			const virtualName = `input-${crypto.randomUUID()}.csv`;

			try {
				await duckDb.dropFile(virtualName).catch(() => {});
				await duckDb.registerFileHandle(
					virtualName,
					file,
					duckdb.DuckDBDataProtocol.BROWSER_FILEREADER,
					true
				);

				const result = await connection.query(`SELECT * FROM read_csv_auto('${virtualName}')`);
				rows = extractRows(result);
				status = 'ready';
			} catch (cause) {
				error = cause instanceof Error ? cause.message : String(cause);
				status = 'error';
			}
		}}
	/>

	{#if status === 'loading'}
		<p class="text-sm text-muted-foreground">Loading CSV…</p>
	{:else if status === 'error' && error}
		<p class="text-sm text-destructive">Failed to load CSV: {error}</p>
	{:else if status === 'ready'}
		<pre class="max-h-64 overflow-auto rounded-md border bg-muted/30 p-3 text-sm">
        {stringifyRows(rows)}
		</pre>
	{/if}
</div>
