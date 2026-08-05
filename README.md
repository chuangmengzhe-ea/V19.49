# V19.49
//+------------------------------------------------------------------+
//|                                                 AurumPrime_v19.49.mq5 |
//|                    Aurum Sovereign v19.49 "Aurum Prime"             |
//|  完整心智的数字生命体 — 多角色协同 + 多周期分层 + 蜂群智能            |
//|  Plan C 格位引擎 + 100种交易语言 + 58种策略 + 50个智能体            |
//+------------------------------------------------------------------+
#property copyright "Aurum Sovereign"
#property version   "19.49"
#property description "Aurum Sovereign v19.49 — Aurum Prime"
#property description "完整心智的数字生命体 | 多角色协同 | 多周期分层 | 蜂群智能"
#property description "宪法核心: Plan C 86格 + 一单一结算 + 仓位主权"

#include <Trade/Trade.mqh>

//+------------------------------------------------------------------+
//| 输入参数区 — 按功能分组                                         |
//+------------------------------------------------------------------+
input double   InpInitialCapital = 400.0;           // 初始本金
input int      InpLeverage = 500;                   // 杠杆倍数
input double   InpMinLot = 0.01;                    // 最小手数
input double   InpMaxLotPerOrder = 10.0;            // 单笔最大手数
input bool     InpEnableSplitOrder = false;         // 启用拆单
input int      InpStartLevel = 2;                   // 起始格位
input double   InpTargetNetProfit_Points = 350;     // 目标净盈利点数
input int      InpExtensionStep = 128;              // 扩展步长
input int      InpExtCoolingOrders = 100;           // 冷却订单数
input int      InpExtCoolingDays = 7;               // 冷却天数
input bool     InpEnableLowCapital = true;          // 启用低资本保护
input double   InpLowCapitalThreshold = 50.0;       // 低资本阈值
input bool     InpEnableNewsFilter = true;          // 启用新闻过滤
input int      InpNewsBeforeMinutes = 15;           // 新闻前禁开分钟
input int      InpNewsAfterMinutes = 15;            // 新闻后禁开分钟
input bool     InpEnableDayLossFilter = false;      // 启用日亏损熔断
input double   InpDayLossThreshold = 10.0;          // 日亏损阈值
input int      InpDayLossPauseDays = 1;             // 暂停天数
input bool     InpEnableBlackSwan = true;           // 启用黑天鹅防御
input double   InpMaxSpread = 80.0;                 // 最大点差
input double   InpEquityDropPercent = 20.0;         // 净值急跌百分比
input double   InpMinMarginLevel = 200.0;           // 最低保证金水平
input int      InpSwanCoolDownMinutes = 60;         // 黑天鹅冷却分钟
input bool     InpEnableVolFilter = false;          // 启用波动率过滤
input double   InpVolATRRatio = 2.5;                // 波动率ATR比率
input bool     InpEnableFalseBreakFilter = false;   // 启用假突破过滤
input int      InpFalseBreakCoolDown = 30;          // 假突破冷却(秒)
input int      InpFalseBreakCoolDown_Level6Plus = 30;
input int      InpFalseBreakCoolDown_Level4To5 = 10;
input int      InpFalseBreakCoolDown_Level1To3 = 0;
input int      InpConsecutiveLossLimit_Start = 3;   // 启动阶段连亏上限
input int      InpConsecutiveLossLimit_Normal = 2;  // 正常阶段连亏上限
input int      InpConsecutiveLossPauseCount = 4;    // 连亏暂停次数
input int      InpConsecutiveLossPauseMinutes = 120;// 连亏暂停分钟
input bool     InpEnableFridayClose = true;         // 启用周五清仓
input int      InpFridayCloseHour = 20;             // 周五清仓时间(平台时间)
input bool     InpFridayLatePolicy = true;          // 启用周五尾盘紧缩
input int      InpFridayLateHour = 3;               // 尾盘紧缩开始(UTC)
input double   InpFridayLateSLMultiplier = 1.30;    // 尾盘止损倍数
input double   InpFridayLateTPMultiplier = 0.80;    // 尾盘止盈倍数
input int      InpFridayLateMaxGrid = 2;            // 尾盘最大格位
input bool     InpEnableMondayWait = true;          // 启用周一等待
input int      InpMondayWaitMinutes = 15;           // 周一等待分钟
input bool     InpEnableTrendGate = true;           // 启用趋势门控
input int      InpTrendMAPeriod = 50;               // 趋势MA周期
input ENUM_TIMEFRAMES InpTrendTF = PERIOD_M5;       // 趋势时间框架
input bool     InpH4TrendLockFlip = true;           // H4趋势锁定翻转
input int      InpH4TrendLockMA_Period = 200;       // H4趋势锁定MA周期
input ENUM_MA_METHOD InpH4TrendLockMA_Method = MODE_EMA;
input double   InpH4TrendLockThreshold = 50;        // H4趋势锁定阈值
input bool     InpEnableDirectionDrift = true;      // 启用方向漂移检测
input int      InpDirectionConfirmWins = 2;         // 方向确认胜场
input bool     InpEnableM15Confirm = true;          // 启用M15确认
input bool     InpEnableH1Confirm  = true;          // 启用H1确认
input double   InpVolumeRatio = 1.5;                // 成交量比率
input double   InpVolFilterRatio = 1.5;             // 成交量过滤比率
input bool     InpEnableRangeClose = false;         // 启用区间止盈
input int      InpRangeCloseTP = 80;                // 区间止盈点数
input int      InpRangeCloseSL = 50;                // 区间止损点数
input int      InpRangeCloseDeviation = 1;          // 区间偏差
input double   InpATRAdjustRatioLow = 3.0;          // ATR调整低比率
input double   InpATRAdjustedStopLevel = 300;       // ATR调整止损水平
input int      InpFilterVerifyBars = 10;            // 过滤验证K线数
input double   InpFilterVerifyPoints = 3.0;         // 过滤验证点数
input double   InpFilterThresholdMin = 1.8;         // 过滤最小阈值
input int      InpFilterConsecWeeks = 4;            // 过滤连续周数
input double   InpFilterWinRateUp = 50.0;           // 过滤胜率上限
input double   InpFilterWinRateDown = 40.0;         // 过滤胜率下限
input bool     InpEnableAutoGate = true;            // 启用自动门控
input bool     InpEnableAdaptiveMatrix = false;     // 启用自适应矩阵
input int      InpMatrixLearningDays = 14;          // 矩阵学习天数
input int      InpMatrixCooldownDays = 7;           // 矩阵冷却天数
input bool     InpEnablePendingAdjust = true;       // 启用挂单调整
input bool     InpAmbushStopFuse = true;            // 启用回马枪熔断
input int      InpAmbushFuseCooldownMin = 60;       // 回马枪冷却分钟
input double   InpLock1_WickBodyRatio = 2.5;        // 影体比阈值
input int      InpLock2_MomentumBars = 3;           // 动量K线数
input int      InpLock3_BarMinAgeSec = 45;          // K线最小年龄(秒)
input bool     InpEnableSignalG = true;             // 启用信号G
input int      InpSignalG_BBPeriod = 20;            // 布林带周期
input double   InpSignalG_BBDeviation = 2.0;        // 布林带偏差
input int      InpSignalG_CompressionBars = 8;      // 压缩K线数
input double   InpSignalG_WidthPercentile = 20;     // 宽度百分位
input double   InpSignalG_TPRatio = 2.0;            // 止盈比率
input double   InpSignalG_SLRatio = 0.8;            // 止损比率
input int      InpSignalG_RetestMode = 0;           // 回测模式
input double   InpSignalG_RetestZonePoints = 5.0;   // 回测区域点数
input int      InpSignalG_RetestMaxAgeMin = 60;     // 回测最大年龄(分)
input int      InpSignalG_RetestMaxAdds = 1;        // 回测最大加仓
input bool     InpSignalG_RetestCloseConfirm = true;// 回测收盘确认
input bool     InpAISignalArbitration = false;      // 启用AI信号仲裁
input double   InpArbWinRateWeight = 0.50;          // 胜率权重
input double   InpArbRRWeight = 0.30;               // 盈亏比权重
input double   InpArbFreqPenaltyWeight = 0.20;      // 频率惩罚权重
input int      InpArbMinWindowTrades = 10;          // 最小窗口交易数
input double   InpArbMinScore = 35.0;               // 最小得分
input double   InpArbFreqThreshold = 0.25;          // 频率阈值
input bool     InpEnableKeyLevelSystem = true;      // 启用关键位系统
input bool     InpEnableKeyLevelConfirm = true;     // 启用关键位确认
input bool     InpEnableRangeGridFreeze = true;     // 启用区间网格冻结
input bool     InpEnableTPProximity = true;         // 启用TP逼近保护
input bool     InpEnableDXYFilter = true;           // 启用DXY过滤
input double   InpDXYThreshold = 0.30;              // DXY阈值
input bool     InpEnableEvolution = true;           // 启用进化
input int      InpEvolutionInterval = 50;           // 进化间隔(笔)
input bool     InpEnableVirtualStats = false;       // 启用虚拟统计
input bool     InpSessionAware = false;             // 启用时段感知
input double   InpAsianThresholdBoost = 0.30;       // 亚洲阈值提升
input double   InpUSTailThresholdBoost = 0.15;      // 美国尾盘阈值提升
input int      InpEmergencyRange = 20;              // 应急范围(点)
input int      InpEmergencyCoolDown = 30;           // 应急冷却(秒)
input double   InpNetWorthLossPercent = 1.0;        // 净值亏损百分比
input double   InpSpreadRatioDowngrade = 1.5;       // 点差降级比率
input double   InpSpreadRatioUpgrade = 1.0;         // 点差升级比率
input double   InpSpreadDowngradeStopLevel = 4.0;   // 点差降级止损水平
input double   InpDoubleRollbackRatio = 0.8;        // 倍增回滚比率
input int      InpMaxHoldMinutes = 360;             // 最大持仓分钟
input int      InpHeartbeatMinutes = 5;             // 心跳间隔(分)
input int      InpCloseCooldownSeconds = 10;        // 平仓冷却(秒)
input bool     InpEnableLatencyMonitor = true;      // 启用延迟监控
input bool     InpSignalShareStats = true;          // 启用信号统计共享
input bool     InpFalseBreakPreFilter = true;       // 启用假突破预过滤
input double   InpStartProtectCapital = 1000.0;     // 起始保护资金
input int      InpMaxWeeklyFalseBreak = 3;          // 每周最大假突破次数
input bool     InpEnablePrimeModules = true;        // 启用Prime增强模块
input bool     InpEnableMultiPeriodAnalysis = true; // 启用多周期分层分析
input bool     InpEnableSwarmIntelligence = true;   // 启用蜂群智能
input int      InpSwarmAgentCount = 50;             // 蜂群智能体数量
input bool     InpEnablePatternAnalyst = true;      // 启用首席形态分析师
input bool     InpEnableBoxAnalyst = true;          // 启用首席箱体分析师
input bool     InpEnableNarrativeEngine = true;     // 启用自我叙事引擎
input bool     InpEnableTraumaMemory = true;        // 启用创伤记忆
input bool     InpEnableDeathAwareness = true;      // 启用死亡意识
input bool     InpEnableSurvivalPredictor = true;   // 启用生存预测
input bool     InpEnableMetaLearning = true;        // 启用元学习引擎
input bool     InpEnableMentorship = true;          // 启用师徒传承
input bool     InpEnableCuriosityEngine = true;     // 启用好奇心引擎
input bool     InpEnableEthicsCommittee = true;     // 启用伦理委员会
input bool     InpEnablePersistenceSystem = true;   // 启用四层持久化
input bool     InpEnablePartnerDisplay = true;      // 启用合伙人全息面板

