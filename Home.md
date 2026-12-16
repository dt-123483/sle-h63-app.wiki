## 闪钥 H63 使用手册

闪钥让手机钥匙和 NFC 卡共用一块 H63 控制板。手机通过蓝牙或星闪在附近直连，控制板在本地核验权限。日常使用无需注册账号，也无需移动网络。

> **[3.0.50 公开测试版](https://github.com/dt-123483/sle-h63-app/releases/tag/v3.0.50)**　[安装 Android](https://github.com/dt-123483/sle-h63-app/wiki/下载与安装) · [主控板与 NFC 天线板资料](https://github.com/dt-123483/sle-h63-app/blob/main/docs/hardware.md) · [空白板首次烧录](https://github.com/dt-123483/sle-h63-app/blob/main/docs/firmware.md#首次烧录)
>
> 本次公开包用于负载隔离的台架测试，尚未完成空白板实烧验证。使用单板专用固件的旧设备请保留原配套包和手机钥匙。

### 第一次使用

1. [核对版本与系统要求](https://github.com/dt-123483/sle-h63-app/wiki/下载与安装)。原手机已有钥匙时，请保留应用数据。
2. [连接控制板，确认是否已有所有者](https://github.com/dt-123483/sle-h63-app/wiki/连接与首次认领)。空白板先首烧再认领，已有所有者的板走成员授权。
3. [核对安装场景和受控输出](https://github.com/dt-123483/sle-h63-app/wiki/机车与门锁)。看到本机角色、钥匙已核验和实时状态后再操作。

### 按任务查找

| 想做什么 | 对应指南 |
| --- | --- |
| 给家人加钥匙、调整权限或更换手机 | [成员授权与换机](https://github.com/dt-123483/sle-h63-app/wiki/成员授权与换机) |
| 登记实体卡、查看刷卡归属或临时借用 | [NFC 卡与临时通行](https://github.com/dt-123483/sle-h63-app/wiki/NFC卡与临时通行) |
| 看懂电压、车身姿态和「待标定」 | [机车与门锁](https://github.com/dt-123483/sle-h63-app/wiki/机车与门锁) |
| 设置靠近解锁、远离上锁或停车超时 | [无感解锁与停车上锁](https://github.com/dt-123483/sle-h63-app/wiki/无感解锁与停车上锁) |
| 在线升级、首次烧录或修复启动故障 | [固件升级与救砖](https://github.com/dt-123483/sle-h63-app/wiki/固件升级与救砖) |
| 通过 App 或 P5 恢复出厂、清除本机数据 | [恢复出厂与重新认领](https://github.com/dt-123483/sle-h63-app/wiki/恢复出厂与重新认领) |
| 连不上、读不到卡、升级后版本不明 | [常见问题](https://github.com/dt-123483/sle-h63-app/wiki/常见问题) |

> **安全提醒**　运动标定和工况识别仍在测试中。车辆行驶时请勿标定、切换场景或尝试下电。请保留机械钥匙与独立的应急开门方式。[阅读免责声明](https://github.com/dt-123483/sle-h63-app/blob/main/README.md#免责声明)
