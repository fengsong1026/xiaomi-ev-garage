# 小米汽车 App 行程接口实测记录

> 日期：2026-11-27
> 方式：车主本人账号 + iPhone 正常授权 + mitmproxy 只读抓包
> 工具：`tools/mitm/redact_addon.py`（仅记录元数据与 JSON 字段结构，不记录任何值）
>
> 本文只记录字段名和类型，不包含 Token、Cookie、VIN、车牌、精确坐标或任何实际值。

## 一、核心结论

| 问题 | 结论 |
| --- | --- |
| 1. 历史行程列表能否获取？ | **能**。`POST /mobile/trip/list`，按 `vid + beginDate + direction` 请求，响应按天分组。 |
| 2. 单次行程能否取得真实 GPS 点？ | **能**。`POST /mobile/trip/track` 返回 `locationTrack[]`，每点含 `times`、`longitude`、`latitude`。样本点数从个位数到上百点不等，与行程长度相关；采样频率仍待按时间跨度评估。 |
| 3. 较早年份是否仍可访问？ | **已验证**。`queryTripMonths` 只返回该账号实际有数据的月份，未发现更早月份；当前月通常不在月份列表里，但 `trip/list` 仍可查询。 |

## 二、涉及域名

| 域名 | 用途 |
| --- | --- |
| `mobile.iccc.xiaomiev.com` | **行程、车辆、数字钥匙等核心业务接口** |
| `api.retail.xiaomiev.com` | 零售/营销、门店预约、地址搜索 |
| `cdsm.api.xiaomiev.com` | 隐私协议版本查询 |
| `account.xiaomi.com` / `api.account.xiaomi.com` | 小米账号登录与会话 |
| `car-app-sentry.d.xiaomi.net` | App 遥测/Sentry |
| `core.api.mijia.tech` | 米家/智能家居数据 |
| `tsmapi.pay.xiaomi.com` | 支付/STS 令牌 |
| `m.beehive.miui.com` / `atlas.nr.mi.com` | 小米统计/配置 |
| `*.amap.com` | 高德地图 SDK |
| `global-iuni.checktrustworthiness.com` | 设备/风控校验 |

## 三、行程相关端点

### 3.1 车辆列表

`POST /mobile/clientbusiness/IcccUserAuthService/getUserCarListV3`

响应关键结构：

```text
data.ownCarList[]:
  carId, carPlate, vin, encodeVin, carName, carModel, carType,
  version, otaVersion, currentCar, defaultCarMark, defaultCarMarkType,
  carViewImages[], coldTirePressure{kPa,bar,psi},
  supportConfig{hasTripSwitch}, vid, ...
data.authorizedCarList[]     # 授权车辆，本次为空
data.deliveryingCarList[]    # 交付中车辆，本次为空
```

> `vid` 是后续行程接口的车辆标识；`vin`、`carPlate` 属于敏感字段，未记录值。

### 3.2 行程列表（按天分组）

`POST /mobile/trip/list`

请求字段：

```text
vid: string
direction: number      # 观察到 1：返回从 beginDate 向前（更早）的日期
beginDate: string      # YYYYMMDD，如 20261127
```

响应结构：

```text
data[]:
  dayStr: string
  summary: { dayDrivingMileage: number, dayDrivingDuration: number }
  timeLineList[]:
    { startTime: number, endTime: number, tripId: string, eventType, date: string }
  carTripList[]:
    { tripId, tripStartTime, tripEndTime, drivingMileage, drivingDuration,
      startLocation, endLocation, remoteLocationSwitch }
```

> 单位（实测）：`drivingMileage` 为**米**，`drivingDuration` 为**毫秒**，
> `tripStartTime` / `tripEndTime` 为 **epoch 毫秒**；`dayDrivingMileage` /
> `dayDrivingDuration` 同样是米 / 毫秒。

一次请求返回若干天（可能只有 1 天）。已确认翻页规则：`beginDate=YYYYMMDD` 返回截至该日的一页；下一页使用 `beginDate = 该页第一天 - 1`，直到覆盖目标范围。

### 3.3 可查询月份

`POST /mobile/trip/queryTripMonths`

请求：`{ vid: string }`

响应：

```text
data.list[]:
  { year: string, months: string[] }
```

月份列表只包含该账号实际有数据的月份；更早的月份不会返回。当前月通常未列入月份列表，但 `trip/list` 可正常查询。

### 3.4 行程详情

`POST /mobile/trip/detail`

请求：`{ tripId: string, vid: string }`

响应关键字段：