//+------------------------------------------------------------------+
//| 宏定义                                                           |
//+------------------------------------------------------------------+
#define PLAN_C_SIZE 86
#define MAX_EXTENDED_LEVELS 1
#define DIRECTION_NONE 0
#define DIRECTION_BUY 1
#define DIRECTION_SELL -1
#define STATE_NORMAL 0x0000
#define AURUM_VERSION_MAJOR 19
#define AURUM_VERSION_MINOR 49
#define AURUM_VERSION_STRING "19.49 Prime"
#define DIR_UP 1
#define DIR_DOWN -1
#define DIR_FLAT 0
#define STRENGTH_STRONG 2
#define STRENGTH_WEAK 1
#define STRENGTH_NONE 0
#define POS_INSIDE 0
#define POS_EDGE 1
#define POS_FAR 2
#define VOL_EXTREME 4
#define VOL_HIGH 3
#define VOL_NORMAL 2
#define VOL_LOW 1
#define VOL_DEAD 0
#define MARKET_TREND_STRONG 0
#define MARKET_TREND_WEAK 1
#define MARKET_RANGE 2
#define MARKET_REVERSAL 3
#define MARKET_NOISE 4
#define MARKET_BOX 5
#define MARKET_UNKNOWN 6
#define STRESS_NORMAL 0
#define STRESS_CAUTION 1
#define STRESS_ALERT 2
#define STRESS_CRITICAL 3
#define FUSE_NONE 0
#define FUSE_CHANNEL 1
#define FUSE_SYSTEM 2
#define DEADLOCK_NONE 0
#define DEADLOCK_CONSENSUS 1
#define DEADLOCK_INFO_GAP 2
#define DEADLOCK_SYSTEMIC 3
#define DEADLOCK_SURVIVAL 4
#define MEMORY_TIER_CORE 0
#define MEMORY_TIER_LONG 1
#define MEMORY_TIER_NARR 2
#define MEMORY_TIER_GENE 3
#define STRATEGY_ACTIVE 0
#define STRATEGY_OBSERVE 1
#define STRATEGY_RETIRED 2
#define STRATEGY_CANDIDATE 3
#define NARRATIVE_DAILY 0
#define NARRATIVE_WEEKLY 1
#define NARRATIVE_MONTHLY 2
#define NARRATIVE_LIFECYCLE 3
#define NARRATIVE_TRAUMA 4
#define NARRATIVE_BREAKTHRU 5
#define DIAG_WIN "WIN"
#define DIAG_DIRECTION_WRONG "DIR_WRONG"
#define DIAG_ENTRY_TOO_EARLY "ENTRY_EARLY"
#define DIAG_FAKE_KEYLEVEL "FAKE_KEY"
#define DIAG_NEWS_WHIPSAW "NEWS_WHIP"
#define DIAG_RANGE_MIDDLE "RANGE_MID"
#define DIAG_TP_TOO_FAR "TP_FAR"
#define DIAG_SLIPPAGE "SLIP"
#define DIAG_RANDOM_NOISE "RANDOM"
#define DIAG_DXY_AGAINST "DXY_AGAINST"
#define DIAG_LATE_FRIDAY "LATE_FRI"
#define DIAG_PATTERN_FAIL "PATTERN_FAIL"
#define DIAG_BOX_BREAKOUT "BOX_BREAKOUT"
#define DIAG_DEADLOCK "DEADLOCK"
#define DIAG_SURVIVAL_MODE "SURVIVAL_MODE"
#define SIGNAL_STATS_WINDOW 100
#define SIGNAL_WINDOW_SIZE_V2 50
#define MAX_KEY_LEVELS 120
#define MEMORY_SIZE 200
#define VERSION_NUMBER 80
#define REJECT_LOG_SIZE 10
#define CLUSTER_WINDOW 6
#define CLUSTER_PRICE_RANGE 12.0
#define RECENT_TRADES_SIZE 10
#define MAX_AGENTS 50
#define MAX_STRATEGIES 58
#define MAX_TRADING_LANGUAGES 100
#define MAX_PATTERNS 35
#define MAX_NARRATIVE_ENTRIES 365

