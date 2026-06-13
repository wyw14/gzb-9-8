<template>
  <div>
    <div style="margin-bottom:24px;">
      <h1 style="color:white;margin-bottom:8px;">交换记录</h1>
      <p style="color:rgba(255,255,255,0.8);">查看你完成的所有交换</p>
    </div>

    <div v-if="loading" style="text-align:center;padding:60px;color:white;">
      加载中...
    </div>

    <div v-else-if="exchanges.length === 0" class="empty-state card">
      <h2>暂无交换记录</h2>
      <p style="margin-bottom:20px;">去市场看看，寻找心仪的盲盒吧！</p>
      <router-link to="/">
        <button class="btn btn-primary">浏览盲盒市场</button>
      </router-link>
    </div>

    <div v-else class="grid" style="gap:20px;">
      <div v-for="exc in exchanges" :key="exc.id" class="card">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:16px;">
          <span class="badge badge-exchanged" style="font-size:12px;">交换成功</span>
          <span style="color:#999;font-size:13px;">{{ formatDate(exc.createdAt) }}</span>
        </div>

        <div style="display:flex;gap:24px;align-items:center;">
          <div style="flex:1;text-align:center;">
            <p style="color:#667eea;font-weight:600;margin-bottom:8px;">我的物品</p>
            <div v-if="exc.myItem" style="display:flex;gap:12px;align-items:center;justify-content:center;">
              <img :src="appendAuth(exc.myItem.image)"
                   style="width:80px;height:80px;object-fit:cover;border-radius:8px;"/>
              <div style="text-align:left;">
                <p style="font-weight:500;">{{ exc.myItem.realName }}</p>
                <p style="color:#999;font-size:12px;">
                  {{ exc.myItem.mysteryTags ? exc.myItem.mysteryTags.join(', ') : '' }}
                </p>
              </div>
            </div>
          </div>

          <div style="font-size:32px;color:#667eea;">
            &lt;&gt;
          </div>

          <div style="flex:1;text-align:center;">
            <p style="color:#f5576c;font-weight:600;margin-bottom:8px;">对方物品</p>
            <div v-if="exc.otherItem" style="display:flex;gap:12px;align-items:center;justify-content:center;">
              <img :src="appendAuth(exc.otherItem.image)"
                   style="width:80px;height:80px;object-fit:cover;border-radius:8px;"/>
              <div style="text-align:left;">
                <p style="font-weight:500;">{{ exc.otherItem.realName }}</p>
                <p style="color:#999;font-size:12px;">
                  {{ exc.otherItem.ownerName }}
                </p>
              </div>
            </div>
          </div>
        </div>

        <div v-if="exc.otherContact"
             style="margin-top:20px;padding:16px;background:#eef2ff;border-radius:8px;">
          <p style="font-weight:500;margin-bottom:8px;">对方联系方式</p>
          <p style="color:#667eea;font-size:18px;font-weight:600;">{{ exc.otherContact }}</p>
          <p style="color:#999;font-size:12px;margin-top:8px;">请主动联系对方完成物品交换</p>
        </div>

        <div style="margin-top:20px;border-top:1px solid #eee;padding-top:20px;">
          <div style="display:flex;gap:16px;margin-bottom:16px;">
            <span :style="{
              padding:'4px 12px',
              borderRadius:'12px',
              fontSize:'12px',
              fontWeight:'600',
              background: exc.myReviewed ? '#d4edda' : '#fff3cd',
              color: exc.myReviewed ? '#155724' : '#856404'
            }">
              {{ exc.myReviewed ? '✓ 我已评价' : '待我评价' }}
            </span>
            <span :style="{
              padding:'4px 12px',
              borderRadius:'12px',
              fontSize:'12px',
              fontWeight:'600',
              background: exc.otherReview ? '#d4edda' : '#fff3cd',
              color: exc.otherReview ? '#155724' : '#856404'
            }">
              {{ exc.otherReview ? '✓ 对方已评价' : '对方未评价' }}
            </span>
          </div>

          <div v-if="exc.myReviewed && exc.myReview"
               style="margin-bottom:16px;padding:16px;background:#f8f9fa;border-radius:8px;">
            <p style="font-weight:500;margin-bottom:8px;color:#667eea;">我的评价</p>
            <div style="display:flex;align-items:center;gap:8px;margin-bottom:8px;">
              <span v-for="s in 5" :key="s"
                    :style="{
                      fontSize:'20px',
                      color: s <= exc.myReview.rating ? '#ffc107' : '#ddd'
                    }">★</span>
              <span style="color:#999;font-size:13px;">{{ formatDate(exc.myReview.createdAt) }}</span>
            </div>
            <p v-if="exc.myReview.comment" style="color:#555;">{{ exc.myReview.comment }}</p>
          </div>

          <div v-if="!exc.myReviewed && !submittingId"
               style="margin-bottom:16px;padding:16px;background:#eef2ff;border-radius:8px;">
            <p style="font-weight:500;margin-bottom:12px;color:#667eea;">评价本次交换</p>
            <div style="margin-bottom:12px;">
              <p style="margin-bottom:8px;font-size:13px;color:#666;">请打分：</p>
              <div style="display:flex;gap:4px;">
                <span v-for="s in 5" :key="s"
                      @click="setRating(exc.id, s)"
                      :style="{
                        fontSize:'28px',
                        cursor:'pointer',
                        color: s <= (ratingMap[exc.id] || 0) ? '#ffc107' : '#ddd',
                        userSelect:'none'
                      }">★</span>
              </div>
            </div>
            <div style="margin-bottom:12px;">
              <textarea
                v-model="commentMap[exc.id]"
                placeholder="说说这次交换的感受吧（选填）..."
                rows="3"
                style="resize:vertical;"
              ></textarea>
            </div>
            <button
              class="btn btn-primary"
              :disabled="!ratingMap[exc.id]"
              @click="handleSubmitReview(exc.id)"
            >提交评价</button>
          </div>

          <div v-if="submittingId === exc.id"
               style="margin-bottom:16px;padding:16px;background:#eef2ff;border-radius:8px;text-align:center;color:#667eea;">
            提交中...
          </div>

          <div v-if="exc.otherReview"
               style="padding:16px;background:#fff5f5;border-radius:8px;">
            <p style="font-weight:500;margin-bottom:8px;color:#f5576c;">对方评价</p>
            <div style="display:flex;align-items:center;gap:8px;margin-bottom:8px;">
              <span v-for="s in 5" :key="s"
                    :style="{
                      fontSize:'20px',
                      color: s <= exc.otherReview.rating ? '#ffc107' : '#ddd'
                    }">★</span>
              <span style="color:#999;font-size:13px;">{{ formatDate(exc.otherReview.createdAt) }}</span>
            </div>
            <p v-if="exc.otherReview.comment" style="color:#555;">{{ exc.otherReview.comment }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, reactive } from 'vue'
