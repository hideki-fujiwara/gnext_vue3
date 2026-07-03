<script setup>
import { ref } from 'vue'
import {
  useVueTable,
  getCoreRowModel,
  getSortedRowModel,
  FlexRender,
  createColumnHelper,
} from '@tanstack/vue-table'
import Papa from 'papaparse'
import { toast } from 'vue-sonner'

// ─── サンプルデータ（1000件生成）────────────────────────────
const lastNames  = ['山田','佐藤','鈴木','田中','伊藤','渡辺','高橋','小林','加藤','吉田','中村','松本','井上','木村','林','清水','山口','森','斎藤','池田']
const firstNames = ['太郎','花子','一郎','美咲','健太','直子','翔','由美','拓也','さくら','勇気','あかり','大輝','麻衣','隼人','葵','修平','ひかり','龍也','奈々']
const departments = ['開発部','営業部','総務部','人事部','経理部','マーケティング部','法務部','情報システム部']

function generateData(count) {
  return Array.from({ length: count }, (_, i) => {
    const last  = lastNames[i % lastNames.length]
    const first = firstNames[(i * 3 + Math.floor(i / lastNames.length)) % firstNames.length]
    return {
      id:         i + 1,
      name:       `${last} ${first}`,
      email:      `user${i + 1}@example.com`,
      age:        20 + (i * 7 % 41),
      department: departments[i % departments.length],
    }
  })
}

const data = ref(generateData(1000))

// ─── 列定義 ───────────────────────────────────────────────
const columnHelper = createColumnHelper()
const columns = [
  columnHelper.accessor('id',         { header: 'ID',           size: 60,  minSize: 40 }),
  columnHelper.accessor('name',       { header: '氏名',         size: 150, minSize: 80 }),
  columnHelper.accessor('email',      { header: 'メールアドレス', size: 220, minSize: 120 }),
  columnHelper.accessor('age',        { header: '年齢',         size: 80,  minSize: 60 }),
  columnHelper.accessor('department', { header: '部署',         size: 120, minSize: 80 }),
]

// ─── 列順序・ソート状態 ────────────────────────────────────
const columnOrder = ref(columns.map((c) => c.accessorKey))
const sorting = ref([])

// ─── TanStack Table ───────────────────────────────────────
const table = useVueTable({
  get data() { return data.value },
  columns,
  getCoreRowModel: getCoreRowModel(),
  getSortedRowModel: getSortedRowModel(),
  enableColumnResizing: true,
  columnResizeMode: 'onChange',
  state: {
    get columnOrder() { return columnOrder.value },
    get sorting()     { return sorting.value },
  },
  onColumnOrderChange: (updater) => {
    columnOrder.value = typeof updater === 'function' ? updater(columnOrder.value) : updater
  },
  onSortingChange: (updater) => {
    sorting.value = typeof updater === 'function' ? updater(sorting.value) : updater
  },
})

// ─── ネイティブ HTML5 DnD（列並び替え）────────────────────
const draggingColumnId = ref(null)
const dragOverColumnId = ref(null)

function onDragStart(columnId) {
  draggingColumnId.value = columnId
}

function onDragOver(e, columnId) {
  e.preventDefault()
  dragOverColumnId.value = columnId
}

function onDrop(columnId) {
  if (draggingColumnId.value && draggingColumnId.value !== columnId) {
    const newOrder = [...columnOrder.value]
    const from = newOrder.indexOf(draggingColumnId.value)
    const to   = newOrder.indexOf(columnId)
    newOrder.splice(from, 1)
    newOrder.splice(to, 0, draggingColumnId.value)
    columnOrder.value = newOrder
  }
  draggingColumnId.value = null
  dragOverColumnId.value = null
}

function onDragEnd() {
  draggingColumnId.value = null
  dragOverColumnId.value = null
}

// ─── CSV インポート（step + pause/resume）────────────────
const BATCH_SIZE = 100
const isImporting = ref(false)
const importProgress = ref({ loaded: 0, errors: [] })
const fileInputRef = ref(null)

// バリデーション（1バッチ分）
function validateBatch(rows, rowOffset) {
  const errors = []
  rows.forEach((row, i) => {
    const lineNo = rowOffset + i + 2  // ヘッダー行分 +2
    if (!row.name?.trim())
      errors.push(`行 ${lineNo}: 氏名が空です`)
    if (!row.email?.trim())
      errors.push(`行 ${lineNo}: メールアドレスが空です`)
    if (row.age !== undefined && row.age !== '' && isNaN(Number(row.age)))
      errors.push(`行 ${lineNo}: 年齢が数値ではありません（値: "${row.age}"）`)
  })
  return errors
}

function onFileChange(event) {
  const file = event.target.files?.[0]
  if (!file) return
  // ファイル選択をリセット（同じファイルを再選択できるよう）
  event.target.value = ''
  importCsv(file)
}