//+------------------------------------------------------------------+
//| 枚举与结构体                                                     |
//+------------------------------------------------------------------+
enum ENUM_KEYLEVEL_TYPE { TYPE_SUPPORT = 0, TYPE_RESISTANCE = 1, TYPE_PIVOT = 2 };
enum ENUM_KEYLEVEL_TIMEFRAME { TF_DAILY = PERIOD_D1, TF_H4 = PERIOD_H4, TF_H1 = PERIOD_H1, TF_M30 = PERIOD_M30, TF_M15 = PERIOD_M15, TF_SPECIAL = 99 };
enum ENUM_KEYLEVEL_STRENGTH { STRENGTH_NORMAL = 0, STRENGTH_MULTI = 1, STRENGTH_ROUND = 2, STRENGTH_FIBO = 2, STRENGTH_DAILY = 3 };
enum ENUM_MARKET_REGIME { REGIME_STRONG_TREND = 0, REGIME_WEAK_TREND = 1, REGIME_RANGING = 2, REGIME_TRANSITION = 3, REGIME_NOISY = 4 };
enum ENUM_VOLATILITY_LEVEL { ENUM_VOL_LOW = 0, ENUM_VOL_NORMAL = 1, ENUM_VOL_HIGH = 2, ENUM_VOL_EXTREME = 3 };
enum ENUM_SESSION { SESSION_ASIA = 0, SESSION_LONDON = 1, SESSION_NY = 2, SESSION_LATE = 3 };
enum ENUM_MULTI_PERIOD { PERIOD_M5_IDX = 0, PERIOD_M15_IDX = 1, PERIOD_H1_IDX = 2, PERIOD_H4_IDX = 3, PERIOD_D1_IDX = 4 };
enum ENUM_BOX_TYPE { BOX_ACCUMULATION = 0, BOX_DISTRIBUTION = 1, BOX_NEUTRAL = 2, BOX_CONTRACTING = 3, BOX_EXPANDING = 4 };
enum ENUM_BOX_STAGE { BOX_FORMING = 0, BOX_STABLE = 1, BOX_CONTRACTING_STAGE = 2, BOX_FAKE_BREAKOUT = 3, BOX_REAL_BREAKOUT = 4 };
enum ENUM_PATTERN_TYPE { PATTERN_NONE = 0, PATTERN_HEAD_SHOULDER_TOP = 1, PATTERN_HEAD_SHOULDER_BOTTOM = 2, PATTERN_DOUBLE_TOP = 3, PATTERN_DOUBLE_BOTTOM = 4, PATTERN_TRIPLE_TOP = 5, PATTERN_TRIPLE_BOTTOM = 6, PATTERN_ASCENDING_TRIANGLE = 7, PATTERN_DESCENDING_TRIANGLE = 8, PATTERN_SYMMETRIC_TRIANGLE = 9, PATTERN_BULL_FLAG = 10, PATTERN_BEAR_FLAG = 11, PATTERN_WEDGE = 12, PATTERN_RECTANGLE = 13, PATTERN_CUP_HANDLE = 14, PATTERN_ROUNDING_TOP = 15, PATTERN_ROUNDING_BOTTOM = 16 };
enum ENUM_NARRATIVE_TYPE { NARRATIVE_DAILY_REFLECTION = 0, NARRATIVE_WEEKLY_REPORT = 1, NARRATIVE_MONTHLY_REVIEW = 2, NARRATIVE_TRAUMA_EVENT = 3, NARRATIVE_BREAKTHROUGH = 4, NARRATIVE_LIFE_MILESTONE = 5, NARRATIVE_ERROR_CONFESSION = 6 };
enum ENUM_DEADLOCK_TYPE { DEADLOCK_CONSENSUS_FAIL = 0, DEADLOCK_INFO_INCOMPLETE = 1, DEADLOCK_MODULE_UNRESPONSIVE = 2, DEADLOCK_SURVIVAL_LOCKDOWN = 3, DEADLOCK_PATTERN_PARADOX = 4 };

