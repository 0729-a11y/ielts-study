# 雅思学习助手

给女儿用的雅思每日学习 App，包含听力、阅读、写作、口语、词汇和进度追踪。

## 在线访问

部署后，女儿用手机浏览器打开：

```
https://0729-a11y.github.io/ielts-study/app.html
```

建议点击浏览器菜单 **“添加到主屏幕”**，之后就可以像原生 App 一样打开。

## 每天如何更新任务

你每天只需要编辑仓库里的 `daily-tasks.json` 文件：

1. 打开 GitHub 仓库页面
2. 点击 `daily-tasks.json`
3. 点击右上角的铅笔图标 ✏️（Edit this file）
4. 在 `days` 里添加新日期，例如：

```json
"2026-08-01": {
  "listening": ["剑桥雅思 17 Test 2 Section 1", "精听 30分钟", "场景词汇 20个"],
  "reading": ["剑桥雅思 17 Test 2 Passage 1", "长难句分析 5句"],
  "writing": ["Task 1 表格题", "Task 2 社会类话题"],
  "speaking": ["Part 1 家庭话题", "Part 2 描述一位朋友"]
}
```

5. 点击页面底部 **Commit changes...**
6. 等待 1-2 分钟，女儿打开 App 即可看到当天新任务

> 提示：App 每天早晨第一次打开时会自动拉取 `daily-tasks.json`。如果当天没网，会显示 `fallback` 里的默认任务。

## 模块说明

- **首页**：每日任务总览、完成进度、连续学习天数
- **听力**：听力每日任务 + 精听/泛听记录
- **阅读**：阅读任务 + 错题记录
- **写作**：Task 1 / Task 2 模板 + 作文记录
- **口语**：Part 1/2/3 题库 + 录音练习
- **词汇**：雅思核心词闪卡 + 单词本
- **进度**：学习日历、各模块完成率、连续打卡

## 本地开发

```bash
npx http-server . -p 8080
```

然后打开 <http://localhost:8080/app.html>。

## 数据来源

- 每日任务：`daily-tasks.json`（由家长维护）
- 学习记录：浏览器 `localStorage`（保存在女儿手机本地）
