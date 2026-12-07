# منابع مطالعاتی برای ۲۳ ایده‌ی پایان‌نامه

تاریخ جمع‌آوری: ۷ دسامبر ۲۰۲۶ (۱۶ آذر ۱۴۰۵). تمرکز بر مقاله‌های ۲۰۲۶ و ۲۰۲۵، همراه با چند مرجع پایه و پایان‌نامه‌های قابل‌دسترس.

## راهنمای وضعیت هر منبع

- **✅ تأییدشده:** صفحه‌ی منبع باز شد و عنوان، نویسنده و سال با آن تطبیق داده شد.
- **⚠️ تأییدنشده:** فقط در نتایج جست‌وجو دیده شد و باز نشد. قبل از ارجاع در پایان‌نامه حتماً خودتان باز کنید.
- جست‌وجو را چند عامل خودکار انجام داده‌اند. تأیید برخی منابع فقط از روی نسخه‌ی ذخیره‌شده‌ی صفحه بوده، پس شماره‌ی نسخه یا تاریخ ممکن است با صفحه‌ی زنده کمی فرق کند.
- بعضی منابع تاریخ یا مجله‌ی مشخص ندارند و همان‌طور که بود نوشته شده است.
- در جدول و متن، «پایان‌نامه» فقط برای منابعی آمده که واقعاً پایان‌نامه یا رساله باشند.

## ترتیب پیشنهادی مطالعه برای هر ایده

۱. اول یک مقاله‌ی مروری یا بنچمارک جدید بخوانید تا نقشه‌ی حوزه را بگیرید.
۲. بعد مقاله‌ی پایه‌ی قدیمی‌تر را برای فهم روش اصلی.
۳. آخر پایان‌نامه‌ها را برای دیدن ساختار فصل‌ها و نحوه‌ی ارزیابی.

---

# بخش اول: سه ایده‌ی اصلی

## 1. RL ریسک‌محور و آگاه از رژیم بازار

- ✅ **Dynamic Multi-Pair Trading Strategy in Cryptocurrency Markets with Deep Reinforcement Learning**. Lebiedź & Ślepaczuk, 2026 (v3، اکتبر ۲۰۲۶). arXiv:2606.04574. https://arxiv.org/abs/2606.04574
  - PPO-LSTM با محدودیت‌های ریسک روی فیوچرز Binance. از baseline بهتر است ولی p-value بوت‌استرپ حدود ۰٫۰۶ است.
- ✅ **Adaptive Finite-Budget Training for CVaR Risk-Aware Q-Learning**. Wu et al., arXiv:2608.04305 (شناسه نشان‌دهنده‌ی ۲۰۲۶). https://arxiv.org/pdf/2608.04305
  - نزدیک‌ترین مقاله به ترکیب CVaR و کریپتو؛ معامله‌ی روزانه‌ی بیت‌کوین. تاریخ و venue در صفحه ذکر نشده.
- ✅ **Adaptive and Regime-Aware RL for Portfolio Optimization**. Raj, 2025. arXiv:2509.14385. https://arxiv.org/html/2509.14385v1
  - PPO با احتمال رژیم‌های کلان. ارزیابی ضعیف است (بدون walk-forward مشخص)، پس برای ایده بخوانید نه برای الگوی ارزیابی.
- ✅ **FR-LUX: Friction-Aware, Regime-Conditioned Policy Optimization for Implementable Portfolio Management**. Zhang, 2025. arXiv:2510.02986. https://arxiv.org/html/2510.02986v1
- ✅ **Cryptocurrency Portfolio Management with Reinforcement Learning: SAC and DDPG Algorithms**. Paykan, 2025. arXiv:2511.20678. https://arxiv.org/abs/2511.20678
- ✅ **CLaC @ FinMMEval 2026 Task 3: Sentiment-Augmented Deep RL for Active Trading, an Alpha-Reward Approach**. Neagu et al., 2026, CLEF 2026 Working Notes. arXiv:2607.16028. https://arxiv.org/pdf/2607.16028
- ✅ **FinRL-DeepSeek: LLM-Infused Risk-Sensitive RL for Trading Agents**. Benhenda, 2025. arXiv:2502.07393. https://arxiv.org/abs/2502.07393
  - CPPO (نوعی PPO ریسک‌حساس مبتنی بر CVaR) همراه سیگنال LLM.
- **پایان‌نامه‌ها**
  - ✅ *Regime-Switching Reinforcement Learning for Portfolio Allocation in Pairs Trading*. Ilieva, 2026، کارشناسی (BSc)، TU Delft. https://repository.tudelft.nl/file/File_8d8e5521-b6f1-455b-ba11-6f9abad66508?preview=1
  - ✅ *Deep Reinforcement Learning for Quantitative Trading*. Bereczki, 2026، ارشد، ELTE/Corvinus. https://www.math.elte.hu/thesisupload/thesisfiles/2026msc_actfinmat2y-tu7p07.pdf
    - PPO روی بیت‌کوین ۵ دقیقه‌ای؛ با اعمال هزینه‌ی واقعی، مزیت عمدتاً از بین می‌رود. برای ایده‌ی شما مرجع مفیدی است.

---

## 2. بنچمارک مدل‌های Transformer در پیش‌بینی مالی

- ✅ **How do standard time series forecasting benchmarks translate to finance? A broad study of risk adjusted performance**. Saly-Kaufmann, Wood, Calliess & Zohren (Oxford), arXiv:2603.01820. https://arxiv.org/pdf/2603.01820
  - ۱۶ مدل عمیق روی ۱۵ سال فیوچرز روزانه؛ Transformerهای عمومی اغلب از AR(1) بدترند. **اولین مقاله‌ای که بخوانید.**
- ✅ **A Controlled Comparison of Deep Learning Architectures for Multi-Horizon Financial Forecasting: Evidence from 918 Experiments**. Saidd, 2026. arXiv:2603.16886. https://arxiv.org/pdf/2603.16886
  - ۹ معماری با بودجه‌ی تنظیم برابر؛ ModernTCN و PatchTST جلو هستند.
- ✅ **FinStressTS: A Parametric Synthetic Benchmark for Time-Series Forecasting in Finance**. Sun et al., KDD 2026. arXiv:2606.03184. https://arxiv.org/html/2606.03184
- ✅ **A Comparative Study of Transformer-Based and Classical Models for Financial Time-Series Forecasting**. Liu, 2026, *J. Risk Financial Manag.* 19(3):203. https://mdpi.com/1911-8074/19/3/203
- ✅ **Deep Learning and Transformer Architectures for Volatility Forecasting: Evidence from U.S. Equity Indices**. Taneva-Angelova & Granchev, 2025, *J. Risk Financial Manag.* 18(12):685. https://www.mdpi.com/1911-8074/18/12/685
- ✅ **Foundation Time-Series AI Model for Realized Volatility Forecasting**. Goel et al., 2025. arXiv:2505.11163. https://arxiv.org/pdf/2505.11163v1
- ✅ (پایه) **Can transformers transform financial forecasting?** Souto & Moradi, 2024, *China Finance Review International*. https://www.emerald.com/insight/content/doi/10.1108/CFRI-01-2024-0032/full/html
- **پایان‌نامه‌ها**
  - ✅ *Volatility forecasting with component GARCH enhanced machine learning models*. Yaro, 2024، ارشد، HEC Montréal. https://biblos.hec.ca/biblio/memoires/yaro_yissan_m2024.pdf
  - ✅ *A Transformer-based Approach to Time-Series Forecasting: The Galp Example*. Lourenço, 2024، ارشد، NOVA IMS. https://run.unl.pt/bitstreams/abcab2e4-fe2b-4afb-acbe-9871605c34f8/download