import { getMyExchanges, appendAuth, submitReview } from '../api/index.js'
import { userStore } from '../store/user.js'

const exchanges = ref([])
const loading = ref(true)
const ratingMap = reactive({})
const commentMap = reactive({})
const submittingId = ref(null)

function formatDate(dateStr) {
  const date = new Date(dateStr)
  const y = date.getFullYear()
  const m = String(date.getMonth() + 1).padStart(2, '0')
  const d = String(date.getDate()).padStart(2, '0')
  const h = String(date.getHours()).padStart(2, '0')
  const min = String(date.getMinutes()).padStart(2, '0')
  return y + '-' + m + '-' + d + ' ' + h + ':' + min
}

function setRating(exchangeId, rating) {
  ratingMap[exchangeId] = rating
}

async function handleSubmitReview(exchangeId) {
  const rating = ratingMap[exchangeId]
  const comment = commentMap[exchangeId] || ''

  if (!rating) {
    alert('请选择评分')
    return
  }

  submittingId.value = exchangeId
  try {
    await submitReview(exchangeId, userStore.user.id, rating, comment)
    await loadExchanges()
    delete ratingMap[exchangeId]
    delete commentMap[exchangeId]
  } catch (e) {
    alert(e.response?.data?.error || '提交失败')
  } finally {
    submittingId.value = null
  }
}

async function loadExchanges() {
  loading.value = true
  try {
    exchanges.value = await getMyExchanges(userStore.user.id)
  } catch (e) {
    alert('加载失败')
  } finally {
    loading.value = false
  }
}

onMounted(loadExchanges)
</script>
