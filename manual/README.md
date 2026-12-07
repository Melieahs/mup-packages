# manual/

手工维护的 mup manifest。此目录不会被 `sync-casks` 工作流清理。

## 布局

- `manifests/<id>.json` —— 手写或由 `mup-gen --submit` 生成的 manifest，必须通过 mup schema 校验（V1-V12）。
- `index.json` —— 可选；存在的条目在构建时与自动转换结果合并。

## 合并规则

`scripts/build-source.mjs --casks` 构建官方源时，`manual/manifests/` 中与自动转换产物 **同 id** 的 manifest 优先（覆盖），
并在 `source/conversion-report.json` 中标注来源为 `manual`。id 只出现在 manual 中的包直接进入官方源。

## 提交流程

```
mup-gen --submit .   # 写入 manual/manifests/<id>.json，打印 git 命令
git checkout -b manual/<id>
git add manual
git commit -m "manual: add <id>"
gh pr create --title "manual: add <id>" --body "..."
```