> **نکته:** مقاله‌ای پیدا نشد که هم‌زمان PatchTST، TFT، iTransformer و Informer را در برابر GARCH و LightGBM با کنترل صریح نشت داده بسنجد. این یعنی ایده‌ی شما همچنان یک شکاف واقعی را پر می‌کند.

---

## 3. عامل LLM مالی با RAG و Look-ahead Bias

- ✅ **Summoning the Oracle to Slay It: Mitigating Look-Ahead Bias in Financial Backtesting with LLMs**. Li, Wang & Ma, EMNLP 2026 Main, pp. 11694–11713. arXiv:2605.24564. https://aclanthology.org/2026.emnlp-main.510/
- ✅ **Look-Ahead-Bench: a Standardized Benchmark of Look-ahead Bias in Point-in-Time LLMs for Finance**. Benhenda, 2026. arXiv:2601.13770. https://arxiv.org/pdf/2601.13770
- ✅ **LLMs Don't Know What They Know: Benchmarking Temporal Self-Knowledge for Financial Backtesting**. Qian et al., 2026. arXiv:2611.06808. https://arxiv.org/pdf/2611.06808
- ✅ **StockBench: Can LLM Agents Trade Stocks Profitably In Real-world Markets?** Chen et al., 2025 (v2 مارس ۲۰۲۶). arXiv:2510.02209. https://arxiv.org/abs/2510.02209v1
  - بیشتر agentها از Buy&Hold بهتر نیستند.
- ✅ **Toward Reliable Evaluation of LLM-Based Financial Multi-Agent Systems**. Nguyen & Pham, 2026. arXiv:2603.27539. https://arxiv.org/pdf/2603.27539
- ✅ **FinTradeBench: A Financial Reasoning Benchmark for LLMs**. Agrawal et al., 2026. arXiv:2603.19225. https://arxiv.org/html/2603.19225
- ✅ **AI-Trader: Benchmarking Autonomous Agents in Real-Time Financial Markets**. Fan et al., 2025. arXiv:2512.10971. https://arxiv.org/abs/2512.10971v1
- ✅ **TraderBench: How Robust Are AI Agents in Adversarial Capital Markets?** Yuan et al., 2026. arXiv:2603.00285. https://arxiv.org/html/2603.00285v1
- ✅ **FINCosmos: An Open-World Evaluation Paradigm for Agents in Finance**. Cao et al., 2026. arXiv:2611.07464. https://arxiv.org/pdf/2611.07464
- ✅ **Agentic Trading: When LLM Agents Meet Financial Markets** (مرور). Xia et al., 2026. arXiv:2605.19337. https://arxiv.org/pdf/2605.19337
- ✅ (پایه) **FinMem: A Performance-Enhanced LLM Trading Agent with Layered Memory and Character Design**. Yu et al., 2023. arXiv:2311.13743. https://arxiv.org/pdf/2311.13743
- **پایان‌نامه**
  - ✅ *Quantitative Portfolio Management and Financial Decision-Making with Future Generation of AI Models*. Hajaghaie, 2025، ارشد، University of Manitoba. https://mspace.lib.umanitoba.ca/bitstreams/05f0b150-460e-41e2-bfff-243975e58f58/download

---

# بخش دوم: ریزساختار بازار و اجرا

## 4. پیش‌بینی کوتاه‌مدت از Limit Order Book

- ✅ **Event History Over Scale: Compact Transformers for Low-Latency LOB Forecasting**. Schaurecker et al., NeurIPS 2026 Workshop TS-LIMITS. arXiv:2610.02917. https://arxiv.org/pdf/2610.02917
- ✅ **Explainable Patterns in Cryptocurrency Microstructure**. Bieganowski & Ślepaczuk, 2026. arXiv:2602.00776. https://arxiv.org/html/2602.00776
  - زاویه‌ی تعمیم بین ارزها، ولی با درخت‌های تقویتی نه یادگیری عمیق.
- ✅ **TradeFM: A Generative Foundation Model for Trade-flow and Market Microstructure**. Kawawa-Beaudan et al. (J.P. Morgan), 2026. arXiv:2602.23784. https://arxiv.org/html/2602.23784
- ✅ **LiT: limit order book transformer**. Xiao et al., 2025, *Frontiers in AI* 8:1616485. https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1616485/pdf
- ✅ **Deep limit order book forecasting: a microstructural guide**. Briola, Bartolucci & Aste, 2025, *Quantitative Finance* 25(7):1101–1131. https://pmc.ncbi.nlm.nih.gov/articles/PMC12315853/
- ✅ **TLOB: A Novel Transformer Model with Dual Attention for Price Trend Prediction with LOB Data**. Berti & Kasneci, 2025. arXiv:2502.15757. https://arxiv.org/pdf/2502.15757v3
- ✅ **Representation Learning of Limit Order Book: A Comprehensive Study and Benchmarking**. Zhong et al., 2025. arXiv:2505.02139. https://arxiv.org/pdf/2505.02139
- ✅ **LOBERT: Generative AI Foundation Model for Limit Order Book Messages**. Linna et al., arXiv:2511.12563. https://arxiv.org/pdf/2511.12563
- ✅ **Price predictability in limit order book with deep learning model**. Lee, 2024. arXiv:2409.14157. https://arxiv.org/pdf/2409.14157
- ✅ (پایه) **LOB-Based Deep Learning Models for Stock Price Trend Prediction: A Benchmark Study (LOBCAST)**. Prata et al., 2023. arXiv:2308.01915. https://arxiv.org/pdf/2308.01915.pdf
  - کلیدی برای ایده‌ی شما: بیشتر مدل‌ها روی داده‌ی دیده‌نشده‌ی LOBSTER نسبت به FI-2010 به‌شدت افت می‌کنند.
- ✅ (پایه) **DeepLOB: Deep Convolutional Neural Networks for Limit Order Books**. Zhang, Zohren & Roberts. arXiv:1808.03668. https://arxiv.org/pdf/1808.03668
- ✅ (پایه) **Transformers for limit order books (TransLOB)**. Wallbridge, 2020. arXiv:2003.00130. https://arxiv.org/pdf/2003.00130
- **پایان‌نامه:** پیدا نشد.

---

## 5. Market Making با RL

- ✅ **Reinforcement Learning-Based Market Making as a Stochastic Control on Non-Stationary Limit Order Book Dynamics**. Zimmer et al., 2025 (v2 فوریه ۲۰۲۶). arXiv:2509.12456. https://arxiv.org/html/2509.12456v2
  - PPO در شبیه‌ساز LOB ناایستا از فرمول بسته‌ی Avellaneda-Stoikov بهتر است. مقایسه فقط یک اجرا (میانگین ۱۰۰ مسیر) است.
- ✅ **Cooperative Multi-Agent Market Making on Prediction-Market Order Books**. Lejmi, 2026، **پایان‌نامه‌ی ارشد، LSE**. arXiv:2610.26789. https://arxiv.org/pdf/2610.26789
  - هیچ پیکربندی ارزش مثبت میانگین روی داده‌ی کنار گذاشته‌شده نداشت؛ یک نتیجه‌ی منفی صادقانه.