```text
data:
  tripId, icccVid, userId,
  tripStartTime, tripEndTime, drivingDuration, drivingMileage,
  tripStartLongitude, tripStartLatitude, tripEndLongitude, tripEndLatitude,
  tripGpsType,
  tripStartLocation, tripEndLocation,
  avgSpeed, maxSpeed,
  drivingPerformance[], energyPerformance[],
  tripEnergyConsumption, totalPowerConsumption, idlePowerConsumption,
  powerMode, elecMileagePercent, hybridMileagePercent,
  noaMileage/noaDuration/... (本次为 null),
  lccAccMileage/... (本次为 null),
  createTime, updateTime,
  carViewImages[], sharePoster, sharePosterV2
```

- 详情里已经有起终点经纬度，但**不是完整轨迹**。
- 单位：`drivingMileage` 为米，`drivingDuration` 为毫秒，`tripStartTime`/`tripEndTime` 为时间字符串。
- 本次 `noa*`、`lcc*` 字段为 `null`，可能取决于车型/路段/是否开通。

### 3.5 GPS 轨迹

`POST /mobile/trip/track`

请求：`{ tripId: string, vid: string }`

响应：

```text
data:
  locationType: number
  locationTrack[]:
    { times: string, longitude: number, latitude: number }
```

- **这是本次最重要的确认**：服务端确实返回带时间戳的经纬度点，而不是地图渲染路线。
- 样本点数：短途十余点、长途上百点，随行程长度增加；具体采样间隔仍需按 `times` 首尾时间计算。
- 轨迹点数因行程而异，缺失轨迹只记覆盖率，不补造内容。
- 下一步评估：长行程的点间隔、轨迹与道路的贴合程度、是否存在长时间断点。

### 3.6 月度统计

`POST /mobile/trip/queryMonthStats`

请求：`{ vid: string, month: string }`

响应：

```text
data:
  commonStats { monthMileage, availDays }
  dayStats { dayMileages[]{date, mileage}, maxTripMileage, maxTripDuration }
  energyStats { totalEnergyConsumption, avgEnergyConsumption, ... }
  noaStats { adMileage, adDuration, hnoaMileage, cnoaMileage, ... }
```

> 单位：`monthMileage` 为**公里**（字符串），`dayMileages[].mileage` 为公里字符串，
> `maxTripDuration` 为**毫秒**；月份按 `Asia/Shanghai` 本地时区切分。

### 3.7 总览统计

抓包里出现过这个接口。当前采集不调用它，也不把它写入归档。

`POST /mobile/trip/dataPage`

请求：`{ vid: string }`

响应：

```text
data:
  owner, stat{carBindDays,totalMileage,carName,carModel,...},
  energyStat{...}, noaStat{...}, badge{...}, banners[]
```

## 四、认证与会话

认证依赖 App 会话 Cookie，名称包括 `serviceToken`、`iccc_app_api_serviceToken`、`iccc_app_api_slh`、`iccc_app_api_ph`、`cUserId`、`mobileId`、`ssecurity`、`xmuuid` 等；**值不在本文记录**。

- 服务端在响应 `Set-Cookie` 中轮换令牌。实测：捕获后约 **0.9 秒**内回放成功；约 1 分钟后的旧令牌返回 `401 Unauthorized`。
- 每个接口的请求头不同：`/mobile/trip/list` 包含 `x-emascurl-config-id`，其它接口可能没有；缺少正确的接口级请求头会失败。
- 成功码观察到 `0` 和 `200` 两种，均视为成功。
- 导出器因此必须：在新令牌产生后立即开始，并维护 Cookie Jar，每次响应后更新。

`cookie` / `authorization` 等字段的值被 addon 主动排除，本文不记录。

## 五、数据分类判断

| 数据类型 | 是否可获取 | 来源 |
| --- | --- | --- |
| 行程摘要 | ✅ | `/mobile/trip/list` |
| 行程详情（能耗、均速、最高速、起终点坐标） | ✅ | `/mobile/trip/detail` |
| GPS 轨迹点 | ✅（但可能抽稀） | `/mobile/trip/track` |
| 驾驶采样（高频速度序列） | ❓ 未发现独立接口 | 详情只有 `avgSpeed`、`maxSpeed` |
| 月度统计 | ✅，采集会写入 `month-stats/` | `/mobile/trip/queryMonthStats` |
| 行程总览 | 抓包见过，当前不采集 | `/mobile/trip/dataPage` |
| 历史月份清单 | ✅ | `/mobile/trip/queryTripMonths` |
| 充电记录 | ✅ 列表与月统计 | `/mobile/data-stats/charging/chargeList`、`queryMonths`、`queryMonthStats` |

## 六、待验证问题

1. ✅ 已确认：`beginDate=YYYYMMDD`，`direction=1`，下一页为 `first_day - 1`。
2. ✅ 已确认：可查询该账号实际有数据的月份，未发现更早数据；当月通过 `trip/list` 可查。
3. 🔶 部分确认：轨迹点数从个位数到上百点不等；采样间隔与是否抽稀仍需按 `times` 时间跨度计算。
4. ❓ `locationType` 的取值含义（真实 GPS / 简化线 / 路网匹配）。
5. ❓ 详情中 `noa*`、`lcc*` 在支持车型上的字段结构。
6. ❓ App 是否提供分享/导出，产物是图片、视频还是结构化文件。
7. ❓ 是否存在官方个人信息副本渠道，且包含行程与轨迹。

