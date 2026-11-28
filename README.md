# Lx04reporter

LX04 互通助手的更新提示数据源。App 读取 `notice.json`（raw 地址）：

```
https://raw.githubusercontent.com/fengyushaonian/Lx04reporter/main/notice.json
```

## 字段

| 字段 | 说明 |
|---|---|
| `schema` | 固定 1 |
| `updated` | 最后更新日期 |
| `latest.versionCode` / `latest.versionName` | 最新版本 |
| `changelog` | 更新日志（纯文本，支持 `\n` 换行） |
| `rules` | **按版本区间定制的提示**，数组顺序匹配，命中第一条即止 |

`rules` 每一项：

```json
{
  "minVersionCode": 0,
  "maxVersionCode": 30,
  "level": "block",
  "title": "该版本已停止支持",
  "message": "接口已变更，请更换新版本。"
}
```

- `minVersionCode` 省略默认 0，`maxVersionCode` 省略默认不限；
- `level` 只是语义标记（`warn` / `block`），当前版本都按普通提示卡片展示；
- 没有任何规则命中时，App **不会**弹提示（避免打扰）；
- 修改后无需发布新版本，App 下次检查（最多 12 小时）就会读到。

## 注意

这里只放**提示文案**，不放下载链接。