- ✅ (پایه) **A reinforcement learning approach to improve the performance of the Avellaneda-Stoikov market-making algorithm**. Falces Marin et al., 2022, PLOS ONE. https://pmc.ncbi.nlm.nih.gov/articles/PMC9767337/
- ⚠️ **Deep Learning of Robust Market Making under Regime-Switching Order Flow**, 2026. https://arxiv.org/pdf/2609.11614
- ⚠️ (پایه) **Market Making via Reinforcement Learning**. arXiv:1804.04216 (۲۰۱۸). https://arxiv.org/pdf/1804.04216
- **پایان‌نامه‌ها (⚠️ هر دو باز نشدند)**
  - *Market Making in a Limit Order Book: Classical Optimal Control and Reinforcement Learning Approaches*, WashU. https://openscholarship.wustl.edu/art_sci_etds/2549
  - *Market Making in Limit Order Books*, TU Delft. https://repository.tudelft.nl/record/uuid:3f4b73f4-bbbc-47ef-8401-b1cbd44d5338

---

## 6. پیش‌بینی Slippage و Market Impact

- ✅ **Market Impact Estimation via Causal Foundation Models**. Thumm & Chen, ICAIF 2026. arXiv:2610.12537. https://arxiv.org/pdf/2610.12537
  - نزدیک‌ترین مقاله. روی داده‌ی واقعی، قانون ریشه‌ی دوم بهترین RMSE خام را دارد و conformal recalibration هم استفاده شده.
- ✅ **M3: A State-Event Generative Foundation Model for Market Microstructure Dynamics**. Zhang et al., 2026. arXiv:2608.19227. https://arxiv.org/pdf/2608.19227
- ✅ **Explainable Patterns in Cryptocurrency Microstructure**. Bieganowski & Ślepaczuk, 2026. https://arxiv.org/abs/2602.00776
- ✅ **LEMs: A Primer On Large Execution Models**. Genet & Inzirillo, 2025. arXiv:2509.25211. https://arxiv.org/pdf/2509.25211v1
- ✅ **Interpretable ML for High-Frequency Execution**. Fabre & Ragel, 2024. arXiv:2307.04863. https://arxiv.org/pdf/2307.04863
- ✅ (پایه) **Market Impact: Empirical Evidence, Theory and Practice**. Said, 2022. arXiv:2205.07385. https://arxiv.org/pdf/2205.07385
- ⚠️ **Predicting Market Impact Costs Using Nonparametric Machine Learning Models**. PMC. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4771170/
- ⚠️ **Do price trajectory data increase the efficiency of market impact estimation?** arXiv:2205.13423. https://arxiv.org/pdf/2205.13423
- **پایان‌نامه**
  - ✅ *Transaction Costs and Short Term Price Signals: a Happy Marriage*. Supit, 2020، داده‌ی Robeco. https://thesis.eur.nl/pub/52353/Supit.pdf (سطح مدرک و دانشگاه در صفحه ذکر نشده)

> **شکاف:** مقاله‌ی مشخصی با مدل توزیعی/کوانتایل برای slippage و مقایسه با قانون ریشه‌ی دوم پیدا نشد. این هم برای ایده‌ی شما فرصت است.

---

## 7. Optimal Execution با RL

- ✅ **TT-DAC-PS: Twin-Target Deterministic Actor-Critic with Policy Smoothing for Optimal Trade Execution**. Zaznov et al. arXiv:2606.08379. https://arxiv.org/html/2606.08379v1
  - مقایسه با TWAP، VWAP، Almgren-Chriss، PPO، SAC و A2C روی ۱۰ سهم آمریکا.
- ✅ **Diverse Approaches to Optimal Execution Schedule Generation**. de Witt et al., 2026. arXiv:2601.22113. https://arxiv.org/pdf/2601.22113v2
- ✅ **RL-Exec: Impact-Aware Reinforcement Learning for Opportunistic Optimal Liquidation**. Duflot et al., 2025. arXiv:2511.07434. https://arxiv.org/pdf/2511.07434.pdf
  - دامنه‌ی محدود: یک دارایی، یک ماه خارج از نمونه، فقط فروش.
- ✅ **Reinforcement Learning in Queue-Reactive Models: Application to Optimal Execution**. Espana et al., 2025. arXiv:2511.15262. https://arxiv.org/pdf/2511.15262
  - عامل DQN با state سه‌بُعدی از TWAP بهتر نشد (نتیجه‌ی منفی مفید).
- ⚠️ **Optimal Execution with Reinforcement Learning in a Multi-Agent Market Simulator**. arXiv:2411.06389. https://arxiv.org/html/2411.06389v2
- ⚠️ **Reinforcement Learning for Trade Execution with Market and Limit Orders**. arXiv:2507.06345. https://arxiv.org/pdf/2507.06345
- ⚠️ (پایه) **A Modular Framework for Reinforcement Learning Optimal Execution**. arXiv:2208.06244. https://arxiv.org/pdf/2208.06244
- **پایان‌نامه:** تأییدشده پیدا نشد.

---

# بخش سوم: ریسک، پرتفوی و اقتصادسنجی

## 8. پرتفوی با Deep Learning

- ✅ **Financially Guided Deep Portfolio Optimization**. Fernandes et al., 2026، CIFEr 2026. arXiv:2605.28853. https://arxiv.org/abs/2605.28853
- ✅ **End-to-End Large Portfolio Optimization for Variance Minimization with Neural Networks through Covariance Cleaning**. Bongiorno et al., 2025. arXiv:2507.01918. https://arxiv.org/html/2507.01918v2
  - BiLSTM برای پاک‌سازی مقادیر ویژه؛ از nonlinear shrinkage بهتر ولی با turnover بیشتر. **برای ایده‌ی شما مهم‌ترین است.**
- ✅ (پایه) **A Universal End-to-End Approach to Portfolio Optimization via Deep Learning**. Zhang et al., 2021. arXiv:2111.09170. https://arxiv.org/pdf/2111.09170
- ⚠️ **Denoising Complex Covariance Matrices with Hybrid ResNet and Random Matrix Theory: Cryptocurrency Portfolio Applications**. arXiv:2510.19130. https://arxiv.org/html/2510.19130v2
- ⚠️ **Portfolio Transformer for Attention-Based Asset Allocation**. arXiv:2206.03246. https://arxiv.org/pdf/2206.03246
- ⚠️ **رساله‌ی دکتری** Alsaed, University of Essex, 2026؛ موضوع دقیقش باز نشد. https://repository.essex.ac.uk/43923/1/Alsaed_PhD_Thesis_2026.pdf

> **شکاف:** مقاله‌ای که صریحاً HRP را با یادگیری عمیق بنچمارک کند تأییدشده پیدا نشد.

---

## 9. VaR/CVaR با مدل‌های مولد

- ✅ **Tail-GAN: Learning to Simulate Tail Risk Scenarios**. Cont et al., 2025 (v4)، نسخه‌ی *Management Science*. arXiv:2203.01664. https://arxiv.org/html/2203.01664v4
- ✅ **Factor-Based Conditional Diffusion Model for Contextual Portfolio Optimization**. Gao et al., v2 آوریل ۲۰۲۶. arXiv:2509.22088. https://arxiv.org/html/2509.22088v2
- ✅ **Multi-Agent Regime-Conditioned Diffusion (MARCD) for CVaR-Constrained Portfolio Decisions**. Alzahrani et al., 2025. arXiv:2510.10807. https://arxiv.org/html/2510.10807v2
  - ترکیب HMM، دیفیوژن و CVaR؛ مستقیماً به ایده‌ی ۱۱ هم مربوط است.
