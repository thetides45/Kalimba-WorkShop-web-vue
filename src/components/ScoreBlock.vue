<script setup>
/* 乐谱块 —— 正文里内嵌的**可播放**谱面，带完整曲谱信息（2026-12-01 改版）
   ---------------------------------------------------------------------
   改版前：块里只有一条「谱 · 《标题》 · 下载权限」的窄条 + 谱面，
           而帖子顶部还有另一套 score-paper（标题 + 21键·D调·BPM + 谱面 + 下载），
           两者同时命中时同一份谱会画两遍（259 号帖子的「两个谱面」就是这么来的）。
   改版后：**块就是那张卡** —— 标题 / 元信息 / 卡外播放条 / 谱面 / 下载，
           顶部那套在「正文含乐谱块」时不再渲染（见 PostView 的 hasScoreBlock），
           于是谱面只出现一次，位置由作者在编辑器里决定。

   ⚠️ 取谱口径必须与 `PostView` **完全一致**，那是唯一正确的一套：
      ① 先看 meta 的 `viewable`（**不是** `downloadable`）——「查看/试听」与「下载」是两套口径：
         login 档（默认）匿名也能看能听，但下载要登录；
      ② 再走 `files.view()`（公开只读的 `/content`），**不借**下载接口；
      ③ source 只认内核原文 —— 顶层字符串，或 `normalizeScore` 之后的 `source.jianpuText`。
   ⚠️ 四种"没出来"要**分开报**：加载中 / 没权限 / 文件取不到 / 没有简谱原文。
      含糊成一个「加载失败」，用户完全不知道该找谁、该做什么。
   ⚠️ 下载按钮**不自己判档位**：前端判档位会和后端漂，点了由后端回 5003 + 中文原因。 */
import { computed, onMounted, ref, watch } from 'vue'
import { api } from '@/api'
import { handleRes, requireLogin } from '@/shared/res'
import { useUiStore } from '@/stores/ui'
import ScorePreview from './ScorePreview.vue'

const props = defineProps({
  fileId: { type: [String, Number], required: true },
  title: { type: String, default: '' }
})

const ui = useUiStore()

/** loading | ok | locked（没权限）| empty（没简谱原文）| error（取不到） */
const state = ref('loading')
const source = ref('')
const reason = ref('')
const visLabel = ref('')
/** 谱面 JSON 里的 meta（tuning / key / tempo / direction），用来拼副标题 */
const scoreMeta = ref(null)

/* 下载时用作文件名；页面上不再显示（曲名在内核谱面的页眉带里） */
const displayTitle = computed(() => {
  const m = scoreMeta.value || {}
  /* ⚠️ 是 `songTitle` 不是 `title`：`fr.data` 已经被 `normalizeScore` 转成页面形状了
     （原始 JSON 的 `title` 被搬进 `meta.songTitle`），取错的话会静默退回「乐谱」。 */
  return m.songTitle || props.title || '乐谱'
})

function pickSource(s) {
  if (!s) return ''
  const src = s.source
  if (typeof src === 'string') return src
  return (src && src.jianpuText) || ''
}

async function load() {
  state.value = 'loading'
  reason.value = ''
  source.value = ''
  visLabel.value = ''
  scoreMeta.value = null

  const mr = await api.files.meta(props.fileId)
  if (mr.code !== 0) { state.value = 'error'; reason.value = mr.message || '乐谱读取失败'; return }
  visLabel.value = mr.data.visibilityLabel || ''

  if (!mr.data.viewable) {
    state.value = 'locked'
    reason.value = mr.data.viewReason || '该乐谱暂不可查看'
    return
  }

  const fr = await api.files.view(props.fileId)
  if (fr.code !== 0 || !fr.data) { state.value = 'error'; reason.value = fr.message || '乐谱读取失败'; return }

  scoreMeta.value = fr.data.meta || null
  const src = pickSource(fr.data)
  if (!src) { state.value = 'empty'; return }
  source.value = src
  state.value = 'ok'
}

/* 下载：登录门槛 + 让后端判档位（与 PostView 的 downloadScore 同一口径） */
async function download() {
  if (!requireLogin()) return
  const r = await api.files.save(props.fileId, (displayTitle.value || 'score') + '.kalimba.json')
  if (!handleRes(r, '下载失败')) return
  ui.toast('已开始下载')
}

onMounted(load)
watch(() => props.fileId, load)
</script>

<template>
  <!-- ⚠️ 外层**不再重复画**曲名与「21键·D调·BPM」——
       那些内核谱面的页眉带里已经有了（标题 / 1=D · 4/4 · 120 BPM / 最小格 / 小节数 / 移调），
       而且比外层更全（多拍号与小节数）。2026-12-01 首版在外面又加了一层，页面上一眼两份标题。
       ★ 也不再套 `.score-paper`：那套是「米色纸卡」，正文里只要**白底 + 一道边框**就够（用户定）。 -->
  <div class="blk-score-paper">
    <ScorePreview v-if="state === 'ok'" :source="source" />

    <div v-else class="bsp-msg">
      <template v-if="state === 'loading'">正在载入谱面…</template>
      <template v-else-if="state === 'empty'">这份乐谱没有可渲染的简谱原文。</template>
      <template v-else>{{ reason }}</template>
    </div>

    <div class="bsp-tools">
      <span v-if="visLabel" class="bsp-vis">下载权限：{{ visLabel }}</span>
      <button v-if="state === 'ok' || state === 'locked'" class="btn ghost sm" type="button" @click="download">
        下载乐谱 JSON
      </button>
    </div>
  </div>
</template>

<style scoped>
/* 正文里的乐谱块：**白底 + 一道边框**（2026-12-01 用户定），不套 .score-paper 的米色卡纸。
   padding 比原来小 —— 外层已经没有标题了，只托住谱面与底部工具行。 */
.blk-score-paper {
  margin: 18px 0;
  padding: 12px;
  background: #fff;
  border: 1px solid var(--line);
  border-radius: 12px;
}

.bsp-msg {
  padding: 18px 0;
  font-size: 13px;
  color: var(--ink-3);
  text-align: center;
}

/* 工具行：右「下载」、左权限说明，与顶部 score-paper 的 .p-tools 视觉一致 */
.bsp-tools {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 12px;
}
.bsp-vis {
  margin-right: auto;
  font-size: 11px;
  color: var(--ink-3);
}
.bsp-tools .btn {
  border-radius: 999px;
}
</style>
