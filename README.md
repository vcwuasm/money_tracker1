# Money Tracker

一个使用 Next.js、Prisma 和 SQLite 构建的个人记账应用，支持添加、查看、删除收支记录，顶部展示总收入、总支出和余额，并提供浅色/深色模式与分类支出图表。

## 运行

```bash
npm install
npm run prisma:migrate -- --name init
npm run dev
```

打开 http://localhost:3000 查看应用。

## 功能

- 添加收入或支出记录
- 查看记录列表
- 删除记录
- 统计总收入、总支出和余额
- 收入金额绿色、支出金额红色
- 浅色/深色模式切换
- Framer Motion 添加和删除动画
- Recharts 分类支出柱状图