- ✅ **Diffusion Generative Models Meet Compressed Sensing, with Applications to Imaging and Finance**. Guo et al., 2025. arXiv:2509.03898. https://arxiv.org/pdf/2509.03898
- ✅ **CoFinDiff: Controllable Financial Diffusion Model for Time Series Generation**. Tanaka et al., 2025. arXiv:2503.04164. https://arxiv.org/pdf/2503.04164
- ✅ **Risk Management with Feature-Enriched Generative Adversarial Networks (FE-GAN)**. Chen et al., 2024. arXiv:2411.15519. https://arxiv.org/html/2411.15519v1
- ✅ **Systematic comparison of deep generative models applied to multivariate financial time series**. Caulfield et al. arXiv:2412.06417. https://arxiv.org/html/2412.06417v1
- ✅ (مرور) **Deep Generative Modeling for Financial Time Series with Application in VaR: A Comparative Review**. Ericson et al., 2024. arXiv:2401.10370. https://arxiv.org/pdf/2401.10370
  - نتیجه: شبیه‌سازی تاریخی، GARCH و CWGAN در بک‌تست VaR بهترین بودند؛ یعنی مدل مولد همیشه برنده نیست.
- ⚠️ **Discovery of Diverse and Realistic Financial Tail-Risk Using Generative Flow Networks**. arXiv:2610.38838 (GFlowNet است، نه لزوماً normalizing flow). https://arxiv.org/pdf/2610.38838
- **پایان‌نامه‌ها (⚠️ همه باز نشدند)**
  - *Risk Management with Generative Adversarial Networks*, Oxford. https://www.maths.ox.ac.uk/system/files/attachments/Risk%20Management%20with%20Generative%20Adversarial%20Networks_0.pdf
  - *Generative Adversarial Networks for Time Series Simulation*, RPTU Kaiserslautern. https://kluedo.ub.rptu.de/frontdoor/index/index/docId/8707

---

## 10. نوسان چنددارایی و همبستگی پویا

- ✅ **Do Better Volatility Forecasts Lead to Better Portfolios? Evidence from Graph Neural Networks**. Wade et al., مه ۲۰۲۶. arXiv:2605.19278. https://arxiv.org/html/2605.19278
  - GraphSAGE روی ۴۶۵ سهم S&P 500. baselineها HAR و LSTM هستند؛ DCC-GARCH ندارد.
- ✅ **A Deep Learning Framework for Medium-Term Covariance Forecasting in Multi-Asset Portfolios**. Reis et al. arXiv:2503.01581. https://arxiv.org/html/2503.01581
  - در برابر DCC برنده است، به‌جز دوره‌ی نزولی در دیتاست بزرگ‌تر.
- ✅ **Deep Learning Enhanced Multivariate GARCH**. Wang et al., 2025. arXiv:2506.02796. https://arxiv.org/html/2506.02796v1
  - LSTM-BEKK از DCC بهتر است.
- ✅ **Dynamic ETF Portfolio Optimization Using enhanced Transformer-Based Models for Covariance and Semi-Covariance Prediction**. Zhu et al. arXiv:2411.19649. https://arxiv.org/html/2411.19649v1
- ✅ **Dynamic graph neural networks for enhanced volatility prediction in financial markets**. Kumar et al., 2024. arXiv:2410.16858. https://arxiv.org/pdf/2410.16858
- ⚠️ (پایه) **Multivariate Realized Volatility Forecasting with Graph Neural Network**. arXiv:2112.09015. https://arxiv.org/pdf/2112.09015
- ⚠️ (پایه) **Forecasting High-Dimensional Covariance Matrices of Asset Returns with Hybrid GARCH-LSTMs**. arXiv:2109.01044. https://arxiv.org/pdf/2109.01044
- **پایان‌نامه‌ها (⚠️ عنوان‌ها باز نشدند)**
  - *Empirical Essays On Volatility Forecasting*, Stirling. https://storre.stir.ac.uk/handle/1893/36598
  - Lund: https://lup.lub.lu.se/student-papers/record/9242629

---

## 11. تشخیص رژیم و تخصیص تطبیقی

همه‌ی شش مقاله‌ی زیر باز شدند، اما چند مورد فقط از روی خلاصه‌ی ذخیره‌شده‌ی صفحه بررسی شد. وضعیت walk-forward هر کدام جدا ذکر شده است.

| مقاله | سال | ارزیابی بدون look-ahead |
|---|---|---|
| **Downside Risk Reduction Using Regime-Switching Signals: A Statistical Jump Model Approach**. Shu, Yu, Mulvey. arXiv:2402.05272. https://arxiv.org/abs/2402.05272 | v3، ۲۰۲۴ | **قوی.** خارج از نمونه ۱۹۹۰–۲۰۲۳، refit با پنجره‌ی ۳۰۰۰ روزه، رژیم آنلاین، معامله با تأخیر. |
| **Dynamic Asset Allocation with Asset-Specific Regime Forecasts**. Shu, Yu, Mulvey. arXiv:2406.09578. https://arxiv.org/abs/2406.09578 | ۲۰۲۴ | **قوی.** تست ۲۰۰۷–۲۰۲۳، refit هر ۶ ماه، هزینه‌ی ۵ bp. ادعای نبود look-ahead از خود نویسندگان است. |
| **Explainable Regime Aware Investing**. Boukardagha. arXiv:2603.04441. https://arxiv.org/abs/2603.04441 | فوریه ۲۰۲۶ | علّی (causal) توصیف شده؛ جزئیات split و هزینه تأییدنشده. |
| **Dynamic Factor Allocation Leveraging Regime-Switching Signals**. Shu & Mulvey. arXiv:2410.14841. https://arxiv.org/abs/2410.14841 | اکتبر ۲۰۲۴ | تأییدنشده؛ ممکن است تنظیم هایپرپارامتر با نتایج گزارش‌شده هم‌پوشانی داشته باشد. |
| **Adaptive and Regime-Aware RL for Portfolio Optimization**. Raj. arXiv:2509.14385. https://arxiv.org/html/2509.14385v1 | ۲۰۲۵ | **ضعیف.** بدون walk-forward؛ داده یک‌جا سالانه و جای دیگر روزانه گفته شده. |
| **Regime-Based Portfolio Allocation Using Hidden Markov Models and Reinforcement Learning**. Verma, Putri, Lesupi. arXiv:2605.27848. https://ideas.repec.org/p/arx/papers/2605.27848.html | ۲۰۲۶؟ | **ضعیف.** split ثابت ۷۰/۳۰، هزینه‌ی صفر ولی برچسب «net». تاریخ ثبت متناقض است؛ در arXiv چک کنید. |

- ⚠️ (پایه) **Online Bayesian inference for multiple changepoints and risk assessment**. arXiv:2106.05834. https://arxiv.org/pdf/2106.05834
- **پایان‌نامه‌ها**
  - ✅ *Forecasting Market Regimes for Dynamic Asset Allocation: A Hybrid Approach Using Continuous Jump Models and Extreme Gradient Boosting*. Engelstoft & Lind, 2025، ارشد، CBS. https://research.cbs.dk/en/studentProjects/forecasting-market-regimes-for-dynamic-asset-allocation-a-hybrid-/
  - ✅ *Factor Timing Using a Markov-switching Model*. van der Wal, 2021، ارشد، Erasmus Rotterdam. https://thesis.eur.nl/pub/60874/Final-Version-Thesis-B.W.-van-der-Wal.pdf

> **توصیه:** برای الگوی ارزیابی، سه‌گانه‌ی Shu/Mulvey را (دو مقاله‌ی اول جدول) بخوانید.

