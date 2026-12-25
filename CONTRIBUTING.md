# 贡献指南

感谢你对 Quote Card Studio 感兴趣。

## 提交 Issue

- **Bug**：请说明浏览器与版本、画布尺寸、是否加载了背景图、复现步骤
- **功能建议**：说明使用场景，而不是只说"加个功能"

## 提交 Pull Request

1. Fork 本仓库并新建分支（如 `feat/stroke-shadow`）
2. 保持项目原则：
   - **零依赖**：不引入 npm 包、不引入 CDN 资源
   - **单文件**：核心功能全部留在 `index.html`
   - **纯离线**：不发起任何网络请求，不上报任何数据
3. 修改后至少在 Chrome 与 Edge 中手测一遍，确认导出正常
4. 提交前请确认 `index.html` 内嵌脚本无语法错误：
   ```bash
   node --check <(sed -n '/<script>/,/<\/script>/p' index.html | sed '1d;$d')
   ```
5. PR 描述写清：改了什么、为什么改、如何验证

## 代码风格

- ES5 语法为主（`var` / `function`），保证老浏览器兼容
- 不加注释式废话，注释只解释"为什么"
- 新增参数请在 README 的「使用技巧」表格中同步说明

## 不需要的贡献

- 引入打包工具、TypeScript、框架重构
- 纯格式化 / 纯改引号这类无功能变化的 PR