function importCsv(file) {
  isImporting.value = true
  importProgress.value = { loaded: 0, errors: [] }

  const allErrors = []
  const importedRows = []
  let batch = []
  let rowOffset = 0
  const toastId = toast.loading(`CSV 読み込み中... 0 件処理済み`)

  Papa.parse(file, {
    header: true,
    skipEmptyLines: true,
    step(result, parser) {
      batch.push(result.data)

      if (batch.length >= BATCH_SIZE) {
        parser.pause()

        const errors = validateBatch(batch, rowOffset)
        if (errors.length > 0) {
          allErrors.push(...errors)
        }
        importedRows.push(...batch)
        rowOffset += batch.length
        importProgress.value.loaded = rowOffset

        toast.loading(`CSV 読み込み中... ${rowOffset} 件処理済み`, { id: toastId })

        // 次のマイクロタスクで再開（UI 更新を挟む）
        setTimeout(() => parser.resume(), 0)
        batch = []
      }
    },
    complete() {
      // 端数バッチ処理
      if (batch.length > 0) {
        const errors = validateBatch(batch, rowOffset)
        if (errors.length > 0) allErrors.push(...errors)
        importedRows.push(...batch)
        rowOffset += batch.length
      }

      isImporting.value = false

      if (allErrors.length > 0) {
        toast.error(
          `CSV に ${allErrors.length} 件のエラーがあります`,
          { id: toastId, description: allErrors.slice(0, 5).join('\n') + (allErrors.length > 5 ? `\n他 ${allErrors.length - 5} 件...` : '') }
        )
        importProgress.value.errors = allErrors
      } else {
        // 正常完了 → テーブルデータを置き換え
        data.value = importedRows.map((row, i) => ({
          id:         Number(row.id) || i + 1,
          name:       row.name ?? '',
          email:      row.email ?? '',
          age:        Number(row.age) || 0,
          department: row.department ?? '',
        }))
        toast.success(`CSV 読み込み完了：${rowOffset} 件`, { id: toastId })
      }
    },
    error(err) {
      isImporting.value = false
      toast.error(`CSV 読み込みエラー: ${err.message}`, { id: toastId })
    },
  })
}
</script>

<template>
  <div class="p-4 text-gray-800">

    <!-- ツールバー -->
    <div class="flex items-center gap-3 mb-3">
      <p class="text-sm text-gray-500 flex-1">
        ⠿ をドラッグ → 列の並び替え　／　列の右端をドラッグ → 幅の変更　／　ヘッダークリック → ソート
      </p>

      <!-- CSV インポートボタン -->
      <button
        class="px-3 py-1.5 text-sm font-medium rounded border border-gray-300 bg-white hover:bg-gray-50 disabled:opacity-50 disabled:cursor-not-allowed flex items-center gap-1.5 text-gray-700"
        :disabled="isImporting"
        @click="fileInputRef.click()"
      >
        <span v-if="isImporting">⏳ 読み込み中 {{ importProgress.loaded }} 件...</span>
        <span v-else>📂 CSV インポート</span>
      </button>
      <input
        ref="fileInputRef"
        type="file"
        accept=".csv"
        class="hidden"
        @change="onFileChange"
      />
    </div>

    <!-- エラー一覧（バリデーションエラーがある場合） -->
    <div
      v-if="importProgress.errors.length > 0"
      class="mb-3 p-3 bg-red-50 border border-red-200 rounded text-sm text-red-700 max-h-32 overflow-y-auto"
    >
      <p class="font-semibold mb-1">バリデーションエラー（{{ importProgress.errors.length }} 件）</p>
      <p v-for="(err, i) in importProgress.errors" :key="i">{{ err }}</p>
    </div>

    <!-- スクロール可能なグリッドコンテナ -->
    <div class="overflow-auto border border-gray-300 rounded" style="max-height: 500px;">
    <table class="border-collapse table-fixed text-sm w-full">
      <thead class="sticky top-0 z-10">
        <tr>
          <th
            v-for="header in table.getFlatHeaders()"
            :key="header.id"
            :style="{ width: header.getSize() + 'px' }"
            :class="[
              'relative border border-gray-300 px-2 py-2 text-left font-semibold whitespace-nowrap select-none transition-colors text-gray-800',
              dragOverColumnId === header.column.id && draggingColumnId !== header.column.id
                ? 'bg-blue-200'
                : 'bg-gray-100',
              draggingColumnId === header.column.id ? 'opacity-40' : '',
            ]"
            @dragover="onDragOver($event, header.column.id)"
            @drop="onDrop(header.column.id)"
            @dragend="onDragEnd"
          >
            <!-- 列並び替え専用ドラッグハンドル -->
            <span
              draggable="true"
              class="cursor-grab mr-1 text-gray-400 hover:text-gray-600 text-base"
              @dragstart.stop="onDragStart(header.column.id)"
            >⠿</span>

            <!-- ヘッダーテキスト（クリックでソート） -->
            <span
              class="cursor-pointer hover:text-blue-600"
              @click="header.column.getToggleSortingHandler()?.($event)"
            >
              <FlexRender :render="header.column.columnDef.header" :props="header.getContext()" />
              <span v-if="header.column.getIsSorted() === 'asc'"  class="ml-1 text-blue-600">▲</span>
              <span v-else-if="header.column.getIsSorted() === 'desc'" class="ml-1 text-blue-600">▼</span>
            </span>

            <!-- 列幅リサイズハンドル -->
            <div
              :class="[
                'absolute right-0 top-0 h-full w-1.5 cursor-col-resize',
                header.column.getIsResizing() ? 'bg-blue-500' : 'bg-transparent hover:bg-gray-400',
              ]"
              @mousedown.stop="header.getResizeHandler()($event)"
              @touchstart.stop="header.getResizeHandler()($event)"
              style="touch-action: none"
            />
          </th>
        </tr>
      </thead>
      <tbody>
        <tr
          v-for="row in table.getRowModel().rows"
          :key="row.id"
          class="even:bg-gray-50 hover:bg-blue-50 transition-colors bg-white"
        >
          <td
            v-for="cell in row.getVisibleCells()"
            :key="cell.id"
            :style="{ width: cell.column.getSize() + 'px' }"
            class="border border-gray-200 px-3 py-2 truncate text-gray-800 bg-white"
          >
            <FlexRender :render="cell.column.columnDef.cell" :props="cell.getContext()" />
          </td>
        </tr>
      </tbody>
    </table>
    </div><!-- スクロールコンテナ終わり -->
  </div>
</template>