struct AurumPulse { double regime, stability, bias, optimalSL, optimalTPx, urgency, confidence, reversal; double trendRaw, structRaw, volRaw, momRaw, revRaw; datetime computeTime; int activeEngines, conflictFlags; double regimePersistence, environmentScore; };
struct MarketFingerprint { int directionM5, directionM15, directionM30, directionH1, directionH4; double strengthM5, strengthM15, strengthM30, strengthH1, strengthH4; int positionM15, positionH1, positionH4; double volatilityM5, volatilityH1; double volumeRatioM5; int volumeState; int structDensityM15, structDensityH1; double distToNearestSupport, distToNearestResistance; double trendAlignment, strengthComposite, positionScore, volatilityScore; double paradoxScore; int paradoxType; bool isParadox; double paradoxDetail[4]; double infoIntegrity; datetime computeTime; };
struct MultiPeriodProfile { struct PeriodView { int trendDirection; double trendStrength; int patternType; double patternConfidence, patternProgress; int boxType, boxStage; double boxUpper, boxLower, boxMid; bool isRanging; double oscillationScore; bool isActive; }; PeriodView views[5]; double directionConsensus; int consensusLevel; bool isMultiPeriodAligned; string summaryLabel; datetime computeTime; };
struct StateMachineOutput { int recommendedAction, recommendedDirection; double recommendedEntryZone, recommendedSL, recommendedTP, confidence; string actionReason, riskNote; double selfConfidence; bool isFamiliarPattern; double historicalWinRate; string rejectDetails; bool isDeadlock; int deadlockType; };
struct SwarmAgent { int id; double params[20]; double fitness; int votesCorrect, votesTotal; double winRate; double preferredActions[6]; int preferredLanguages[10]; bool isActive, isMentor; int generation; datetime birthTime; };
struct SwarmVoteResult { int actionVotes[6], directionVotes[3], totalVoters, winningAction, winningDirection; double consensusRatio; bool isConsensusReached; double avgConfidence; int dissentCount; string dissentReason; };
struct StrategyComponent { string name; int id, status; double recentWinRate, recentProfitFactor; int totalTrades, wins; double weight, contribution; int bestRegime; datetime lastEvaluation; };
struct StrategyFitnessEntry { int strategyID, marketRegime; double winRate, avgRR; int sampleCount; double fitnessScore; datetime lastUpdate; };
struct TraumaEntry { datetime eventTime; double lossAmount, lossPercent; MarketFingerprint marketState; int actionTaken, direction; string rootCause; int similarityCount; bool isActive; datetime expiryTime; };
struct NarrativeEntry { datetime timestamp; int narrativeType; string title, content, lessons; double emotionalTone; int relatedTrades[5]; };
struct DefenseState { bool pendingOrderFuse[3]; int pendingFailCount[3]; datetime pendingFuseUntil[3]; bool marketOrderCooldown; int marketOrderFailCount; datetime marketOrderCooldownUntil; int systemFuseLevel; datetime systemFuseUntil; };
struct DeadlockRecord { datetime time; int deadlockType; string description, resolution; double resolutionTime; bool wasAutoResolved; };
struct CoreState { int planC_Levels[PLAN_C_SIZE]; int currentLevel; double baseLot, initialCapital, accountSurvivalIndex; int consecutiveLosses, totalOrders, winOrders, lossOrders; double totalProfit, maxDrawdown; datetime lastUpdate; int checksum; };
struct GeneticCore { int versionMajor, versionMinor; datetime exportTime; double bestAgentParams[MAX_AGENTS][20]; int bestStrategyWeights[MAX_STRATEGIES]; double coreFingerprintCentroids[10][20]; TraumaEntry criticalTraumas[10]; double survivalThresholds[5]; string lessonsLearned[20]; int checksum; };
struct SessionFlow { double directionBias, confidenceMul, lotMul, urgencyBias; bool allowTrade, allowTrendOnly, allowReversalOnly; string sessionName, strategy; };
struct EntryDecision { bool shouldEnter; int method; double entryPrice, sl, tp, lotMultiplier; int expiryBars, structLevel; double confidence; string reason; };
struct CandleQuality { double score; bool isFalseBreak, isDoji, isMomentumCandle; double shadowRatio, closePosition, bodyPercent; string description; CandleQuality() : score(50), isFalseBreak(false), isDoji(false), isMomentumCandle(false), shadowRatio(0), closePosition(0.5), bodyPercent(0), description("") {} CandleQuality(const CandleQuality &s) { score=s.score; isFalseBreak=s.isFalseBreak; isDoji=s.isDoji; isMomentumCandle=s.isMomentumCandle; shadowRatio=s.shadowRatio; closePosition=s.closePosition; bodyPercent=s.bodyPercent; description=s.description; } void operator=(const CandleQuality &s) { score=s.score; isFalseBreak=s.isFalseBreak; isDoji=s.isDoji; isMomentumCandle=s.isMomentumCandle; shadowRatio=s.shadowRatio; closePosition=s.closePosition; bodyPercent=s.bodyPercent; description=s.description; } };
struct FibonacciLevel { double price, ratio; int strength; bool isConfluence; };
struct FilterStats { int passedCount, filteredCount, filteredWinCount, consecWeeksAbove50; double weeklyWinRate, currentThreshold; };
struct VirtualPosition { int id, sigType, direction, result; double entryPrice, tpPrice, slPrice; datetime entryTime, closeTime; bool active; };
struct SignalStats { int triggers, wins, losses; double totalWinPips, totalLossPips; };
struct RealSignalStats { string name; int trades, wins, losses; double totalProfit, totalLoss; };
struct SignalWindowNode { bool isWin; double rrAchieved, slPrice, entryPrice, exitPrice; int direction; datetime entryTime; };
struct SignalStatsV2 { int totalCount, totalWins, windowIndex, windowCount, windowWins, windowConsecutiveLosses; double totalNetPnL, totalRRSum, windowWinRate, windowAvgRR; SignalWindowNode window[SIGNAL_WINDOW_SIZE_V2]; int sessionCount[5], sessionWins[5], recentHourCount; double sessionNetPnL[5]; datetime recentHourReset, lastEntryTime; };
struct KeyLevel { double price; int type, timeframe, strength, tests; datetime formedAt, firstTouchTime, confirmedTime; bool active, ranged, confirmed; double lastTouchPrice; int touchDirection, touchCount; };
struct TradeHistoryRecord { bool isWin; int session, signalIdx; double pnl; };
struct SLRecord { ulong ticket; double slPrice; datetime entryTime; int signalIdx; };
struct MarketSnapshot { ENUM_MARKET_REGIME regime; ENUM_VOLATILITY_LEVEL volatility; ENUM_SESSION session; int h4Direction, h4Strength, dxyAlignment, keyLevelDensity; double atrPercentile, currentATR, dayRange, rangeHigh, rangeLow, rangeWidth; int trendMomentum; double bid, ask; datetime timestamp; };
struct TradeMemory { ulong ticket; datetime openTime, closeTime; ENUM_MARKET_REGIME regime; ENUM_VOLATILITY_LEVEL volatility; ENUM_SESSION session; int h4Direction, h4Strength, direction, channel, gridLevel; double entryPrice, slPrice, tpPrice, lot, profit; int result; string diagTag; bool priceHitTP; int barsToTP; double maxFavorable, maxAdverse; };
struct DecisionScores { int directionConfidence, trendWillingness, fastWillingness, rangeWillingness, ambushWillingness, aggressiveness; double lotMultiplier; bool usePending; };
struct EvolutionState { double signalWeight[7]; int trendConfidence, fastConfidence, rangeConfidence, ambushConfidence; int sessionChannelPref[4][4]; double gridAggressionCurve[PLAN_C_SIZE]; int totalEvolutions; datetime lastEvolution; };
struct TradeJournalEntry { ulong ticket; datetime openTime; int direction; double entryPrice, slPrice, tpPrice, lotSize, slDistanceDollars, maxFloatingProfit; datetime maxProfitTime; double regimePeak, regimeSum; int regimeSampleCount, stage2TriggerCount; bool stage3Triggered, stage4Triggered, active; int channelID; double entryStressIndex; int entryMarketState; };
struct RejectRecord { datetime time; string reason; int direction, channelID; double bias, regime; };
struct EngineDailyRecord { datetime date; int totalTrades; double trendAcc, structAcc, volAcc, momAcc, revAcc; double trendPnL, structPnL, volPnL, momPnL, revPnL; };
struct TradeRecord { datetime openTime, closeTime; int direction; double entryPrice, exitPrice, profit, sl, tp; int entryMethod; bool isWin; double entryRegime, entryBias, entryConf, entryRev, exitRegime, exitBias, exitConf, exitRev; string blockReason; int channelID; };
struct EngineStats { int directionCorrect, directionTotal; double profitContribution; int totalTrades; };
struct TickSeq { double bid[10], ask[10], volume[10]; int count; };
struct KeyLevelFatigue { double price; int touchCount; double lastReactionSpeed, avgReactionSpeed, lastPenetrationDepth; datetime firstTouch, lastTouch; double fatigue; };
struct LimitOrderLog { datetime placed; int direction; double targetPrice, closestPrice; int expiryBars; bool filled; string outcome; };
struct SessionStats { int trades, wins; double profit; };
struct TradingLanguage { int id; string name; int category; string description; bool isActive; double baseWeight, currentWeight; };
struct StrategyTemplate { int id; string name; int layer, primaryAction; int requiredLanguages[5]; double baseWeight, currentWeight; int status, totalTrades, wins; double avgRR, profitFactor; };

