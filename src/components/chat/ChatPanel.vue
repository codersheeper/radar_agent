<script setup lang="ts">
import { h } from 'vue'
import { CopilotChat, useRenderTool } from '@copilotkit/vue/v2'
import { z } from 'zod'
import ChartCard from '@/components/artifact/ChartCard.vue'
import TableCard from '@/components/artifact/TableCard.vue'

useRenderTool({
  name: 'create_table',
  parameters: z.object({
    data_ref: z.string(),
    title: z.string(),
  }),
  render: (props: {
    status: 'inProgress' | 'executing' | 'complete'
    result?: string
  }) => h(TableCard, { status: props.status, result: props.result }),
})

useRenderTool({
  name: 'create_chart',
  parameters: z.object({
    data_ref: z.string(),
    title: z.string(),
    chart_type: z.enum(['line', 'bar', 'pie']),
  }),
  render: (props: {
    status: 'inProgress' | 'executing' | 'complete'
    result?: string
  }) => h(ChartCard, { status: props.status, result: props.result }),
})
</script>

<template>
  <CopilotChat class="chat" />
</template>

<style scoped>
.chat {
  flex: 1;
  min-height: 0;
}
</style>
