# 刘艳琼 Cassie · 新媒体运营能力总结

- `index.html`：已轻量化拆分后的主页面（63 KB，所有图片已拆到 `assets/` 并开启 `loading="lazy"` 懒加载）
- `assets/`：49 张实证图片（来自原始打包 `一手材料/final/`）
- `.nojekyll`：告知 GitHub Pages 直接静态输出，跳过 Jekyll 构建

## 后续修改与发布
直接编辑 `index.html`（或替换 `assets/` 中的图片），提交并推送到 `main` 分支，GitHub Pages 约 30 秒内自动更新：

```bash
git add .
git commit -m "update portfolio"
git push
```