---

# بخش چهارم: داده‌ی جایگزین و NLP

## 12. احساسات شبکه‌های اجتماعی

- ✅ **Wisdom of the Crowds or Ignorance of the Masses? A data-driven guide to WSB**. Semenova et al. arXiv:2308.09485. https://ar5iv.labs.arxiv.org/html/2308.09485
  - FinBERT فاین‌تیون‌شده و Granger؛ احساس WSB ظاهراً دنبال قیمت می‌آید نه پیش از آن (تاریخ از شناسه استنباط شده).
- ✅ **Predicting stock prices with ChatGPT-annotated Reddit sentiment**. Kmak et al., 2025. arXiv:2507.22922. https://arxiv.org/abs/2507.22922v1
  - همبستگی احساس با قیمت ضعیف است؛ حجم کامنت و Google Trends بهتر عمل می‌کنند.
- ✅ **Exploring Relationships Between Cryptocurrency News Outlets and Influencers' Twitter Activity and Market Prices**. Alizadeh et al., 2024. arXiv:2411.05577. https://arxiv.org/abs/2411.05577
- ✅ **Enhancing Cryptocurrency Sentiment Analysis with Multimodal Features**. Liu et al., 2025. arXiv:2508.15825. https://arxiv.org/html/2508.15825v2
- ✅ **Bitcoin Price Direction Prediction via Regime-Aware Multi-Modal Fusion of Social Sentiment and Technical Features**. Haroon, 2026. arXiv:2607.23370. https://arxiv.org/pdf/2607.23370
  - Macro-F1 حدود ۰٫۵۵ (نزدیک شانس) با یک split زمانی ساده؛ نمونه‌ای از ارزیابی ضعیف.
- ✅ (بات/دست‌کاری) **PumpSense: Real-Time Detection and Target Extraction of Crypto Pump-and-Dumps on Telegram**. Mahrous & Di Pietro, 2026. arXiv:2605.09431. https://arxiv.org/pdf/2605.09431
- ⚠️ **The Doge of Wall Street: Analysis and Detection of Pump and Dump Cryptocurrency Manipulations**. arXiv:2105.00733. https://arxiv.org/html/2105.00733v2
- **پایان‌نامه**
  - ✅ *The Effect of Market Sentiment on Cryptocurrency Prices*. Hurjui, 2022، ارشد، Erasmus School of Economics. https://thesis.eur.nl/pub/61895/Hurjui-R-466956.pdf

> **شکاف:** مقاله‌ی تأییدشده درباره‌ی StockTwits یا تشخیص بات مرتبط با بازده پیدا نشد.

---

## 13. Earnings Call چندوجهی

- ✅ **The Sound of Risk: A Multimodal Physics-Informed Acoustic Model for Forecasting Market Volatility and Enhancing Market Interpretability**. Chen et al., 2025. arXiv:2508.18653. https://arxiv.org/abs/2508.18653v1
  - صدا و متن تا ۴۳٫۸٪ نوسان ۳۰ روزه‌ی خارج از نمونه را توضیح می‌دهند ولی جهت بازده را نه.
- ✅ **The Acoustic Camouflage Phenomenon: Re-evaluating Speech Features for Financial Risk Prediction**. Dungrani, 2026. arXiv:2604.14619. https://arxiv.org/html/2604.14619v1
  - افزودن ویژگی صوتی به مدل متنی، تشخیص افت شدید را بدتر کرد؛ نتیجه‌ی منفی ارزشمند.
- ✅ **Same Company, Same Signal: The Role of Identity in Earnings Call Transcripts**. Yu, Findings of ACL 2025. https://preview.aclanthology.org/landing_page/2025.findings-acl.946.pdf
  - مدل‌های متنی عمدتاً هویت شرکت را رمزگذاری می‌کنند؛ برچسب‌های نوسان اصلاح‌شده (DEC).
- ✅ **Deep Speech Embeddings of Earning Calls Predict Future Stock Returns**. de Goeij et al., 2025, Netspar Industry Paper 2025-15. https://www.netspar.nl/en/knowledge-hub/deep-speech-embeddings-of-earning-calls-predict-future-stock-returns/
- ✅ **RiskLabs: Predicting Financial Risk Using Large Language Model Based on Multi-Sources Data**. Cao et al., 2024. arXiv:2404.07452. https://arxiv.org/html/2404.07452v1
- ✅ **AMA-LSTM: Pioneering Robust and Fair Financial Audio Analysis for Stock Volatility Prediction**. Wang et al., 2024. arXiv:2407.18324. https://www.arxiv.org/pdf/2407.18324
- ✅ (دیتاست پایه) **MAEC: A Multimodal Aligned Earnings Conference Call Dataset for Financial Risk Prediction**. Li et al., CIKM 2020. https://researchrepository.ucd.ie/entities/publication/b0ea0173-8932-4e0a-a3c6-98b16de126fd
- ⚠️ **ECC Analyzer**. arXiv:2404.18470. https://arxiv.org/pdf/2404.18470
- **پایان‌نامه:** پیدا نشد.

---

## 14. LLM روی گزارش‌های SEC

- ✅ **From Text to Alpha: Can LLMs Track Evolving Signals in Corporate Disclosures?** Choi et al., 2025 (v5 مارس ۲۰۲۶)، ICLR 2026 FinAI workshop. arXiv:2510.03195. https://arxiv.org/abs/2510.03195
  - **نزدیک‌ترین مقاله به ایده‌ی شما**: سنجش تغییر متن بین افشاهای متوالی.
- ✅ **Foresight Learning for SEC Risk Prediction**. Turtel et al., 2026. arXiv:2601.19189. https://arxiv.org/pdf/2601.19189
- ✅ **Taxonomy-Aligned Risk Extraction from 10-K Filings with Autonomous Improvement Using LLMs**. Dolphin et al., 2026. arXiv:2601.15247. https://arxiv.org/html/2601.15247
- ✅ **Supply Chain Propagation of Textual Signals: LLM Embeddings and Cross-Sectional Return Predictability**. Yılkı, 2026. arXiv:2606.29290. https://arxiv.org/pdf/2606.29290
- ✅ **RiskLabs**. Cao et al., 2024. https://arxiv.org/html/2404.07452v1
- ⚠️ (پایه) **FETILDA**. arXiv:2206.06952. https://ar5iv.labs.arxiv.org/html/2206.06952
- **پایان‌نامه**
  - ⚠️ *Words Before Volatility: Do Text-Based Risk Disclosures Predict Future Stock Return Volatility?* University of Gothenburg. https://gupea.ub.gu.se/items/534ac177-e45e-41d2-8d33-ff7bfaa4ee5c (صفحه مسدود بود؛ سال و سطح مدرک نامشخص)

---

## 15. Knowledge Graph مالی و GNN