## 七、合规边界

- 这些是 **App 内部接口**，不是小米官方开放 API。接口可能随时变化。
- 不记录、不提交 Cookie/Token、VIN、车牌、精确坐标；本文只有字段名和类型。
- 当前仅实现本人会话的只读本地导出原型；在确认「正规授权且稳定的数据访问方式」之前，不扩展为长期/无人值守采集。
- 若 App 出现证书固定或接口拒绝访问，停止，不改包、不绕过。

## 八、充电记录（2026-11-30）

2026-11-27 的行程抓包没有充电接口。2026-11-30 在充电记录页重新抓包，主机仍是 `mobile.iccc.xiaomiev.com`。点开一条充电记录后没有出现新的请求。App 上能看到的内容就是列表项里的字段，没有单独的详情、功率/SOC 曲线或位置接口。

行程详情里的 `energyPerformance`、月统计里的 `energyStats` 仍是行驶能耗，不是充电记录。

### 8.1 可查询月份

`POST /mobile/data-stats/charging/queryMonths`

请求：`{ vid: string }`

响应：

```text
data:
  beginYear: string
  endYear: string
  beginMonth: string
  endMonth: string
```

`beginMonth` / `endMonth` 是月份数字字符串（本次为 `4` 到 `11`），不是列表用的 `YYYYMM`。`beginYear` / `endYear` 本次为 `2026`。

### 8.2 月统计

`POST /mobile/data-stats/charging/queryMonthStats`

请求：`{ vid: string, month: string }`

响应：

```text
data:
  headImg: string
  foldHeadImg: string
  totalChargeEnergy: string
  totalPrice: string
  totalAcEnergy: string
  totalDcEnergy: string
  dayDetails[]:
    { day: number, acEnergy, dcEnergy }
```

`acEnergy` / `dcEnergy` 在本次样本中为 `null`。电量和金额是字符串，单位尚未换算。

### 8.3 充电列表

`POST /mobile/data-stats/charging/chargeList`

请求：

```text
vid: string
direction: number
beginMonth: string
```

响应：每次观察到 `data` 里只有一个月。

```text
data[]:
  month: string
  count: number
  totalEnergy: string
  list[]:
    { startTime: number, energy: string, type: string,
      chargeId: string, duration: number, batteryEnergy: string }
```

四个问题的结论：

1. 游标已确认。`direction` 为 `1`，`beginMonth` 为 `YYYYMM`。请求哪个月，响应就是那一个月；下一页是上一个自然月（如 `202611` → `202610` → …）。某个月没有记录时继续向前，不把空月当成结束。
2. 稳定业务 ID 是 `chargeId`。
3. 详情、曲线、位置都不是独立接口。列表项就是 App 展示的全部字段。
4. 最早一条充电记录的日期由 `queryMonths` 决定，随账号而异；导出时原样保存，不用它推断车辆或账号信息。

`startTime` 实测为 13 位 epoch 毫秒。`energy`、`batteryEnergy`、月统计里的电量和金额保持接口原样字符串，不换算。`duration` 保持原样数字。

请求头包含 `x-emascurl-config-id`。导出必须使用该路径自己的请求头。不调用同一次抓包里出现的 `IcccCarControlService` 订阅或刷新接口。

## 九、导出器实现要点

代码位于 `src/platform/`、`src/domains/trip/` 和 `src/domains/charge/`。使用顺序见 [`docs/owner.md`](owner.md)。

- **新令牌启动**：`npm run collect:trip:fresh` 或 `npm run collect:charge:fresh` 等待对应页面产生新会话后立即开始。
- **Cookie Jar**：解析每个响应的 `Set-Cookie`，按 domain + path 维护，自动发送到后续请求。
- **接口级请求头**：调用方传入该路径抓到的头。行程域在 `/mobile/trip/*` 缺头时复用 `trip/list` 的头。
- **分页**：行程从今天所在月往前，`beginDate` 格式来自会话样本，下一页为 `first_day - 1`，直到月份接口给出的最早月份。充电按 `beginMonth=YYYYMM` 往前，直到 `queryMonths` 的起始月。
- **成功率**：`code === 0 || 200`。
- **限速**：350ms/请求；429/5xx 指数退避 3 次。
- **输出**：原始信封按车辆写入 `data/vehicles/<vid>/raw/trip/` 或 `raw/charge/`。`npm run project` 把每辆车的摘要重建进该目录的 `garage.db`。
- **失败处理**：401/403 时停止并提示重新捕获；不尝试绕过设备绑定或签名校验。