<script setup lang="ts">
import { ref } from 'vue'
import { ElButton, ElTable, ElTableColumn, ElMessage, ElCard, ElSpace, ElTag, ElDivider } from 'element-plus'
import { Search, Edit, Delete, Plus } from '@element-plus/icons-vue'

interface TableData {
  id: number
  name: string
  type: string
  status: string
  createTime: string
}

const tableData = ref<TableData[]>([
  {
    id: 1,
    name: '安全生产检查记录',
    type: '检查',
    status: '已完成',
    createTime: '2024-01-15'
  },
  {
    id: 2,
    name: '隐患排查报告',
    type: '报告',
    status: '处理中',
    createTime: '2024-01-14'
  },
  {
    id: 3,
    name: '设备维护记录',
    type: '维护',
    status: '待审核',
    createTime: '2024-01-13'
  },
  {
    id: 4,
    name: '安全教育培训',
    type: '培训',
    status: '已完成',
    createTime: '2024-01-12'
  },
  {
    id: 5,
    name: '应急预案演练',
    type: '演练',
    status: '计划中',
    createTime: '2024-01-11'
  }
])

const handleAdd = () => {
  ElMessage.success('添加成功')
}

const handleEdit = (row: TableData) => {
  ElMessage.info(`编辑: ${row.name}`)
}

const handleDelete = (row: TableData) => {
  ElMessage.warning(`删除: ${row.name}`)
}

const handleSearch = () => {
  ElMessage.info('搜索功能')
}

const getStatusTag = (status: string) => {
  const statusMap: Record<string, string> = {
    '已完成': 'success',
    '处理中': 'warning',
    '待审核': 'info',
    '计划中': 'primary'
  }
  return statusMap[status] || 'default'
}
</script>

<template>
  <div class="app-container">
    <ElCard class="page-header">
      <div class="header-content">
        <h1 class="page-title">安全管理系统</h1>
        <p class="page-desc">Work Safety Management System</p>
      </div>
    </ElCard>

    <ElCard class="main-content">
      <div class="toolbar">
        <ElSpace :size="12">
          <ElButton type="primary" :icon="Search" @click="handleSearch">
            搜索
          </ElButton>
          <ElButton type="success" :icon="Plus" @click="handleAdd">
            新增
          </ElButton>
        </ElSpace>
      </div>

      <ElDivider />

      <ElTable :data="tableData" stripe border style="width: 100%">
        <ElTableColumn prop="id" label="ID" width="80" align="center" />
        <ElTableColumn prop="name" label="名称" min-width="200" />
        <ElTableColumn prop="type" label="类型" width="120" align="center">
          <template #default="scope">
            <ElTag type="info">{{ scope.row.type }}</ElTag>
          </template>
        </ElTableColumn>
        <ElTableColumn prop="status" label="状态" width="120" align="center">
          <template #default="scope">
            <ElTag :type="getStatusTag(scope.row.status)">
              {{ scope.row.status }}
            </ElTag>
          </template>
        </ElTableColumn>
        <ElTableColumn prop="createTime" label="创建时间" width="150" align="center" />
        <ElTableColumn label="操作" width="180" align="center" fixed="right">
          <template #default="scope">
            <ElSpace :size="8">
              <ElButton type="primary" link :icon="Edit" @click="handleEdit(scope.row)">
                编辑
              </ElButton>
              <ElButton type="danger" link :icon="Delete" @click="handleDelete(scope.row)">
                删除
              </ElButton>
            </ElSpace>
          </template>
        </ElTableColumn>
      </ElTable>
    </ElCard>
  </div>
</template>

<style scoped>
.app-container {
  padding: 20px;
  max-width: 1400px;
  margin: 0 auto;
}

.page-header {
  margin-bottom: 20px;
}

.header-content {
  text-align: center;
}

.page-title {
  font-size: 28px;
  font-weight: 600;
  color: #1f2937;
  margin-bottom: 8px;
}

.page-desc {
  color: #6b7280;
  font-size: 14px;
}

.main-content {
  background-color: #ffffff;
}

.toolbar {
  display: flex;
  justify-content: flex-end;
  align-items: center;
}
</style>