- ✅ **LLM-Enhanced Dynamic Financial Knowledge Graphs for Cross-Entity Signal Propagation and Alpha Discovery**. Zhang, 2026. arXiv:2607.10932. https://arxiv.org/pdf/2607.10932 (فقط روی داده‌ی شبیه‌سازی‌شده)
- ✅ **LLM Latent Edge Measurement: Point-in-Time Economic Graphs for Quantitative Investing from Corporate Disclosures**. Yang et al., 2026. arXiv:2607.15640. https://arxiv.org/pdf/2607.15640
- ✅ **Cross-Stock Predictability via LLM-Augmented Semantic Networks**. Huang et al., 2026. arXiv:2604.19476. https://arxiv.org/html/2604.19476
- ✅ **InterCorpRel-LLM: Enhancing Financial Relational Understanding with Graph-Language Models**. Sun et al., 2025. arXiv:2510.09735. https://arxiv.org/html/2510.09735v1
- ✅ **Supply Chain Propagation of Textual Signals**. Yılkı, 2026. https://arxiv.org/pdf/2606.29290
- ⚠️ **ChatGPT Informed Graph Neural Network for Stock Movement Prediction**. 2023. arXiv:2306.03763. https://arxiv.org/html/2306.03763
- ⚠️ **Enhancing Supply Chain Visibility with Generative AI**. arXiv:2412.03390. https://arxiv.org/pdf/2412.03390
- **پایان‌نامه:** پیدا نشد.

---

# بخش پنجم: کریپتو و DeFi

## 16. تشخیص حمله و تقلب در DeFi با GNN

- ✅ **Early Rug Pull Detection on Solana**. Heydaridoost et al., 2026. arXiv:2611.13342. https://arxiv.org/pdf/2611.13342
  - روی Solana (نه Ethereum)؛ در ۱۲٫۵ دقیقه‌ی اول GNN از XGBoost بهتر نیست.
- ✅ **Beyond the Surface: Advanced Wash Trading Detection in Decentralized NFT Markets**. Tošić et al. arXiv:2312.16603. https://arxiv.org/pdf/2312.16603
- ⚠️ **RPHunter: Unveiling Rug Pull Schemes in Crypto Token via Code-and-Transaction Fusion Analysis**. 2025. arXiv:2506.18398. https://arxiv.org/abs/2506.18398v2
- ⚠️ **A Price Manipulation Detection Service in DeFi using Graph Neural Networks**. 2024. arXiv:2406.11157. https://arxiv.org/html/2406.11157v1
- ⚠️ **Detecting Manipulation in NFT Market Using Graph-based Deep Learning**. ECTI-CIT. https://ph01.tci-thaijo.org/index.php/ecticit/article/view/259882
- ⚠️ **NDSS 2024، Kim et al.** https://nss.kaist.ac.kr/assets/papers/ndss2024-kim.pdf (عنوان باز نشد)
- ⚠️ شناسه‌های بدون عنوان: arXiv:2412.12370, 2203.12363, 2310.01015, 2504.17953
- **پایان‌نامه:** پیدا نشد. این حوزه نیاز به جست‌وجوی تکمیلی دارد.

---

## 17. تحلیل MEV

- ✅ **Sandwiched and Silent: Behavioral Adaptation and Private Channel Exploitation in Ethereum MEV**. Mancino et al., 2025. arXiv:2512.17602. https://arxiv.org/pdf/2512.17602
- ✅ **How to Serve Your Sandwich? MEV Attacks in Private L2 Mempools**. Gogol et al., 2026. arXiv:2601.19570. https://arxiv.org/html/2601.19570v1
- ✅ **The Marginal Effects of Ethereum Network MEV Transaction Reordering**. Mizrach et al., 2025 (بازنگری سپتامبر ۲۰۲۶). arXiv:2508.04003. https://arxiv.org/pdf/2508.04003
- ✅ **Remeasuring the Arbitrage and Sandwich Attacks of Maximal Extractable Value in Ethereum**. Chi et al., 2024. arXiv:2405.17944. https://arxiv.org/abs/2405.17944v1
- ✅ **Non-Atomic Arbitrage in Decentralized Finance**. Heimbach et al., arXiv:2401.01622. https://arxiv.org/abs/2401.01622
- ✅ **GasTrace: Detecting Sandwich Attack Malicious Accounts in Ethereum**. Liu et al., 2024. arXiv:2405.19971. https://arxiv.org/abs/2405.19971v2
  - نزدیک‌ترین کار ML. مقاله‌ای که **قبل از وقوع** ریسک سندویچ را پیش‌بینی کند پیدا نشد؛ یعنی بخش نوآوری ایده‌ی شما خالی است.
- ✅ (پایه) **Quantifying Blockchain Extractable Value: How dark is the forest?** Qin et al., 2021. arXiv:2101.05511. https://arxiv.org/pdf/2101.05511
- **پایان‌نامه**
  - ✅ *Towards understanding Multi-Block Maximal Extractable Value in Ethereum*. Brachmann, 2024، Diplom-Ingenieur، TU Wien. https://repositum.tuwien.at/bitstream/20.500.12708/202226/1/Brachmann%20Jakob%20Johannes%20-%202024%20-%20Towards%20understanding%20Multi-block%20Maximal...pdf

---

## 18. Funding Rate و آربیتراژ

- ✅ **Fundamentals of Perpetual Futures**. He et al., 2022 (v7، سپتامبر ۲۰۲۶). arXiv:2212.06888. https://arxiv.org/abs/2212.06888
  - مرجع اصلی آربیتراژ؛ حتی با کارمزد زیاد Sharpe بالا گزارش می‌شود.
- ✅ **The Two-Tiered Structure of Cryptocurrency Funding Rate Markets**. Zhivkov, 2026, *Mathematics* 14(2):346. https://www.mdpi.com/2227-7390/14/2/346
  - فقط بخش کوچکی از فرصت‌های آربیتراژ بین‌صرافی پس از هزینه سودآور است. پنجره‌ی داده فقط ۸ روز است (محدودیت مقاله).
- ✅ **Designing funding rates for perpetual futures in cryptocurrency markets**. Kim et al., 2025. arXiv:2506.08573. https://arxiv.org/abs/2506.08573
- ✅ **Machine Learning-Based Bitcoin Trading Under Transaction Costs: Evidence From Walk-Forward Forecasting**. Bysik et al., 2026. arXiv:2606.00060. https://arxiv.org/html/2606.00060v1
  - مرتبط به روش (walk-forward با هزینه) نه موضوع؛ متغیر funding ندارد.
- ✅ (قدیمی و ضعیف) **BitMex Funding Rate Correlation with Bitcoin Exchange Rate**. Nimmagadda et al., 2019. arXiv:1912.03270. https://arxiv.org/pdf/1912.03270
- ⚠️ **Trading Cryptocurrency Perpetual Futures with …** (عنوان کامل نامعلوم). https://zenodo.org/records/19132841/files/main.pdf
- ⚠️ **Perpetual Futures for Stocks: The SpaceX Pre-IPO Market**. arXiv:2609.05433. https://arxiv.org/pdf/2609.05433
- **پایان‌نامه:** پیدا نشد.

> **شکاف واقعی:** مقاله‌ی تأییدشده درباره‌ی **پیش‌بینی ML نرخ Funding** پیدا نشد (حتی با جست‌وجوی extended). برای شما فرصت نوآوری است، ولی در مرور ادبیات هم این شکاف را صریح بنویسید.

---

# بخش ششم: مهندسی و سیستم

## 19. چارچوب Backtesting

- ✅ (پایه) **The Probability of Backtest Overfitting**. Bailey et al., 2015, *Journal of Computational Finance*. https://papers.ssrn.com/abstract=2326253
- ✅ (پایه) **The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality**. Bailey & López de Prado, 2014, *J. Portfolio Management* 40(5):94-107. https://papers.ssrn.com/abstract=2460551
- ✅ **Spurious Predictability in Financial Machine Learning**. Nikolopoulos, 2026. arXiv:2604.15531. https://arxiv.org/pdf/2604.15531.pdf
  - ممیزی «falsification» روی داده‌ی بدون پیش‌بینی‌پذیری واقعی.
