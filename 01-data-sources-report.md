# 数据源调研报告

**调研日期**: 2026-03-11
**调研人**: ai-betting-pm

---

## 1. 滚球数据 API 调研

### 1.1 API Football

**网站**: https://www.api-football.com/

**覆盖范围**:
- 全球足球联赛覆盖
- 提供实时比分、赛程、球队信息
- 支持 Widget 嵌入

**价格信息**:
- 提供免费版本（无需信用卡）
- 预付费订阅模式，支持 PayPal 和信用卡
- 订阅时长优惠：最高可享 -30% 折扣
- 具体价格层级需要进一步确认（网站未公开详细价格）

**特点**:
- 独特的 Dashboard 管理 API 和订阅
- 支持团队成员协作和 API 密钥管理
- 可设置 API 消耗警报
- 支持直接在 Dashboard 测试 API

**推荐度**: ⭐⭐⭐⭐ (待确认具体价格和实时性)

---

### 1.2 SportMonks

**网站**: https://www.sportmonks/

**覆盖范围**:
- 2,500+ 联赛覆盖
- 支持足球、板球、F1 等多种运动
- 提供实时数据、详细统计、赛程和球队信息

**价格信息**:
- 提供 14 天免费试用
- 提供永久免费选项
- 自称"affordable"（价格合理）
- 具体价格层级需要进一步确认

**特点**:
- 99.9% 正常运行时间
- 内部数据平台 + 全球球探团队验证数据
- 与高端数据合作伙伴合作
- 开发者友好文档和 24/7 客户支持
- 提供 Football Widget、Predictions、xG Data、Expected Lineups、Premium Odds Feed 等增值服务

**技术集成**:
- RESTful JSON API
- 支持多种编程语言 (Python, PHP, Go, Java 等)
- 文档地址：https://docs.sportmonks.com/v3/

**推荐度**: ⭐⭐⭐⭐⭐ (覆盖广、开发者友好、有 Odds Feed)

---

### 1.3 TheRundown

**网站**: https://therundown.io/

**备注**: 网站可访问，但需要进一步调研具体价格和 API 细节

**推荐度**: ⭐⭐⭐ (待深入调研)

---

## 2. 盘口数据 API 调研

### 2.1 The Odds API

**网站**: https://the-odds-api.com/

**覆盖范围**:
- 70+ 运动项目
- 40+ 博彩公司
- 全球覆盖：美国、英国、欧洲、澳洲博彩公司

**博彩公司覆盖**:
- **美国**: DraftKings, FanDuel, BetMGM, Caesars, Bovada, MyBookie.ag 等
- **英国**: Unibet, William Hill, Ladbrokes, Betfair, Bet Victor, Paddy Power 等
- **欧洲**: 1xBet, Pinnacle, Betfair, Unibet 等
- **澳洲**: Sportsbet, TAB, Neds, Ladbrokes, Betfair, Unibet 等

**运动覆盖**:
- 足球：EPL, EFL Championship, Bundesliga, UEFA Europa & Champions League, Serie A, La Liga, Brasileirão, Ligue 1 等
- 美式足球、篮球、棒球、冰球、板球、橄榄球、高尔夫、网球等

**投注市场**:
- 胜负 (head-to-head/moneyline)
- 让分 (point spreads/handicap)
- 大小球 (totals/over/under)
- 冠军/ Futures (outrights)
- 球员 props (部分运动和博彩公司)

**价格方案**:

| 方案 | 价格/月 | 额度 | 特点 |
|------|---------|------|------|
| Starter | FREE | 500 credits | 所有运动、大部分博彩公司、所有投注市场、历史赔率 |
| 20K | $30 USD | 20,000 credits | 所有运动、所有博彩公司、所有投注市场、历史赔率 |
| 100K | $59 USD | 100,000 credits | 同上 |
| 5M | $119 USD | 5M credits | 同上 |
| 15M | $249 USD | 15M credits | 同上 |

**特点**:
- 自 2017 年运营，总部位于澳大利亚墨尔本
- JSON 格式 API
- 支持十进制和美式赔率格式
- 提供 Google Sheets 和 Excel 插件
- 提供网站 Widget（可自定义联盟链接变现）
- 提供历史赔率 API（可追溯至 2020 年）
- 提供比分和结果 API

**推荐度**: ⭐⭐⭐⭐⭐ (价格透明、覆盖广、适合初创)

---

### 2.2 Odds Portal

**网站**: https://www.oddsportal.com/

**特点**:
- 赔率比较平台
- 20+ 运动项目
- 提供实时赔率、 live scores
- 提供投注工具：Dropping Odds, Value Bets, Sure Bets, Bet Calculator
- 移动端友好

**备注**: 主要是 C 端平台，需要确认是否提供 API 服务

**推荐度**: ⭐⭐ (需确认 API 可用性)

---

### 2.3 BetRadar

**备注**: 需要进一步调研（知名博彩数据供应商，但价格可能较高）

**推荐度**: ⭐⭐⭐ (待调研，可能适合企业级)

---

## 3. 数据源对比总结

| 数据源 | 类型 | 覆盖联赛 | 更新频率 | 价格/月 (USD) | 限制 | 推荐度 |
|--------|------|----------|----------|---------------|------|--------|
| API Football | 滚球数据 | 全球足球 | 实时 | 待确认 | 待确认 | ⭐⭐⭐⭐ |
| SportMonks | 滚球数据+赔率 | 2,500+ 联赛 | 实时 (99.9% uptime) | 待确认 (有免费版) | 待确认 | ⭐⭐⭐⭐⭐ |
| The Odds API | 赔率数据 | 70+ 运动，40+ 博彩公司 | 实时 | $0-$249 | 按 credits 计费 | ⭐⭐⭐⭐⭐ |
| TheRundown | 滚球数据 | 待确认 | 待确认 | 待确认 | 待确认 | ⭐⭐⭐ |
| Odds Portal | 赔率比较 | 20+ 运动 | 实时 | 待确认 (可能无 API) | C 端平台 | ⭐⭐ |
| BetRadar | 赔率数据 | 全球 | 实时 | 待确认 (企业级) | 待确认 | ⭐⭐⭐ |

---

## 4. 推荐方案

### 方案 A: 经济型初创方案
- **滚球数据**: SportMonks (免费版或入门版)
- **赔率数据**: The Odds API (20K 方案，$30/月)
- **月度成本**: ~$30-100 USD
- **适用阶段**: MVP/验证期

### 方案 B: 专业型方案
- **滚球数据**: SportMonks (专业版)
- **赔率数据**: The Odds API (100K 方案，$59/月)
- **月度成本**: ~$100-300 USD
- **适用阶段**: 成长期

### 方案 C: 企业级方案
- **滚球数据**: API Football + SportMonks (双源备份)
- **赔率数据**: The Odds API (5M+ 方案) + BetRadar
- **月度成本**: ~$500+ USD
- **适用阶段**: 规模化运营

---

## 5. 下一步行动

- [ ] 注册 SportMonks 免费试用，测试 API 质量和实时性
- [ ] 注册 The Odds API 免费账户，测试赔率数据覆盖
- [ ] 联系 API Football 获取详细价格信息
- [ ] 调研 BetRadar 企业方案价格
- [ ] 测试各 API 的响应速度和稳定性

---

**备注**: 由于 web_search 功能暂时不可用（缺少 Brave API 密钥），部分信息需要进一步手动调研确认。
