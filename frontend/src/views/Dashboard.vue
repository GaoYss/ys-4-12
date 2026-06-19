<template>
  <div class="page-stack">
    <section class="stats-grid">
      <StatCard label="楼栋/房屋" :value="`${stats.building_count || 0} / ${stats.room_count || 0}`" />
      <StatCard label="应收金额" :value="money(stats.receivable_total)" />
      <StatCard label="实收金额" :value="money(stats.paid_total)" />
      <StatCard label="欠费金额" :value="money(stats.unpaid_total)" />
    </section>

    <section class="panel">
      <div class="panel-head">
        <h2>收缴率趋势</h2>
        <button @click="load">刷新</button>
      </div>
      <div class="chart-container">
        <Line :data="chartData" :options="chartOptions" @click="handleChartClick" />
      </div>
      <div class="chart-legend">
        <span class="legend-item"><span class="legend-dot receivable"></span>应收金额</span>
        <span class="legend-item"><span class="legend-dot paid"></span>实收金额</span>
        <span class="legend-item"><span class="legend-dot rate"></span>收缴率</span>
      </div>
    </section>

    <section class="panel">
      <div class="panel-head">
        <h2>近期账单</h2>
      </div>
      <DataTable :columns="columns" :rows="stats.recent_bills || []">
        <template #cell-status="{ row }">
          <StatusBadge :status="row.status" />
        </template>
        <template #cell-amount="{ row }">{{ money(row.amount) }}</template>
      </DataTable>
    </section>
  </div>
</template>

<script setup>
import { computed, onMounted, ref } from "vue";
import { useRouter } from "vue-router";
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  Title,
  Tooltip,
  Legend,
  Filler
} from "chart.js";
import { Line } from "vue-chartjs";
import { propertyApi } from "../api/property";
import DataTable from "../components/DataTable.vue";
import StatCard from "../components/StatCard.vue";
import StatusBadge from "../components/StatusBadge.vue";

ChartJS.register(
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  Title,
  Tooltip,
  Legend,
  Filler
);

const router = useRouter();
const stats = ref({});
const chartRef = ref(null);

const columns = [
  { key: "bill_no", label: "账单编号" },
  { key: "room_label", label: "房屋" },
  { key: "owner_name", label: "业主" },
  { key: "fee_name", label: "费用" },
  { key: "period", label: "账期" },
  { key: "amount", label: "金额" },
  { key: "status", label: "状态" }
];

const chartData = computed(() => {
  const trend = stats.value.collection_trend || [];
  return {
    labels: trend.map((item) => item.period),
    datasets: [
      {
        label: "应收金额",
        data: trend.map((item) => item.receivable),
        borderColor: "#146c94",
        backgroundColor: "rgba(20, 108, 148, 0.1)",
        tension: 0.3,
        fill: false,
        yAxisID: "y",
        pointRadius: 5,
        pointHoverRadius: 7
      },
      {
        label: "实收金额",
        data: trend.map((item) => item.paid),
        borderColor: "#28a17d",
        backgroundColor: "rgba(40, 161, 125, 0.1)",
        tension: 0.3,
        fill: false,
        yAxisID: "y",
        pointRadius: 5,
        pointHoverRadius: 7
      },
      {
        label: "收缴率",
        data: trend.map((item) => item.rate),
        borderColor: "#f59e0b",
        backgroundColor: "rgba(245, 158, 11, 0.1)",
        tension: 0.3,
        fill: false,
        yAxisID: "y1",
        pointRadius: 5,
        pointHoverRadius: 7,
        borderDash: [5, 5]
      }
    ]
  };
});

const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  interaction: {
    mode: "index",
    intersect: false
  },
  plugins: {
    legend: {
      display: false
    },
    tooltip: {
      callbacks: {
        label: function (context) {
          let label = context.dataset.label || "";
          if (label) {
            label += ": ";
          }
          if (context.dataset.yAxisID === "y1") {
            label += context.parsed.y.toFixed(2) + "%";
          } else {
            label += "¥" + context.parsed.y.toFixed(2);
          }
          return label;
        }
      }
    }
  },
  scales: {
    x: {
      grid: {
        display: false
      }
    },
    y: {
      type: "linear",
      display: true,
      position: "left",
      title: {
        display: true,
        text: "金额（元）"
      },
      grid: {
        color: "rgba(0, 0, 0, 0.05)"
      }
    },
    y1: {
      type: "linear",
      display: true,
      position: "right",
      title: {
        display: true,
        text: "收缴率（%）"
      },
      min: 0,
      max: 100,
      grid: {
        drawOnChartArea: false
      }
    }
  },
  onClick: (event, elements) => {
    if (elements.length > 0) {
      const index = elements[0].index;
      const trend = stats.value.collection_trend || [];
      if (trend[index]) {
        router.push({ path: "/fees", query: { period: trend[index].period } });
      }
    }
  }
};

function money(value) {
  return `¥${Number(value || 0).toFixed(2)}`;
}

function handleChartClick() {
}

async function load() {
  stats.value = await propertyApi.dashboard();
}

onMounted(load);
</script>

<style scoped>
.chart-container {
  height: 320px;
  position: relative;
}

.chart-legend {
  display: flex;
  justify-content: center;
  gap: 24px;
  margin-top: 12px;
  flex-wrap: wrap;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 6px;
  color: #52606d;
  font-size: 13px;
}

.legend-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  display: inline-block;
}

.legend-dot.receivable {
  background-color: #146c94;
}

.legend-dot.paid {
  background-color: #28a17d;
}

.legend-dot.rate {
  background-color: #f59e0b;
}
</style>