- ✅ **When Alpha Disappears: A One-Switch Benchmark for Decision-Time Leakage in Financial Backtests**. Zhang et al., 2026. arXiv:2605.23959. https://arxiv.org/pdf/2605.23959
- ✅ **Implementation Risk in Portfolio Backtesting: A Previously Unquantified Source of Error**. Yin et al., 2026. arXiv:2603.20319. https://arxiv.org/abs/2603.20319
  - مقایسه‌ی موتورهای بک‌تست؛ برای مقایسه‌ی کتابخانه‌ها (Backtrader، vectorbt ...) بسیار مرتبط.
- ✅ **The Impossible Trinity of Time-Series Validation**. Li, 2026. arXiv:2609.29530. https://arxiv.org/abs/2609.29530
- ✅ **The GT-Score**. Sheppert, 2026, *JRFM*. arXiv:2602.00080. https://arxiv.org/abs/2602.00080
- ✅ **AlgoXpert Alpha Research Framework**. Pham et al., 2026. arXiv:2603.09219. https://arxiv.org/abs/2603.09219
- ✅ **Interpretable Hypothesis-Driven Trading: A Rigorous Walk-Forward Validation Framework for Market Microstructure Signals**. Deep et al., 2025. arXiv:2512.12924. https://arxiv.org/abs/2512.12924
- ✅ **Hopfield Networks for Asset Allocation**. Nicolini et al., 2024. arXiv:2407.17645. https://arxiv.org/abs/2407.17645
  - مثال عملی CPCV با کتابخانه‌ی skfolio.
- ⚠️ López de Prado, *Advances in Financial Machine Learning* (Wiley, 2018): کتاب مرجع Purging/Embargo/CPCV؛ مستقیماً از خود کتاب ارجاع دهید.
- ⚠️ Arian, Norouzi & Seco, "Backtest Overfitting in the Machine Learning Era" (۲۰۲۴): فقط عنوان از جست‌وجوی خود نگارنده آمده؛ قبل از ارجاع تأیید کنید (SSRN 4778909).
- **پایان‌نامه**
  - ✅ *Robust Data Selection and Overfitting for Intraday Trading with Machine Learning*. Berto, 2024/25، ارشد، Università di Padova. https://thesis.unipd.it/handle/20.500.12608/101977

---

## 20. MLOps، Drift و بازآموزی

- ✅ **Domain Specific Concept Drift Detectors for Predicting Financial Time Series**. Neri, 2021. arXiv:2103.14079. https://ideas.repec.org/p/arx/papers/2103.14079.html
  - مقایسه‌ی ۷ آشکارساز drift روی SPY و KBE. **بیشترین ارتباط مستقیم.** عنوان و نویسنده از RePEc تأیید شد.
- ✅ **Retrain, Alert, or Rollback? A Three-Response Decision Framework for Production ML Under Concept Drift**. Sadeghian et al., 2026. arXiv:2611.02251. https://arxiv.org/abs/2611.02251 (عمومی، نه مالی)
- ✅ **When to Retrain: An Empirical Study of Retraining Policies for Streaming ML Under Concept Drift, Budget, and Latency Constraints**. Dasari. arXiv:2608.19488. https://arxiv.org/abs/2608.19488 (عمومی)
- ✅ **Multi-objective drift-aware MLOps agent for model retraining**. Valli V et al., 2026. arXiv:2611.10313. https://arxiv.org/abs/2611.10313 (عمومی)
- ⚠️ **Online Detection of Changes in Moment-Based Projections: When to Retrain Deep Learners or Update Portfolios?** Steland. arXiv:2302.07198. https://arxiv.org/pdf/2302.07198
- ⚠️ **On the impact of industrial delays when mitigating distribution drifts: an empirical study on real world financial systems**. https://orbilu.uni.lu/bitstream/10993/62929/1/on_the_impact_of_industrial_delays_when_mitigating_distribution_drifts_an_empirical_study_on_real_world_financial_systems.pdf
- **پایان‌نامه**
  - ✅ *Enhancing stock price prediction models by using concept drift detectors*. Sammut, 2021، BSc، University of Malta. https://www.um.edu.mt/library/oar/handle/123456789/92255

> **شکاف:** مقاله‌ی تأییدشده درباره‌ی MLOps مخصوص معاملات الگوریتمی پیدا نشد. سؤال پژوهشی شما باید روی مقایسه‌ی drift و بازآموزی در داده‌ی مالی تمرکز کند، نه صرفاً زیرساخت.

---

# بخش هفتم: روش‌های نوین

## 21. Causal ML برای سیگنال پایدار

- ✅ **Causality-Inspired Models for Financial Time Series Forecasting**. Oliveira et al., 2024. arXiv:2408.09960. https://arxiv.org/abs/2408.09960
  - انتخاب پیش‌بین با کشف علّی روی SPY؛ در بحران‌ها پایدارتر.
- ✅ **InvariantStock: Learning Invariant Features for Mastering the Shifting Market**. Cao et al. arXiv:2409.00671. https://arxiv.org/html/2409.00671v1
- ✅ **Causal Discovery in Financial Markets: A Framework for Nonstationary Time-Series Data**. Sadeghi et al., 2023. arXiv:2312.17375. https://arxiv.org/abs/2312.17375
- ✅ **Predicting Market Troughs: A Machine Learning Approach with Causal Interpretation**. Rao, 2025. arXiv:2509.05922. https://arxiv.org/abs/2509.05922 (DoubleML)
- ✅ **Context-Specific Causal Graph Discovery with Unobserved Contexts: Non-Stationarity, Regimes and Spatio-Temporal Patterns**. Rabel & Runge, 2026. arXiv:2511.21537. https://arxiv.org/pdf/2511.21537.pdf (خانواده‌ی PCMCI؛ غیرمالی)
- ✅ **Distribution Shift Is Key to Learning Invariant Prediction**. Zheng et al., AAAI 2026. arXiv:2601.12296. https://arxiv.org/html/2601.12296v1 (آزمایش‌ها غیرمالی)
- ✅ (پایه) **A Causal Perspective of Stock Prediction Models**. Xu et al. arXiv:2503.20987. https://arxiv.org/html/2503.20987v1
- ⚠️ **Trading with Time Series Causal Discovery**. arXiv:2408.15846. https://arxiv.org/html/2408.15846v2
- **پایان‌نامه:** پیدا نشد.

---

## 22. Foundation Modelهای سری زمانی در مالی

این حوزه بهترین پوشش را دارد و مقاله‌های ۲۰۲۶ زیادی هست.

- ✅ **Pretrained Time-Series Foundation Models for Financial Return Forecasting**. Noguer i Alonso et al., 2026. arXiv:2606.27100. https://arxiv.org/abs/2606.27100
- ✅ **Re(Visiting) Time Series Foundation Models in Finance**. Rahimikia et al., 2025 (بازنگری ۲۰۲۶). arXiv:2511.18578. https://arxiv.org/abs/2511.18578
  - مدل‌های آماده معمولاً از benchmarkهای قوی بدترند؛ pre-training مالی کمک می‌کند.
- ✅ **Do Time-Series Foundation Models Forecast Index-Futures Returns? A Preregistered Evaluation of Models, Metrics, and Input Representations**. Upadhyay et al., 2026. arXiv:2611.12141. https://arxiv.org/pdf/2611.12141
  - هیچ مدل zero-shot از پیش‌بینی «بدون تغییر» بهتر نبود.
