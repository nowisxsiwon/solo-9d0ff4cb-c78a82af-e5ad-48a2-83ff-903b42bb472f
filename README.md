# 归档查看器 · 支持单段 Range 的 HTTP 缓存代理

归档查看器读取诊断 ZIP 内单个文件时只需少数字节段。本项目用 FastAPI
实现一个 HTTP 缓存代理：按源站当前的**强 ETag**定位缓存版本，只回源补齐
本次请求缺失的字节区间，校验通过后才返回 `206`、强 ETag 与
`Content-Range`。

## 组件

| 组件 | 文件 | 端口 | 说明 |
| --- | --- | --- | --- |
| 样例源站 | `app/origin_server.py` | 8080 | 20 KB 确定性样例文件，强 ETag，可换版、加延迟、注入坏回包、查询回源记录 |
| 缓存代理 | `app/proxy_server.py` | 8000 | 分段缓存 + 缺段回源 + 严格校验，`/docs` 可直接试读 |

## 启动（Docker Compose）

```bash
docker compose up --build
# 代理:   http://localhost:8000/docs
# 源站:   http://localhost:8080/docs
```

无 Docker 守护进程的环境可用等价的本地进程方式（依赖装在用户目录，
见文末"本地开发"）：

```bash
./scripts/dev_server.sh start
```

## 缓存与回源语义

- **按 `(路径, 强 ETag)` 分版本缓存**：换版后旧版本缓存仍保留，回滚可直接命中。
- **分段存储**：每个版本维护有序字节段列表，自动合并相邻/重叠段。
- **只补缺失区间**：请求区间已完全覆盖 → `X-Cache: HIT` 直接返回；
  部分覆盖 → `PARTIAL`，仅对缺口发 Range；完全没有 → `MISS`。
- **慢回源不阻塞命中请求**：网络请求在每文件锁之外执行；已完全命中的
  区间即使同文件其他补段很慢也立即返回。
- **同区间并发合并**：相同 `(路径, ETag, 起, 止)` 且同一缓存代（见下）的
  在途补段只回源一次，其余请求等待同一 Future。
- **清空缓存与在途补段隔离**：`POST /__proxy/cache/clear` 会递增缓存代并
  立即清空可见缓存：
  - 清空前已开始的读请求与其补段保留旧代，可继续使用已校验的数据完成；
    这些写入只进入该请求自己的游离条目，不注册、不计数、也不被清空后的
    请求合并或命中。
  - 清空后到达的请求不会等待清空前的在途补段，会独立回源补齐，不会再出现
    "等旧回包再 502"；即使旧回包因源站换版而变成整份 `200`，也只供旧请求
    使用，不进入清空后的缓存。
  - `GET /__proxy/cache` 的 `total_bytes` 与各条目 `cached_bytes` 之和一致，
    只统计清空后的写入；同一代的并发缺段读取（两次清空之间）仍合并回源。
- **严格校验后才入缓存**：
  - 必须是 `206`，ETag 与所选版本的强 ETag 完全一致；
  - `Content-Range` 的起止与总长度、响应体长度必须与请求区间逐字节吻合；
  - 区间或长度不符 → `502 + Retry-After`，**响应不入缓存**；
  - 源站按 RFC 7233 以 `200` 返回整体新表示（If-Range 失配）时，校验
    ETag/长度后整体入缓存并按新版本作答；
  - ETag 与所选版本不符的 `206` → 按新版本元数据重试，超过
    `MAX_VERSION_RETRIES`（默认 2）仍不一致 → `503 + Retry-After` 可重试错误。
- 响应头始终回传源站强 ETag 与对应 `Content-Range`，拼齐同一版本正文后
  才返回 `206`。
- 仅支持单段 `Range`；多段或语法错误返回 `400`，超界返回 `416`。

## 源站管理接口（`/__admin`，见 `/docs`）

| 接口 | 作用 |
| --- | --- |
| `POST /__admin/version` `{"version": N}` | 切换文件版本（ETag 随之变化） |
| `POST /__admin/delay` `{"seconds": S, "count": C}` | Range 回复延迟；`count=0` 表示每次都延迟（`count=N` 只延迟接下来 N 次） |
| `POST /__admin/corrupt` `{"count": N}` | 接下来 N 个 206 的响应体长度与 Content-Range 不符 |
| `POST /__admin/wrong-etag` `{"count": N}` | 接下来 N 个 206 携带不一致的强 ETag |
| `GET /__admin/requests` | 查询源站实际收到的每条请求（含 Range/If-Range、状态、备注） |
| `DELETE /__admin/requests` | 清空回源记录 |
| `GET /__admin/state` | 当前版本、ETag、延迟/注入预算 |

代理侧：`GET /__proxy/cache` 查看分段缓存，`POST /__proxy/cache/clear` 清空。

## 在 /docs 试读

1. 打开 `http://localhost:8000/docs`，对 `GET /{path}` 填 `path=files/sample.bin`，
   加请求头 `Range: bytes=0-999`，Execute 后可见 `206`、ETag、Content-Range 与 `X-Cache`。
2. 再发 `Range: bytes=500-1500` → `X-Cache: HIT`；发更大的区间 → `PARTIAL`。
3. 打开 `http://localhost:8080/__admin/requests` 核对源站实际收到的 Range 头，
   确认只回源了缺失子区间。

## 测试

```bash
./scripts/dev_server.sh start
python3 -I scripts/e2e_test.py
```

覆盖：后缀/开区间、MISS/PARTIAL/HIT、缺段只回源缺口、慢补段期间命中不阻塞、
换版与回滚、补段中换版的新版重取、持续不一致的可重试 503、坏区间不入缓存、
400/416、整文件 GET、HEAD、404、并发同区间合并，以及清空缓存与在途补段的
隔离（清空后独立补段、旧补段仍用校验数据完成、旧整份回包不入新缓存、
明细与总字节一致、跨两次清空的并发合并）（共 52 项断言）。

## 本地开发（无 Docker 时）

```bash
# 依赖安装到工作区用户目录，不污染系统 Python
PYTHONUSERBASE=$PWD/pyuser python3 get-pip.py --user --break-system-packages
PYTHONUSERBASE=$PWD/pyuser python3 -m pip install --user --break-system-packages -r requirements.txt
./scripts/dev_server.sh start   # stop|restart|status
```

## 可配置环境变量（代理）

| 变量 | 默认 | 含义 |
| --- | --- | --- |
| `UPSTREAM_BASE` | `http://origin:8080` | 源站基址 |
| `UPSTREAM_TIMEOUT` | `30` | 单次回源超时（秒） |
| `MAX_VERSIONS_PER_FILE` | `5` | 每文件保留的版本数，LRU 淘汰 |
| `MAX_CACHE_BYTES` | `16777216` | 缓存字节上限，按最久未访问淘汰 |
