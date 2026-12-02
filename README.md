# Wox.Plugin.TencentTranslate
Tencent translate plugin for Wox

## 现状（2026-12-02）

已归档，不再可用，原因有二：

1. **宿主已死**：插件依赖 Windows 版 Wox 运行时提供的 `wox` 模块（`from wox import Wox, WoxAPI`），Wox 本体多年未维护。
2. **腾讯 H5 旧接口已下线**：`tt.py` / `testApi.py` 调用的 `POST https://m.fanyi.qq.com/translate` 于 2026-12-02 实测返回 HTTP 200，但内容是腾讯云网关风格的错误信封 `{"Response": {..., "Error": {"Code": "InvalidParameter", "Message": "Not Found"}}}`，不再有 `targetText` 字段；直接运行 `testApi.py` 会以 `KeyError: 'targetText'` 崩溃。代码本身 `py_compile` 仍可通过。

若要复活：翻译逻辑需改接腾讯云机器翻译正式 API（需云账号密钥），宿主需换到仍在维护的启动器或改写为独立脚本。本仓保留作存档。