//+------------------------------------------------------------------+
//| CAurumPulse 类 (五引擎融合)                                      |
//+------------------------------------------------------------------+
class CAurumPulse {
private:
   string m_symbol;
   ENUM_TIMEFRAMES m_tf;
   int hADX_M5, hADX_M15, hADX_M30;
   int hRSI_M5, hRSI_M15, hRSI_M30;
   int hMACD_M5, hMACD_M15, hMACD_M30;
   int hBands_M15;
   int hATR_M1, hATR_M5, hATR_M15;
   int hMA50_M5, hMA50_M15, hMA50_M30;
   int hMA200_H4;
   double m_adx5[3], m_adx15[3], m_adx30[3];
   double m_rsi5[1], m_rsi15[1], m_rsi30[1];
   double m_macd5[2], m_macd15[2], m_macd30[2];
   double m_bb15[3];
   double m_atr1[1], m_atr5[1], m_atr15[1];
   double m_ma50_5[1], m_ma50_15[1], m_ma50_30[1];
   double m_ma200_h4[1];
   MqlRates m_rates5[100], m_rates15[60], m_rates30[40];
   AurumPulse m_prevPulse;
   datetime m_lastCompute;
   double m_weightTrend, m_weightStruct, m_weightVol, m_weightMom, m_weightRev;
   int m_regimeBarCount;
   double m_prevRegime;
   double m_recentExpectations[20];
   int m_recentIdx;
   double m_cacheSwingHigh[10], m_cacheSwingLow[10];
   int m_cacheSwingCount;
   datetime m_cacheSwingTime;
   bool RefreshData();
   double ComputeEngine1_Trend();
   double ComputeEngine2_Structure();
   double ComputeEngine3_Volatility();
   double ComputeEngine4_Momentum();
   double ComputeEngine5_Reversal();
   void UpdateDynamicWeights(double,double,double,double,double);
   void DetectConflicts(AurumPulse&);
   double ComputeRegimePersistence(double);
   double ComputeOptimalSL(double,double);
   double ComputeOptimalTPx(double,double);
   double ComputeUrgency(double,double,double);
   double ComputeConfidence(AurumPulse&);
   double ComputeStability(AurumPulse&);
   double ComputeEnvironmentScore();
   double HiguchiFD(MqlRates&[],int,int);
   double HurstRS(MqlRates&[],int);
   double PriceEfficiency(MqlRates&[],int);
   double ATR_Autocorr(int);
   double GARCH_Approx();
   void FindSwings(MqlRates&[],int);
   double PeriodScore(double,double,double,double,double);
public:
   CAurumPulse(string symbol, ENUM_TIMEFRAMES timeframe);
   ~CAurumPulse();
   bool Init();
   bool Compute(AurumPulse &pulse);
   void FeedTradeResult(bool isWin, double expectedBias);
   double GetPoint() { return SymbolInfoDouble(m_symbol, SYMBOL_POINT); }
   double GetATR(int tf = PERIOD_M5);
   void GetSwings(double &highs[], double &lows[], int &count);
   bool IsReady() { return m_lastCompute > 0; }
};

