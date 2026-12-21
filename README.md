# mysub

个人订阅存放点。

- 订阅文件：`config.json`
- 访问地址：https://gailyz.github.io/mysub/config.json

## 说明

`config.json` 是 TVBox 格式的订阅配置：

- `sites`：播放源列表。网页版播放器只认「苹果 CMS 类型（type 0 / 1）」的站点，每条站点至少要有：
  - `key`：唯一标识，随便起，英文数字
  - `name`：显示名称
  - `type`：0 或 1（苹果 CMS 类型）
  - `api`：苹果 CMS 的接口地址，一般是 `https://你的域名/api.php/provide/vod/`
  - `searchable` / `quickSearch` / `filterable`：是否支持搜索、快速搜索、筛选，1 为开
- `parses`：解析列表（网页版可不填）
- `lives`：直播源列表（网页版可不填）
- 其他 `flags` / `rules` / `doh` / `ads` 可留空

`api` 必须换成真实可用的苹果 CMS 接口地址，并且该接口要允许浏览器跨域访问（返回 `Access-Control-Allow-Origin` 头），否则网页版播放器查不到内容。
