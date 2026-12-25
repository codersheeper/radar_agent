<script setup lang="ts">
import { CopilotChat, CopilotKitProvider } from "@copilotkit/vue/v2"
</script>

<template>
  <main class="page">
    <header class="header">
      <div class="brand-mark">R</div>
      <div><p class="eyebrow">RADAR ASSISTANT</p><h1>天气雷达助手</h1></div>
      <span class="status"><i></i> AI 已就绪</span>
    </header>
    <section class="chat-shell">
      <CopilotKitProvider runtime-url="/api/copilotkit">
        <CopilotChat />
      </CopilotKitProvider>
    </section>
    <footer>回答由 AI 生成，请结合实际业务数据判断。</footer>
  </main>
</template>

<style>
:root { font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; color: #172033; background: #f5f7fb; font-synthesis: none; text-rendering: optimizeLegibility; }
* { box-sizing: border-box; } body { margin: 0; min-width: 360px; min-height: 100vh; } .page { max-width: 1080px; min-height: 100vh; margin: auto; padding: 34px 28px 20px; display: flex; flex-direction: column; }
.header { display: flex; align-items: center; gap: 14px; padding: 0 4px 28px; } .brand-mark { width: 42px; height: 42px; border-radius: 13px; display: grid; place-items: center; color: white; font-weight: 800; background: linear-gradient(145deg,#1768e8,#42a5ff); box-shadow: 0 5px 14px #2879e933; } .eyebrow { margin: 0 0 3px; color: #5580b8; font-size: 10px; font-weight: 750; letter-spacing: .16em; } h1 { margin: 0; font-size: 18px; letter-spacing: -.02em; } .status { margin-left: auto; color: #536176; font-size: 12px; display: flex; align-items: center; gap: 8px; } .status i { width: 8px; height: 8px; border-radius: 99px; background: #35bd80; box-shadow: 0 0 0 4px #35bd801c; }
.chat-shell { flex: 1; min-height: 600px; display: flex; flex-direction: column; border: 1px solid #e4e9f1; border-radius: 18px; overflow: hidden; background: white; box-shadow: 0 12px 34px #1a31520a; } .intro { display: flex; align-items: center; gap: 12px; padding: 22px 26px; border-bottom: 1px solid #edf0f5; } .intro-icon { width: 38px; height: 38px; display: grid; place-items: center; border-radius: 12px; background: #eef5ff; color: #2879e8; font-size: 20px; } h2 { margin: 0 0 5px; font-size: 15px; } .intro p { margin: 0; font-size: 12px; color: #788599; } footer { padding: 14px 4px 0; text-align: center; font-size: 11px; color: #8994a5; }
</style>
