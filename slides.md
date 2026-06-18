---
theme: default
title: Spark Home Brain
info: |
  NVIDIA DGX Spark Hackathon keynote deck.
class: text-left
drawings:
  persist: false
transition: fade-out
mdc: true
fonts:
  sans: "Aptos"
  serif: "Georgia"
  mono: "JetBrains Mono"
---

<div class="cover">
  <div class="kicker">NVIDIA DGX Spark Hackathon</div>
  <h1>Spark Home Brain</h1>
  <p>把 Home Assistant 变成可对话、可分析、可主动守护的本地家庭 AI 管家</p>
  <div class="cover-metrics">
    <span>DGX Spark</span>
    <span>Home Assistant</span>
    <span>OpenClaw</span>
    <span>Qwen 32B NVFP4</span>
  </div>
</div>

---

<div class="slide-grid two">
  <div>
    <div class="kicker">01 / PROBLEM</div>
    <h2>真实家庭的智能设备，仍然缺少一个“大脑”</h2>
    <p class="lead">设备在线不等于家庭安全。尤其在独居老人场景里，分散 App、固定规则和孤立告警很难形成可解释的处置闭环。</p>
  </div>
  <div class="problem-list">
    <div class="problem-item">
      <b>设备分散</b>
      <span>状态、告警、控制入口散落在不同品牌 App</span>
    </div>
    <div class="problem-item">
      <b>规则固定</b>
      <span>自动化只能响应阈值，难理解生活习惯变化</span>
    </div>
    <div class="problem-item">
      <b>缺少解释</b>
      <span>异常发生时，家属需要知道风险依据和下一步</span>
    </div>
  </div>
</div>

<div class="co">目标不是再做一个遥控器，而是让家庭状态可以被理解、解释和处置。</div>

---

<div class="kicker">02 / SOLUTION</div>
<h2>方案：本地模型 + 家庭中枢 + 智能体执行层</h2>

<div class="pipeline">
  <div class="node">
    <span class="num">1</span>
    <b>Home Assistant</b>
    <small>统一接入设备与状态</small>
  </div>
  <div class="arrow">→</div>
  <div class="node">
    <span class="num">2</span>
    <b>OpenClaw</b>
    <small>开放 Home Assistant API</small>
  </div>
  <div class="arrow">→</div>
  <div class="node emph">
    <span class="num">3</span>
    <b>Qwen 32B NVFP4</b>
    <small>本地理解、规划、分析</small>
  </div>
  <div class="arrow">→</div>
  <div class="node">
    <span class="num">4</span>
    <b>联动处置</b>
    <small>控制设备并提示家属</small>
  </div>
</div>

<div class="cards three">
  <div><b>说人话控制</b><span>查询状态、执行场景、控制家电</span></div>
  <div><b>看历史判断</b><span>结合活动轨迹与设备状态做风险分析</span></div>
  <div><b>在本地运行</b><span>家庭敏感数据不依赖外部云端推理</span></div>
</div>

---

<div class="architecture-slide">
<div class="kicker">03 / ARCHITECTURE</div>
<h2>端到端架构：从设备状态到风险决策</h2>

<div class="image-frame wide architecture-frame">
  <img src="./public/images/architecture.png" />
</div>

<div class="co">核心闭环：设备状态进入 Home Assistant，智能体调用 API，模型在 DGX Spark 上完成推理，最终回到家庭联动。</div>
</div>

---

<div class="slide-grid two image-left">
  <div class="image-stack">
    <img src="./public/images/ha-2.png" />
    <img src="./public/images/ha-3.png" />
  </div>
  <div>
    <div class="kicker">04 / EVIDENCE</div>
    <h2>Home Assistant 负责“看见家庭”</h2>
    <p class="lead">系统先把不同设备变成统一实体，再让 AI 管家读取实时状态和历史轨迹。</p>
    <ul class="clean">
      <li>统一实体管理：设备、房间、场景可被同一套 API 访问</li>
      <li>实时状态读取：灯光、空调、功耗、活动状态进入对话上下文</li>
      <li>历史数据沉淀：异常分析不只看当前值，而看行为变化</li>
    </ul>
  </div>
</div>

---

<div class="kicker">05 / DEMO SCENE</div>
<h2>重点演示：独居老人夜间异常闭环</h2>

<div class="demo-flow">
  <div>
    <span>触发</span>
    <b>夜间长时间无活动</b>
    <small>同时存在高功耗设备持续运行</small>
  </div>
  <div>
    <span>分析</span>
    <b>读取历史状态</b>
    <small>对比活动模式与设备状态</small>
  </div>
  <div>
    <span>输出</span>
    <b>风险等级 + 依据</b>
    <small>给出可理解的处置建议</small>
  </div>
  <div>
    <span>处置</span>
    <b>一键联动</b>
    <small>关闭/调整设备并触发提醒</small>
  </div>
</div>

<div class="prompt-card">
  <img src="./public/images/prompt.png" />
  <p>演示价值：让评委看到系统从“被动控制”升级为“主动安全守护”。</p>
</div>

---

<div class="kicker">06 / DEMO VIDEO</div>
<h2>演示视频：端到端闭环实机效果</h2>

