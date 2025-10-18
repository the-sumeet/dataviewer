<script lang="ts">
	import { onDestroy, onMount } from 'svelte';
	import { browser } from '$app/environment';
	import { Input } from '$lib/components/ui/input/index.js';
	import * as duckdb from '@duckdb/duckdb-wasm';
	import 'datatables.net-dt/css/dataTables.dataTables.css';
	import type { Table } from 'apache-arrow';

	type CellValue = string | number | boolean | null;
	type Row = Record<string, CellValue>;

	let tableRef: HTMLTableElement | null = null;
	let dataTableCtor: any = null;
let dataTable: any = null;

let duckDb: duckdb.AsyncDuckDB | null = null;
let connection: duckdb.AsyncDuckDBConnection | null = null;
let registeredFile: string | null = null;
let inputFilePath = $state('');
let rows = $state<Row[]>([]);
let status = $state<'idle' | 'loading' | 'ready' | 'error'>('idle');
let error = $state<string | null>(null);
let selectedFiles = $state<FileList | undefined>(undefined);
let columns = $state<string[]>([]);

const coerceValue = (value: unknown): CellValue => {
		if (value === null || value === undefined) return null;
		if (typeof value === 'bigint') return value.toString();
		if (typeof value === 'number' || typeof value === 'boolean' || typeof value === 'string') {
			return value;
		}

		return JSON.stringify(value);
	};

	const extractRows = (result: Table): Row[] =>
		result
			.toArray()
			.map((record: { toJSON: () => Record<string, unknown> }) =>
				Object.fromEntries(
					Object.entries(record.toJSON()).map(([key, value]) => [key, coerceValue(value)])
				)
			);

	const rebuildDataTable = () => {
		if (!browser || !tableRef || !dataTableCtor) return;

		const table = tableRef as HTMLTableElement;

		if (dataTable) {
			dataTable.destroy();
			dataTable = null;
		}

		if (!columns.length) {
			table.replaceChildren();
			return;
		}

		table.replaceChildren();
		const thead = table.createTHead();
		const headerRow = thead.insertRow();

		for (const column of columns) {
			const th = document.createElement('th');
			th.textContent = column;
			headerRow.appendChild(th);
		}

		table.createTBody();

		dataTable = new dataTableCtor(table, {
			data: rows,
			columns: columns.map((name) => ({ data: name, title: name })),
			pageLength: 25,
			destroy: true
		});
	};

	$effect(() => {
		rows;
		columns;
		tableRef;
		dataTableCtor;
		if (!browser || !dataTableCtor || !tableRef) return;
		rebuildDataTable();
	});

	const loadCsv = async (path: string) => {
		if (!duckDb || !connection || !path) return;

		status = 'loading';
		error = null;

		const virtualName = `input-${crypto.randomUUID()}.csv`;

		try {
			if (registeredFile) {
				await duckDb.dropFile(registeredFile).catch(() => {});
				registeredFile = null;
			}

			await duckDb.registerFileURL(virtualName, path, duckdb.DuckDBDataProtocol.HTTP, false);

			const result = await connection.query(`SELECT * FROM read_csv_auto('${virtualName}')`);
			rows = extractRows(result);
			columns = rows.length ? Object.keys(rows[0]) : [];
			status = 'ready';
			registeredFile = virtualName;
		} catch (cause) {
			error = cause instanceof Error ? cause.message : String(cause);
			status = 'error';
		}
	};

	$effect(() => {
		if (!inputFilePath || !duckDb || !connection) return;
		void loadCsv(inputFilePath);
	});

	$effect(() => {
	const file = selectedFiles?.[0] ?? null;
	if (!file || !duckDb || !connection) return;
	void processFile(file);
	selectedFiles = undefined;
	});

	const processFile = async (file: File) => {
		if (!duckDb || !connection) return;

		status = 'loading';
		error = null;

		const virtualName = `input-${crypto.randomUUID()}.csv`;

		try {
			if (registeredFile) {
				await duckDb.dropFile(registeredFile).catch(() => {});
				registeredFile = null;
			}

			await duckDb.registerFileHandle(
				virtualName,
				file,
				duckdb.DuckDBDataProtocol.BROWSER_FILEREADER,
				true
			);

			const result = await connection.query(`SELECT * FROM read_csv_auto('${virtualName}')`);
			rows = extractRows(result);
			columns = rows.length ? Object.keys(rows[0]) : [];
			status = 'ready';
			registeredFile = virtualName;
		} catch (cause) {
			error = cause instanceof Error ? cause.message : String(cause);
			status = 'error';
		}
	};

	onMount(async () => {
		if (!browser) return;

		try {
			const [{ default: jq }, dataTablesModule] = await Promise.all([
				import('jquery'),
				import('datatables.net-dt')
			]);

			if (!(window as any).jQuery) {
				(window as any).$ = (window as any).jQuery = jq;
			}

			dataTableCtor = dataTablesModule.default ?? dataTablesModule;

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
			const worker = new Worker(bundle.mainWorker!, { type: 'module' });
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

	onDestroy(() => {
		if (dataTable) {
			dataTable.destroy();
			dataTable = null;
		}

		if (duckDb && registeredFile) {
			void duckDb.dropFile(registeredFile).catch(() => {});
		}

		if (connection) {
			void connection.close().catch(() => {});
		}
	});
</script>

<div class="flex h-full flex-col gap-4 p-3">
	<Input placeholder="CSV URL (e.g. /data/example.csv)" bind:value={inputFilePath} />

	<Input
		type="file"
		accept=".csv,text/csv"
		bind:files={selectedFiles}
	/>

	{#if status === 'loading'}
		<p class="text-sm text-muted-foreground">Loading CSV…</p>
	{:else if status === 'error' && error}
		<p class="text-sm text-destructive">Failed to load CSV: {error}</p>
	{/if}

	<div class:hidden={status !== 'ready'} class="overflow-hidden rounded-md border">
		<table bind:this={tableRef} class="display w-full text-sm"></table>
	</div>

	{#if status === 'ready' && columns.length === 0}
		<p class="text-sm text-muted-foreground">No rows returned from this CSV.</p>
	{/if}
</div>
