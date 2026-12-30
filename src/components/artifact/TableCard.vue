<script setup lang="ts">
import { computed } from 'vue'
import { parseResult } from '@/utils/parseResult'

type TableArtifact = {
  type: 'table'
  title: string
  columns: string[]
  rows: Array<Array<string | number | boolean | null>>
}

const props = defineProps<{
  status: 'inProgress' | 'executing' | 'complete'
  result?: string
}>()

const table = computed(() => parseResult<TableArtifact>(props.result))
</script>

<template>
  <section class="card">
    <p v-if="status !== 'complete'" class="pending">正在生成表格…</p>
    <template v-else-if="table">
      <h3>{{ table.title }}</h3>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th v-for="column in table.columns" :key="column">{{ column }}</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="table.rows.length === 0">
              <td :colspan="table.columns.length">暂无数据</td>
            </tr>
            <tr v-for="(row, rowIndex) in table.rows" :key="rowIndex">
              <td v-for="(cell, cellIndex) in row" :key="cellIndex">{{ cell }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </template>
    <p v-else class="pending">表格数据无法显示</p>
  </section>
</template>

<style scoped>
.card {
  margin: 8px 0 4px;
  border: 1px solid #e4e9f1;
  border-radius: 12px;
  background: #f8fafc;
  overflow: hidden;
}

h3 {
  margin: 0;
  padding: 12px 14px 8px;
  font-size: 14px;
  font-weight: 650;
  color: #172033;
}

.table-wrap {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 13px;
}

th,
td {
  padding: 8px 12px;
  text-align: left;
  white-space: nowrap;
  border-top: 1px solid #e4e9f1;
}

th {
  color: #536176;
  font-weight: 650;
  background: #eef3fa;
}

td {
  color: #172033;
  background: white;
}

.pending {
  margin: 0;
  padding: 14px;
  color: #536176;
  font-size: 13px;
}
</style>