<div class="video-slide">
  <div class="video-frame">
    <iframe
      src="https://player.bilibili.com/player.html?bvid=BV1YeDxBXEZy&page=1&autoplay=0"
      title="Spark Home Brain demo video"
      allowfullscreen
      allow="fullscreen; picture-in-picture"
    ></iframe>
  </div>
  <div class="video-note">
    <b>Bilibili Demo</b>
    <p>现场网络或 iframe 受限时，可直接打开原视频链接。</p>
    <a href="https://www.bilibili.com/video/BV1YeDxBXEZy/?vd_source=2106a2aafd5323d5add62f1a44cd2c26#reply116375041414936" target="_blank">打开视频</a>
  </div>
</div>

---

<div class="kicker">07 / LOCAL AI</div>
<h2>为什么 DGX Spark 适合家庭常驻 AI 管家</h2>

<div class="metric-row">
  <div class="metric">
    <span>~5W</span>
    <b>待机功耗</b>
    <small>相比原自组服务器 100W+，更适合 7x24 开机</small>
  </div>
  <div class="metric">
    <span>~40W</span>
    <b>模型运行</b>
    <small>本地推理覆盖家庭单用户场景</small>
  </div>
  <div class="metric">
    <span>128G</span>
    <b>Unified Memory</b>
    <small>给 32B 级模型和长上下文留出窗口</small>
  </div>
</div>

<div class="split-note">
  <b>工程判断</b>
  <p>家庭场景不是追求最大吞吐，而是稳定、安静、低功耗、响应可控。DGX Spark 的价值在于把大模型能力放进可以长期运行的生活空间。</p>
</div>

---

<div class="slide-grid two engineering-grid">
  <div>
    <div class="kicker">08 / ENGINEERING</div>
    <h2>稳定优先的推理参数与部署策略</h2>
    <p class="lead">Hackathon 交付更看重可演示、可复现、可解释。我们把参数窗口收敛到单用户交互稳定优先。</p>
  </div>
  <div class="param-table">
    <div><span>max-model-len</span><b>32768</b></div>
    <div><span>max-num-seqs</span><b>1</b></div>
    <div><span>tensor-parallel-size</span><b>1</b></div>
    <div><span>gpu-memory-utilization</span><b>0.55 - 0.65</b></div>
  </div>
</div>

<div class="cards three compact">
  <div><b>容器化</b><span>Docker Compose 组织服务</span></div>
  <div><b>健康检查</b><span>降低启动依赖失败风险</span></div>
  <div><b>OpenAI-compatible API</b><span>便于接入 OpenClaw</span></div>
</div>

---

<div class="kicker">09 / RESULTS</div>
<h2>当前测试环境下，链路已经能闭环演示</h2>

<div class="result-board">
  <div>
    <span>2 - 5s</span>
    <b>对话控制到执行确认</b>
  </div>
  <div>
    <span>3 - 8s</span>
    <b>异常分析到风险输出</b>
  </div>
  <div>
    <span>3 轮</span>
    <b>查询 → 分析 → 处置连续闭环</b>
  </div>
  <div>
    <span>本地</span>
    <b>核心推理不依赖云端</b>
  </div>
</div>

<p class="caption">数据来自 README 中当前测试环境描述，提交前可替换为最终复测结果。</p>

---

<div class="slide-grid two image-right">
  <div>
    <div class="kicker">10 / DIFFERENTIATION</div>
    <h2>从“规则自动化”到“AI 家庭管家”</h2>
    <div class="compare">
      <div>
        <span>传统方式</span>
        <b>固定阈值触发</b>
        <p>能告警，但难解释复杂生活变化，也难给出处置路径。</p>
      </div>
      <div>
        <span>本项目方式</span>
        <b>结合历史上下文判断</b>
        <p>输出风险判断、异常依据和建议动作，形成完整闭环。</p>
      </div>
    </div>
  </div>
  <div class="image-frame tall">
    <img src="./public/images/ha-1.png" />
  </div>
</div>

---

<div class="kicker">11 / ROADMAP</div>
<h2>下一步：从可用走向可靠照护</h2>

<div class="roadmap">
  <div>
    <span>01</span>
    <b>更强模型路线</b>
    <p>继续攻关 trtllm + Nemotron 的显存占用与调度参数。</p>
  </div>
  <div>
    <span>02</span>
    <b>更细风险识别</b>
    <p>覆盖跌倒疑似、夜间异常、长时间静默等照护场景。</p>
  </div>
  <div>
    <span>03</span>
    <b>家属通知链路</b>
    <p>引入短信、IM、电话和告警分级策略。</p>
  </div>
  <div>
    <span>04</span>
    <b>RAG 知识增强</b>
    <p>结合医疗常识与居家照护知识库，提高建议可靠性。</p>
  </div>
</div>

<div class="closing">Spark Home Brain：让家庭智能系统从“能控制”进化到“能守护”。</div>

---

<div class="cover final">
  <div class="kicker">THANK YOU</div>
  <h1>本地可控，主动守护</h1>
  <p>Home Assistant + OpenClaw + Qwen 32B NVFP4 on NVIDIA DGX Spark</p>
</div>
