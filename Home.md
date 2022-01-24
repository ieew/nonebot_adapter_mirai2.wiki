# 欢迎来到 `nonebot_adapter_mirai2` 的 `wiki`

## 说明

该项目依赖 [**`nonebot2`**](https://github.com/nonebot/nonebot2) 而存在, 因此使用之前必须先安装 [**`nonebot2`**](https://github.com/nonebot/nonebot2)

## 配置 `.env`
1. 首先需要为 `nonebot2` 启用正向 `ws` 所需的 driver : `driver=nonebot.drivers.fastapi+nonebot.drivers.httpx+nonebot.drivers.websockets`
2. 而后配置 `mirai_api_http2.x` 的 `ip` 与端口: 
   ```
   MIRAI_HOST=127.0.0.1  # mah2 的 host
   MIRAI_PORT=5700  # mah2 的 port
   ```
3. 配置你 **已经登录** 在 `mirai` 上的 `qq` 号: `MIRAI_QQ=[3181952556]  # mirai 上已登录的 qq 号`

## 注意
 - **因 `nonebot2.0.0b1` 的 `adapter` 相关 `api` 存在变化，因此该 `adapter` 很可能不兼容早于 `nonebot2.0.0b1` 的版本号。**
 - **`nonebot_adapter_mirai2` 使用的是正向 ws, 因此需要用户首先启动 `mirai` 并已登录 `bot` 账号, 然后再启动 `nonebot2`**

## `mirai` 侧 `ws` 配置范例
```yaml
adapters: 
  - ws
debug: false
enableVerify: true
verifyKey: INITKEYGfCYBVcX
singleMode: false
cacheSize: 2048
adapterSettings:
  ws:
    host: localhost
    port: 5700 # 该端口务必要改,因为 `nonebot2` 会默认监听 `8080` 端口, 如果 `mirai` 侧也监听 `8080` 端口则会导致其中一方的 `web` 服务启动失败
```