- ✅ **Forecasting Realized Volatility with Time Series Foundation Models: A Comparison with Econometric Benchmarks**. Brini et al., 2026. arXiv:2607.05291. https://arxiv.org/pdf/2607.05291
- ✅ **Foundation Time-Series AI Model for Realized Volatility Forecasting**. Goel et al., 2025. arXiv:2505.11163. https://arxiv.org/abs/2505.11163
- ✅ **Time Series Foundation Models for Multivariate Financial Time Series Forecasting**. Marconi et al., 2025. arXiv:2507.07296. https://arxiv.org/abs/2507.07296
- ✅ **Kronos: A Foundation Model for the Language of Financial Markets**. Shi et al., 2025. arXiv:2508.02739. https://arxiv.org/pdf/2508.02739
- ✅ **FinCast: A Foundation Model for Financial Time-Series Forecasting**. Zhu et al., CIKM 2025. arXiv:2508.19609. https://arxiv.org/pdf/2508.19609
- **پایان‌نامه**
  - ✅ *Rethinking Models and Evaluations for Financial Time Series Forecasting*. Merk, دسامبر ۲۰۲۴، ارشد هوش مصنوعی، با ING (دانشگاه در صفحه ذکر نشده). https://didiermerk.github.io/assets/files/MSc_Thesis_DidierMerk.pdf
    - Chronos روی داده‌ی تراکنش خصوصی؛ دقت zero-shot خوب ولی کالیبراسیون احتمالاتی ضعیف.
  - ⚠️ سرنخ‌های باز‌نشده: https://theses.liacs.nl/pdf/2025-2026-KourntidisDDimitrios.pdf ، https://amslaurea.unibo.it/id/eprint/39602/ ، https://staff.fnwi.uva.nl/a.s.z.belloum/MSctheses/MScthesis_Xiaoxuan_Zhang.pdf

> **توجه:** چون این حوزه شلوغ و سریع‌الحرکت است و چند مقاله‌ی ۲۰۲۶ نتیجه‌ی منفی دارند، ایده‌ی ۲۲ را باید با یک زاویه‌ی مشخص (مثلاً نوسان، یا fine-tuning با LoRA، یا ارزیابی preregistered) متمایز کنید.

---

## 23. Explainable AI برای مدل‌های معاملاتی

- ✅ (پایه) **Empirical Asset Pricing via Machine Learning**. Gu, Kelly & Xiu, 2020, *Review of Financial Studies* 33(5):2223-2273. https://www.nber.org/papers/w25398
  - رتبه‌بندی اهمیت پیش‌بین‌ها سال‌به‌سال؛ الگوی کار برای ایده‌ی شما.
- ✅ **The Virtue of Complexity in Return Prediction**. Kelly, Malamud & Zhou, 2024, *Journal of Finance* 79(1):459-503. https://www.sfi.ch/en/publications/the-virtue-of-complexity-in-return-prediction
- ✅ **From Economic Explanation to Performance Improvement in Machine-Learning Portfolios**. Liang, Zohren & Cucuringu, 2026. arXiv:2610.15144. https://arxiv.org/abs/2610.15144
  - نزدیک‌ترین مقاله: اتریبیوشن ویژگی به عملکرد پرتفوی.
- ✅ **Counterfactual Explanation-Based Cryptocurrency Price Prediction**. Luo et al., 2026, *Entropy* 28(1):65. https://www.mdpi.com/1099-4300/28/1/65
- ✅ **Towards Explainable and Reliable AI in Finance**. Isufaj et al., 2025. arXiv:2510.26353. https://arxiv.org/abs/2510.26353v1
- ✅ (مرور) **A Survey of Explainable Artificial Intelligence (XAI) in Financial Time Series Forecasting**. Arsenault et al., 2024. arXiv:2407.15909. https://arxiv.org/html/2407.15909v1
- ✅ (مرور) **Explainable Artificial Intelligence for Economic Time Series: A Comprehensive Review and a Systematic Taxonomy of Methods and Concepts**. García-García et al. arXiv:2512.12506. https://arxiv.org/pdf/2512.12506v1
- ✅ **SHAP Stability in Credit Risk Management: A Case Study in Credit Card Default Model**. Lin et al., 2025. arXiv:2508.01851. https://arxiv.org/abs/2508.01851 (اعتبار نه بازده؛ مرجع روش پایداری)
- ✅ **GradCFA**. Sanderson et al., 2025, IEEE TAI. arXiv:2603.15373. https://arxiv.org/pdf/2603.15373 (عمومی)
- ⚠️ **GroupSegment-SHAP**. arXiv:2601.06114. https://arxiv.org/pdf/2601.06114
- ⚠️ **RegimeFolio**. arXiv:2510.14986. https://arxiv.org/pdf/2510.14986
- ⚠️ **Interpretable Deep Learning for REIT Return Forecasting** (*IJFS*). https://www.mdpi.com/2227-7072/14/3/73
- ⚠️ پایان‌نامه‌های احتمالی EUR (باز نشدند): https://thesis.eur.nl/pub/59449/Master_Thesis_Sam_Rigter_428904_final_version.pdf ، https://thesis.eur.nl/pub/59944/513098rh-thesis.pdf

> **شکاف:** مقاله‌ی تأییدشده‌ای که مستقیماً پایداری زمانی SHAP را برای مدل‌های بازده سهام بسنجد پیدا نشد. این یعنی ایده‌ی شما بکر است، ولی ممکن است ادبیاتش در نام‌های دیگری (مثل «feature importance instability») باشد.

---

# خلاصه: کدام ایده‌ها ادبیات قوی‌تر و کدام شکاف بزرگ‌تری دارند

| ایده | کیفیت منابع تأییدشده | شکاف مهم |
|---|---|---|
| ۲، ۳، ۴، ۲۲ | **خیلی خوب** (مقاله‌ی ۲۰۲۶ زیاد) | حوزه شلوغ است؛ باید زاویه‌ی تمایز داشته باشید |
| ۱، ۹، ۱۱، ۱۹ | خوب | ۱۱ و ۱۹: ارزیابی بعضی مقاله‌ها ضعیف است؛ به‌عنوان ضدمثال هم به کار می‌آیند |
| ۵، ۷، ۸، ۱۰، ۱۴، ۱۵ | متوسط | پایان‌نامه‌ی تأییدشده کم است |
| ۶، ۱۲، ۱۳، ۱۷، ۲۰ | متوسط تا ضعیف | ۶: مدل توزیعی؛ ۱۷: پیش‌بینی ریسک پیش از وقوع؛ ۲۰: MLOps مالی |
| ۱۶، ۱۸، ۲۱، ۲۳ | **ضعیف** | ۱۸: پیش‌بینی ML نرخ Funding؛ ۲۳: پایداری SHAP در بازده. هم فرصت نوآوری، هم ریسک نبود مرجع |

## پیشنهاد اجرایی برای شروع مطالعه

۱. برای ۲ تا ۳ ایده‌ی منتخب، فقط موارد ✅ را در Zotero یا Paperpile وارد کنید.
۲. از میان موارد ⚠️، فقط آن‌هایی را باز کنید که بعد از مطالعه‌ی اولیه واقعاً لازم می‌شوند.
۳. برای هر مقاله یک خط یادداشت بنویسید: «چه داده‌ای، چه baselineای، چه ارزیابی‌ای، آیا نشت داده دارد؟»
۴. پایان‌نامه‌های لیست‌شده را برای ساختار فصل‌ها و نحوه‌ی نگارش بخش ارزیابی ببینید، نه برای ارجاع اصلی.