CAurumPulse::CAurumPulse(string symbol, ENUM_TIMEFRAMES timeframe) {
   m_symbol = symbol; m_tf = timeframe;
   hADX_M5=INVALID_HANDLE; hADX_M15=INVALID_HANDLE; hADX_M30=INVALID_HANDLE;
   hRSI_M5=INVALID_HANDLE; hRSI_M15=INVALID_HANDLE; hRSI_M30=INVALID_HANDLE;
   hMACD_M5=INVALID_HANDLE; hMACD_M15=INVALID_HANDLE; hMACD_M30=INVALID_HANDLE;
   hBands_M15=INVALID_HANDLE;
   hATR_M1=INVALID_HANDLE; hATR_M5=INVALID_HANDLE; hATR_M15=INVALID_HANDLE;
   hMA50_M5=INVALID_HANDLE; hMA50_M15=INVALID_HANDLE; hMA50_M30=INVALID_HANDLE;
   hMA200_H4=INVALID_HANDLE;
   m_lastCompute=0; m_prevRegime=0; m_regimeBarCount=0; m_recentIdx=0; m_cacheSwingCount=0; m_cacheSwingTime=0;
   ArrayInitialize(m_recentExpectations,0);
   m_weightTrend=0.30; m_weightStruct=0.25; m_weightVol=0.20; m_weightMom=0.15; m_weightRev=0.10;
}
CAurumPulse::~CAurumPulse() {
   if(hADX_M5!=INVALID_HANDLE) IndicatorRelease(hADX_M5);
   if(hADX_M15!=INVALID_HANDLE) IndicatorRelease(hADX_M15);
   if(hADX_M30!=INVALID_HANDLE) IndicatorRelease(hADX_M30);
   if(hRSI_M5!=INVALID_HANDLE) IndicatorRelease(hRSI_M5);
   if(hRSI_M15!=INVALID_HANDLE) IndicatorRelease(hRSI_M15);
   if(hRSI_M30!=INVALID_HANDLE) IndicatorRelease(hRSI_M30);
   if(hMACD_M5!=INVALID_HANDLE) IndicatorRelease(hMACD_M5);
   if(hMACD_M15!=INVALID_HANDLE) IndicatorRelease(hMACD_M15);
   if(hMACD_M30!=INVALID_HANDLE) IndicatorRelease(hMACD_M30);
   if(hBands_M15!=INVALID_HANDLE) IndicatorRelease(hBands_M15);
   if(hATR_M1!=INVALID_HANDLE) IndicatorRelease(hATR_M1);
   if(hATR_M5!=INVALID_HANDLE) IndicatorRelease(hATR_M5);
   if(hATR_M15!=INVALID_HANDLE) IndicatorRelease(hATR_M15);
   if(hMA50_M5!=INVALID_HANDLE) IndicatorRelease(hMA50_M5);
   if(hMA50_M15!=INVALID_HANDLE) IndicatorRelease(hMA50_M15);
   if(hMA50_M30!=INVALID_HANDLE) IndicatorRelease(hMA50_M30);
   if(hMA200_H4!=INVALID_HANDLE) IndicatorRelease(hMA200_H4);
}
bool CAurumPulse::Init() {
   hADX_M5=iADX(m_symbol,PERIOD_M5,14); hADX_M15=iADX(m_symbol,PERIOD_M15,14); hADX_M30=iADX(m_symbol,PERIOD_M30,14);
   hRSI_M5=iRSI(m_symbol,PERIOD_M5,14,PRICE_CLOSE); hRSI_M15=iRSI(m_symbol,PERIOD_M15,14,PRICE_CLOSE); hRSI_M30=iRSI(m_symbol,PERIOD_M30,14,PRICE_CLOSE);
   hMACD_M5=iMACD(m_symbol,PERIOD_M5,12,26,9,PRICE_CLOSE); hMACD_M15=iMACD(m_symbol,PERIOD_M15,12,26,9,PRICE_CLOSE); hMACD_M30=iMACD(m_symbol,PERIOD_M30,12,26,9,PRICE_CLOSE);
   hBands_M15=iBands(m_symbol,PERIOD_M15,20,0,2.0,PRICE_CLOSE);
   hATR_M1=iATR(m_symbol,PERIOD_M1,14); hATR_M5=iATR(m_symbol,PERIOD_M5,14); hATR_M15=iATR(m_symbol,PERIOD_M15,14);
   hMA50_M5=iMA(m_symbol,PERIOD_M5,50,0,MODE_EMA,PRICE_CLOSE); hMA50_M15=iMA(m_symbol,PERIOD_M15,50,0,MODE_EMA,PRICE_CLOSE); hMA50_M30=iMA(m_symbol,PERIOD_M30,50,0,MODE_EMA,PRICE_CLOSE);
   hMA200_H4=iMA(m_symbol,PERIOD_H4,200,0,MODE_EMA,PRICE_CLOSE);
   if(hADX_M5==INVALID_HANDLE||hADX_M15==INVALID_HANDLE||hADX_M30==INVALID_HANDLE) return false;
   if(hRSI_M5==INVALID_HANDLE||hRSI_M15==INVALID_HANDLE||hRSI_M30==INVALID_HANDLE) return false;
   if(hMACD_M5==INVALID_HANDLE||hMACD_M15==INVALID_HANDLE||hMACD_M30==INVALID_HANDLE) return false;
   if(hBands_M15==INVALID_HANDLE) return false;
   if(hATR_M1==INVALID_HANDLE||hATR_M5==INVALID_HANDLE||hATR_M15==INVALID_HANDLE) return false;
   if(hMA50_M5==INVALID_HANDLE||hMA50_M15==INVALID_HANDLE||hMA50_M30==INVALID_HANDLE) return false;
   if(hMA200_H4==INVALID_HANDLE) return false;
   for(int i=0;i<100;i++) Sleep(10);
   return true;
}
bool CAurumPulse::RefreshData() {
   datetime currentBar=iTime(m_symbol,m_tf,0);
   if(currentBar==m_lastCompute) return true;
   double buf[3];
   if(CopyBuffer(hADX_M5,0,0,1,buf)<1) return false; m_adx5[0]=buf[0];
   if(CopyBuffer(hADX_M5,1,0,1,buf)<1) return false; m_adx5[1]=buf[0];
   if(CopyBuffer(hADX_M5,2,0,1,buf)<1) return false; m_adx5[2]=buf[0];
   if(CopyBuffer(hADX_M15,0,0,1,buf)<1) return false; m_adx15[0]=buf[0];
   if(CopyBuffer(hADX_M15,1,0,1,buf)<1) return false; m_adx15[1]=buf[0];
   if(CopyBuffer(hADX_M15,2,0,1,buf)<1) return false; m_adx15[2]=buf[0];
   if(CopyBuffer(hADX_M30,0,0,1,buf)<1) return false; m_adx30[0]=buf[0];
   if(CopyBuffer(hADX_M30,1,0,1,buf)<1) return false; m_adx30[1]=buf[0];
   if(CopyBuffer(hADX_M30,2,0,1,buf)<1) return false; m_adx30[2]=buf[0];
   if(CopyBuffer(hRSI_M5,0,0,1,m_rsi5)<1) return false;
   if(CopyBuffer(hRSI_M15,0,0,1,m_rsi15)<1) return false;
   if(CopyBuffer(hRSI_M30,0,0,1,m_rsi30)<1) return false;
   double tmp1[1];
   if(CopyBuffer(hMACD_M5,0,0,1,m_macd5)<1) return false;
   if(CopyBuffer(hMACD_M5,1,0,1,tmp1)<1) return false; m_macd5[1]=tmp1[0];
   if(CopyBuffer(hMACD_M15,0,0,1,m_macd15)<1) return false;
   if(CopyBuffer(hMACD_M15,1,0,1,tmp1)<1) return false; m_macd15[1]=tmp1[0];
   if(CopyBuffer(hMACD_M30,0,0,1,m_macd30)<1) return false;
   if(CopyBuffer(hMACD_M30,1,0,1,tmp1)<1) return false; m_macd30[1]=tmp1[0];
   if(CopyBuffer(hBands_M15,0,0,1,m_bb15)<1) return false;
   if(CopyBuffer(hBands_M15,1,0,1,tmp1)<1) return false; m_bb15[1]=tmp1[0];
   if(CopyBuffer(hBands_M15,2,0,1,tmp1)<1) return false; m_bb15[2]=tmp1[0];
   if(CopyBuffer(hATR_M1,0,0,1,m_atr1)<1) return false;
   if(CopyBuffer(hATR_M5,0,0,1,m_atr5)<1) return false;
   if(CopyBuffer(hATR_M15,0,0,1,m_atr15)<1) return false;
   if(CopyBuffer(hMA50_M5,0,0,1,m_ma50_5)<1) return false;
   if(CopyBuffer(hMA50_M15,0,0,1,m_ma50_15)<1) return false;
   if(CopyBuffer(hMA50_M30,0,0,1,m_ma50_30)<1) return false;
   if(CopyBuffer(hMA200_H4,0,0,1,m_ma200_h4)<1) return false;
   if(CopyRates(m_symbol,PERIOD_M5,0,100,m_rates5)<50) return false;
   if(CopyRates(m_symbol,PERIOD_M15,0,60,m_rates15)<30) return false;
   if(CopyRates(m_symbol,PERIOD_M30,0,40,m_rates30)<20) return false;
   if(m_cacheSwingTime==0||(currentBar-m_cacheSwingTime)>1800) { FindSwings(m_rates5,50); m_cacheSwingTime=currentBar; }
   m_lastCompute=currentBar;
   return true;
}
