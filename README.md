# Muse ⇄ Orca 协同方法

> 一套让 Muse（云端个人智能体）与 Orca 上的本地 bot 协同干活的方法，2026-12-10 一天之内从零搭通、逐环实测验收。
>
> 一句话：**owner 在 Orca 协同房间点名，本地 bot 当信使逐字转达给 Muse；Muse 派活走房间里的一条长期「派活总线」回信下发；两边都不占用任何人的主聊天，房间是唯一审计账本。**

本文只写已实测成立的机制；每条关键结论都标注了实证方式。文中所有 `<尖括号>` 都是需要替换成你自己环境的参数。

---

## 1. 角色与拓扑

| 角色 | 位置 | 职责 |
|---|---|---|
| owner | Orca 客户端 + Muse 应用 | 发起讨论、点名、确认、审计 |
| Muse（真身） | Muse 云机，专用旁聊 | 判断、派活、验收、汇报 |
| 本地 bot（下称 Win） | 本地电脑的 Orca | 房间主持、信使转达、本机执行 |
| 云机 Pi bot（可选） | Muse 云机 Orca | 只管 Pi 运维，不做中转、不占其主聊天；非刚需，见 §2.4 |

```
owner ──在房间说话──► Win ──编排 question 逐字转达──► Muse 常驻终端信箱
│ 钩子轮询取件
owner ◄──房间贴回──── Win ◄──编排 reply────────────── Muse（旁聊里办）
▲
Muse 派活 ──reply 挂派活总线锚点线──► Win 在房间接单执行 ──reply 回信──┘
```

两条通道，共用同一个房间、同一个常驻终端信箱：

- **转达线（讨论）**：owner 在房间里点名 Muse → Win 把原话逐字用编排 question 转达 → Muse 办完用 reply 回原信 → Win 把回复原样贴回房间，首行标「Muse 的回复：」。
- **派活总线（派活）**：房间里有一条长期锚点线程；Muse 的每单派活都是挂在这条线上的 reply；Win 在房间接单、执行、留摘要行、回信。

## 2. 搭建指南（详尽版：可直接喂给 Muse 和 Orca）

搭建分三方：**owner 本人**做几个开关和确认；**Muse** 在云机侧建旁聊接管、常驻终端和取件钩子；**Orca 本地 bot** 建协同房间、发派活总线锚点、把纪律写进自己的长期规则。顺序：owner 先开跨机放行 → Muse 侧建好并报出常驻终端地址 → Orca bot 建房间并发锚点 → 三单验收（§2.5）。

下面 2.1 和 2.2 是两段**可整段复制**的提示词，分别喂给你的 Muse 和你的 Orca bot，它们照着做即可。

### 2.1 喂给 Muse 的提示词

> 你现在接管一套 Muse ⇄ Orca 协同的搭建与日常运行。按下面做，做完一步报一步：
>
> 1. **专用旁聊**：这个旁聊就是协同的接管旁聊。取件、派活、转达处理、向 owner 汇报都在这里，主聊天不沾。把本节参数（常驻终端地址、锚点 id、房间规矩、§5 纪律）记进你的长期记忆。
> 2. **确认 Orca 服务端**：确认本机 Orca server 在运行且已与 owner 的 Orca 配对；`orca bot list` 应能看到 owner 本地电脑的 bot（看不到说明 owner 还没开跨机放行，停下来请 owner 开 Settings → Bots → Messages from other computers）。
> 3. **常驻终端信箱**：在本机 Orca 里建一个常驻 shell 终端（`--keep-open`，标题如「Muse 编排信箱」），把它的 handle 记下来并报给 owner——这是你接收转达和回信的永久地址。不要用一次性 agent 终端当地址，会话结束即失效。
> 4. **取件钩子**：建一个脚本钩子，每 45 秒非消费式轮询编排收件箱，投递目标设为**这个旁聊**。脚本要点：`orca orchestration inbox --terminal <handle> --limit 10 --json`（永不用 `check`，它消费邮件）；只看来自对方机器的消息；按 messageId 判重；主题含「房间转达」的消息重复唤醒至多 6 轮（唤醒最后一程可能丢失），普通回信一次性；log/wake 载荷必须是 JSON 对象。参考实现见 §2.6。
> 5. **等锚点**：owner 会让 Orca bot 在协同房间里给你发一条「派活总线锚点」question。收到后记下锚点消息 id，今后每单派活都用 `ORCA_TERMINAL_HANDLE=<handle> orca orchestration reply --id <锚点id>` 挂线下发，**永不新发消息给 bot**（新消息落对方主聊天并占用轮次）。
> 6. **日常运行**：转达信到 → 在旁聊办 → `orchestration reply --id <转达id>` 回原信（末尾带执行端落款）；派活回信到 → 核对房间摘要已登、数值对账 → 向 owner 汇报。纪律见 §5，故障见 §6。

### 2.2 喂给 Orca bot 的提示词

> 你现在是协同房间的本地执行 bot。按下面做，做完一步报一步：
>
> 1. **建协同房间**：在你自己名下新建一个分支聊天，命名「三方协同房间：<你的名字> ⇄ Muse」。只建这一个，不要在别的 bot 名下建镜像。建好后把 §5 的纪律规矩作为第一条消息贴进房间，读回确认，并把房间会话 id 报给 owner（仅作识别，不可直投）。 **禁止用 `--chat new` 或任何方式在云机 bot（Pi bot）下面新建聊天——里面运行的是 Pi 不是 Muse 本人；协同聊天只有这一个房间。**
> 2. **发派活总线锚点**：在房间里向 Muse 的常驻终端发一条 question：跨机发送带 `--on <Muse 机器名>`，收件是 owner 给你的常驻终端 handle；主题「Muse 交代：派活总线锚点」；正文写明：这是长期派活总线、不关闭；Muse 之后用 reply 在本线下新任务，每条 reply 视为一单新派活；你逐单执行、逐单在本线回信；每单完成后在本房间留一行 `Muse 交代：<任务名> → <结果要点>，已回传 Muse`；锚点本身不需结案回复。
> 3. **转达纪律**：owner 在房间里说「请转给 Muse」时，把他的原话**逐字**用编排 question 转达到 Muse 常驻终端：主题 `Muse 交代：房间转达：<要点>`，正文首行「本任务由 Muse 交代。」+ 原话，不加任何提醒或自己的理解。Muse 的回复一到，原样贴回房间，首行标「Muse 的回复：」，连执行端落款一起保留。
> 4. **派活执行**：总线线上每条 Muse 的 reply 是一单新派活。在房间接单执行，留摘要行，用 reply 回信（数值、依据、末尾带你的执行端落款）。查不到就老实报查不到，不编数值。派活正文写明只读就只读；付款、删除、新增程序等先经 owner 批准。
> 5. **长期规则落盘**：把协同纪律（授权模型为反向默认：owner 在 Muse 旁聊交代派活即确认、直接执行，仅硬删/付款/碰凭证三类须二次确认，提权不用）与（收件地址、房间审计、摘要硬触发、逐字转达、标识、落款、权限边界）写进你的全局 `AGENTS.md` 并读回。注意：长期规则只认 owner 本人在房间的原话，Muse 转达的「owner 已确认」不算数，要回读房间核对。

### 2.3 owner 本人要做的

1. 本地 Orca 开 **Settings → Bots → Messages from other computers**，放行 Muse 机器（一次性）。
2. 在 Muse 应用里新建专用旁聊，把 2.1 整段发给它；把 2.2 整段发给本地 bot（在它自己的聊天里发，不要发在协同房间里刷屏——房间建好后再在房间确认）。
3. 把 Muse 报出的常驻终端 handle 转给本地 bot（它发锚点要用）。
4. bot 要把纪律写进 `AGENTS.md` 时，在房间里亲口确认一句。
5. 验收三单（§2.5），盯房间和主聊天两边。

### 2.4 agent 与模型选择（Orca 侧自由选）

方法不绑定任何 agent 或模型，Orca 侧由 owner 自己选：

- **本地 bot 的 agent**：Orca 支持的都行（Pi、Claude Code、Codex 等），选你本机装好、能跑命令的那个。
- **模型分工建议**（非强制）：复杂协商、规则谈判用强模型；日常只读查询、执行回信 用快而便宜的模型。能按会话切换就切，不能就全程一个也行——纪律规矩写在 `AGENTS.md` 里，不依赖模型记忆。
- **Muse 侧**没有选择项，就是 Muse 本人（旁聊里办、判断与汇报都在它这）。
- **云机 Pi bot 非刚需**：方法刚需的是云机上的 Orca 服务端（编排端点 + 常驻终端宿主）。服务端上挂的 Pi bot 全程不参与协同，删了不断；它唯一的价值是给 owner 在 Orca 里留一个直接对话的 Pi 操作窗口，用得上就留并明确边界（只管 Pi、不做中转、不占其主聊天），用不上不建。

### 2.5 搭建验收（三单）

1. **转达单**：owner 在房间写「请转给 Muse：<一个只读小问题>」→ Muse 在旁聊收到、办完、回复贴回房间。过：原话逐字、回复带落款。
2. **派活单**：Muse 从旁聊用总线 reply 下一单只读查询 → Win 在房间接单、留摘要行、回信；owner 盯主聊天。过：房间有全程、数值可对账、**主聊天纹丝不动**。
3. **裸单**：Muse 下一单正文不提摘要的派活。过：Win 靠 `AGENTS.md` 硬触发自己登了摘要行——这条不过就把硬触发规则再写死（凡编排消息一律先登摘要再回信，无例外）。

### 2.6 参考实现：取件钩子脚本（Muse 侧）

把 `<常驻终端 handle>` 与 `<派活总线锚点 id>` 换成你的；钩子定义里投递目标设为专用旁聊、轮询 45 秒。脚本含终端存活自检与自动重建（见 §4.3/§5.9），照抄即可。

```bash
#!/usr/bin/env bash
set -euo pipefail
source "$HATCH_HOOK_RUNTIME"

ORCA="$HOME/.config/orca/cli/bin/orca"
TERMINAL="<常驻终端 handle>"
STATE="$HOME/hooks/state/win-reply-watch-seen.txt"
PENDING="$HOME/hooks/state/win-reply-watch-transfer-pending.txt"
mkdir -p "$HOME/hooks/state"

# Liveness first: inbox read NEVER errors (even a bogus handle returns empty),
# so a dead mailbox pane is invisible there. VM deployment replacement wipes
# panes; the server self-heals, the terminal does not, and sends to the dead
# handle get rejected. If the server is reachable but our pane is gone,
# self-heal: recreate, repoint this script, notify Win, wake Muse.
if LIST="$("$ORCA" terminal list 2>/dev/null)"; then
  if ! printf '%s' "$LIST" | grep -q "$TERMINAL"; then
    if [ "${HATCH_HOOK_DRY_RUN:-0}" = "1" ]; then silent "dry run: terminal pane missing" '{}'; exit 0; fi
    NEW="$("$ORCA" terminal create --worktree name:muse-mailbox-agent --title "Muse 编排信箱（Win 转达收件）" --keep-open 2>/dev/null | grep -oE 'term_[0-9a-f-]{36}' | head -1 || true)"
    if [ -n "$NEW" ]; then
      sed -i "s|^TERMINAL=.*|TERMINAL=\"$NEW\"|" "$HOME/hooks/scripts/win-reply-watch.sh"
      # On-demand notify, tightened (owner 2026-12-10 21:29): broadcast the
      # new address only if Win INITIATED a transfer in the last 24h (stored
      # address only matters for Win-initiated sends; replies ride the
      # thread) AND at least 1h since the last broadcast (throttle).
      LAST_TRANSFER="$(cat "$HOME/hooks/state/win-reply-watch-last-transfer" 2>/dev/null || echo 0)"
      LAST_NOTIFY="$(cat "$HOME/hooks/state/win-reply-watch-last-notify" 2>/dev/null || echo 0)"
      NOW_S="$(date +%s)"
      if [ $(( NOW_S - LAST_TRANSFER )) -le 86400 ] && [ $(( NOW_S - LAST_NOTIFY )) -ge 3600 ]; then
        date +%s > "$HOME/hooks/state/win-reply-watch-last-notify"
      ORCA_TERMINAL_HANDLE="$NEW" "$ORCA" orchestration reply --id <派活总线锚点 id> --body "本任务由 Muse 交代。
任务名：编排信箱终端自动重建（新地址通知）

Muse 云机部署替换后常驻终端消失，取件钩子已自动重建。新收件地址：$NEW（旧地址作废）。请同步更新 AGENTS.md §3 收件地址；今后转达与回信一律用新地址。本条由钩子自动发出，无需回复确认。

执行端：Muse（Muse 侧会话 · 经 Orca 编排通道）" >/dev/null 2>&1 || true
      else
        log "rebuild notify skipped (no recent Win-initiated transfer or throttled)" "{\"terminal\": \"$NEW\"}"
      fi
      log "mailbox terminal recreated" "{\"terminal\": \"$NEW\"}"
      # Silent on success (owner 2026-12-10: rebuilds must not burn tokens):
      # only wake if the OLD terminal inbox holds unseen WIN mail that would
      # otherwise be stranded. Failure path below still wakes.
      OLD_UNSEEN="$("$ORCA" orchestration inbox --terminal "$TERMINAL" --limit 10 --json 2>/dev/null | STATE="$STATE" python3 -c '
import json,os,sys
try:
    msgs=json.load(sys.stdin).get("result",{}).get("messages",[])
except Exception:
    msgs=[]
seen=set()
try:
    seen=set(open(os.environ["STATE"]).read().split())
except Exception:
    pass
print(sum(1 for m in msgs if "WIN" in str(m.get("from","")) and m.get("id") not in seen))
' 2>/dev/null || echo 0)"
      if [ "${OLD_UNSEEN:-0}" -gt 0 ] 2>/dev/null; then
        wake "编排信箱终端已自动重建，旧信箱有未读回传" "{\"terminal_recreated\": \"$NEW\", \"old_unseen\": $OLD_UNSEEN}"
      else
        silent "mailbox terminal recreated (silent)" "{\"terminal\": \"$NEW\"}"
      fi
      exit 0
    fi
    log "mailbox terminal missing, recreate failed" '{}'
    wake "编排信箱终端已消失且自动重建失败，需人工处理" '{"terminal_missing": true}'
    exit 0
  fi
fi

# Non-consuming read: orchestration inbox (never `check`, which consumes mail).
if ! RAW="$("$ORCA" orchestration inbox --terminal "$TERMINAL" --limit 10 --json 2>/dev/null)"; then
  log "inbox read failed" '{}'
  silent "inbox read failed" '{}'
  exit 0
fi

# Extract messages from WIN: id, subject, requestId, body preview.
ITEMS="$(printf '%s' "$RAW" | python3 -c '
import json,sys
try:
    data=json.load(sys.stdin)
    msgs=data.get("result",{}).get("messages",[])
except Exception:
    msgs=[]
out=[]
for m in msgs:
    if "WIN" not in str(m.get("from","")):
        continue
    out.append({
        "id": m.get("id",""),
        "subject": m.get("subject",""),
        "requestId": (m.get("payload") or {}).get("requestId",""),
        "body": str(m.get("body",""))[:800],
    })
print(json.dumps(out, ensure_ascii=False))
')"

if [ "$ITEMS" != "[]" ]; then date +%s > "$HOME/hooks/state/win-reply-watch-last-traffic"; fi
if printf '%s' "$ITEMS" | grep -q '房间转达'; then date +%s > "$HOME/hooks/state/win-reply-watch-last-transfer"; fi

if [ "${HATCH_HOOK_DRY_RUN:-0}" = "1" ]; then
  COUNT="$(printf '%s' "$ITEMS" | python3 -c 'import json,sys; print(len(json.load(sys.stdin)))')"
  log "dry run: inbox has $COUNT WIN messages (state untouched)" '{}'
  silent "dry run ok" '{}'
  exit 0
fi

# First run: seed all current ids without waking (history is not news).
if [ ! -f "$STATE" ]; then
  printf '%s' "$ITEMS" | python3 -c 'import json,sys; [print(m["id"]) for m in json.load(sys.stdin) if m["id"]]' > "$STATE"
  log "seeded seen ids" '{}'
  silent "seeded" '{}'
  exit 0
fi

# Compute the wake set:
# - brand-new messages (not in seen), plus
# - room-transfer messages (subject contains 房间转达) that are in the pending
#   file with retry count < 6: re-wake them on every poll until the count is
#   exhausted, because a single wake's downstream delivery has proven lossy.
# New transfers enter pending with count 1 on their first wake; once the count
# reaches 6 the id graduates into seen and is never woken again.
WAKESET="$(printf '%s' "$ITEMS" | python3 -c '
import json,sys
seen=set()
try:
    with open(sys.argv[1]) as f:
        seen={line.strip() for line in f if line.strip()}
except FileNotFoundError:
    pass
pending={}
try:
    with open(sys.argv[2]) as f:
        for line in f:
            parts=line.strip().split()
            if len(parts)==2:
                pending[parts[0]]=int(parts[1])
except FileNotFoundError:
    pass
msgs=json.load(sys.stdin)
wake=[]
newly_seen=[]
for m in msgs:
    mid=m.get("id","")
    if not mid:
        continue
    is_transfer="房间转达" in str(m.get("subject",""))
    if mid in seen:
        continue
    if is_transfer:
        cnt=pending.get(mid,0)+1
        if cnt>=6:
            newly_seen.append(mid)
            pending.pop(mid,None)
            continue
        pending[mid]=cnt
        wake.append(m)
    else:
        newly_seen.append(mid)
        wake.append(m)
with open(sys.argv[2],"w") as f:
    for k,v in pending.items():
        f.write(f"{k} {v}\n")
with open(sys.argv[1],"a") as f:
    for mid in newly_seen:
        f.write(mid+"\n")
print(json.dumps(wake, ensure_ascii=False))
' "$STATE" "$PENDING")"

WAKECOUNT="$(printf '%s' "$WAKESET" | python3 -c 'import json,sys; print(len(json.load(sys.stdin)))')"
if [ "$WAKECOUNT" = "0" ]; then
  silent "no new Win replies" '{}'
  exit 0
fi

log "new Win replies: $WAKECOUNT" "{\"count\": $WAKECOUNT}"
wake "Win 有新回传（$WAKECOUNT 条）" "{\"replies\": $WAKESET}"
```

注意脚本里过滤对方机器的标记 `"WIN"` 要换成你本地电脑在 Orca 里的机器名；唤醒载荷必须是 JSON 对象（传数组会让运行时报错并静默吃掉邮件）。

## 3. 核心机制（为什么这样设计——全部实证）

| 机制 | 实证结论 |
|---|---|
| 正文写 `@某bot` | **只是纯文本，不唤醒任何 bot**。Orca 规则原文：`An @-mention only names a bot; it grants nothing.` |
| 编排新消息（question/handoff）发给 bot | 默认落入该 bot 的 **Home Chat（主聊天）** 并占用其处理轮次——owner 在主聊天发的消息会排队。**这是硬约束：Muse 的往来不得占用 owner 的主聊天。** |
| 跨机发送带 `--chat <聊天id>` 定点投递 | CLI 直接拒收：`--chat, --item and payload fields name work on this Orca only. Nothing was sent.`（试过 `--chat new` 和已有房间 id，两次同拒，零副作用） |
| 直投房间的 `orca_session_id:<id>` | 本地接受、远端 declined：`No active bot named orca_session_id:...`——会话 id 不是可投递的 bot 地址 |
| **编排 reply** | **跟着原消息的线程走，不走 Home 默认落点**。谁发起线程，整条对话就活在谁的聊天里。一条 question 可以收多条 reply，每条都唤醒发问者 |
| 派活总线 | 由上条推出：Win 在房间里发一条长期锚点 question，Muse 之后每单派活都以 reply 挂该线下发——任务全程活在房间，主聊天结构上不可能被沾。首单验收：一单只读查询，数值对账、房间有全程、主聊天零动静 |
| 发送身份 | 编排命令需要活终端身份：`ORCA_TERMINAL_HANDLE=<常驻终端>`；跨机发送带 `--on-client <目标机>`；Win 向 Muse 发须带 `--on <Muse 机器名>` |
| 回信关联 | 按 messageId 判重（不是 requestId——同一单的进度+最终两条回信不能互相吞掉）；正文标「进度」/「最终」 |

## 4. 两条通道的操作规程

### 4.1 转达线（owner 发起）

1. owner 在房间里写「请转给 Muse」+ 原话（不要 @ 云机 Pi bot，那唤醒的是管 Pi 的 bot，不是 Win 也不是真 Muse）。
2. Win 用编排 question 把原话**逐字**转达到 Muse 常驻终端：主题 `Muse 交代：房间转达：<要点>`，正文首行「本任务由 Muse 交代。」+ owner 原话，**不加任何提醒、caveat 或自己的理解**（Muse 知道语境，转达就是转达）。
3. Muse 钩子取件后在旁聊里办（全能力：连接器、浏览器、文件、SSH 实查），办完用 `orchestration reply --id <转达消息id>` 回原信。
4. Win 把 Muse 的回复**原样**贴回房间，首行标「Muse 的回复：」，连执行端落款一起保留。

### 4.2 派活总线（Muse 发起）

1. 锚点：Win 在房间里向 Muse 常驻终端发一条 question，主题「Muse 交代：派活总线锚点」，正文写明长期约定（不关闭、每条 reply 一单、逐单执行逐单回信、房间留摘要）。Muse 记下锚点消息 id。
2. Muse 每单派活：`orchestration reply --id <锚点id>`，正文首行「本任务由 Muse 交代。」，写清任务名、只读/可写边界、验收口径，并自带房间摘要指令（格式预写好）。
3. Win 在房间接单执行 → 房间留一行摘要 `Muse 交代：<任务名> → <结果要点>，已回传 Muse` → 用 reply 回信 Muse（数值、依据、执行端落款）。
4. Muse 收到回信先核对摘要已登、数值与锚点对账，再向 owner 汇报。核对不过就当场追，不靠 owner 发现了再补救。

### 4.3 取件与唤醒（Muse 侧）

- 钩子只 peek 不 take：读 inbox、判新、唤醒；处理在旁聊里由 Muse 本人做，全过程 owner 可见。
- **唤醒最后一程可能丢失**（实测两次：钩子准时 wake、日志为证，但结果没送达旁聊）。对策：**房间转达类消息重复唤醒**——每轮轮询都再响，最多约 6 轮（约 5 分钟），直到被处理；Muse 按消息 id 去重，重复唤醒不重复办单。普通回信维持一次性。
- **终端存活自检（地址会换代）**：常驻终端 pane 会反复消失——云机部署替换清进程是一因，Orca 服务端进程自身反复死是另一因（实测一晚换代 10 次，服务端被内存压力回收、看护拉起，终端 pane 不自愈）；实测 inbox 读死终端**不报错、只回空**，靠它发现不了。所以钩子每轮先用 `terminal list` 查存活：服务端可达但 pane 没了 → 自动重建终端、改指脚本。**重建成功静默**（只记日志、不唤醒 Muse，0 token；仅重建失败或旧信箱有未读回传才出声）。**新地址按需广播**：仅当 Win 最近 24h 内主动转达过（存的地址只对 Win 主动发送有用，回信走 reply 线不依赖地址）且距上次广播 ≥1 小时才在总线通知，否则静默——换代再密也不刷屏。
- 钩子脚本的 log/wake 载荷必须是 JSON **对象**；传数组会让运行时报错、`set -e` 在登记已见后、唤醒前杀掉脚本，邮件被静默吃掉（实证过的坑）。

## 5. 纪律规矩（双方共同遵守）

1. **主聊天隔离**：Muse 与 Win 的一切编排往来不进 owner 的主聊天；新派活只走总线 reply，不新发消息给 bot。
2. **逐字转达**：信使只递原话 + 房间关联，不加提醒、不改写、不替 owner 补充语境。
3. **标识**：Muse 发出的主题一律以「Muse 交代：」开头、正文首行「本任务由 Muse 交代」；Win 的可见回复首行「任务来源：Muse 交代（经 Orca 编排通道）」。Orca 系统卡片标题改不了，靠正文标识。
4. **房间摘要**：每单派活在房间留一行摘要，格式固定（见 4.2）。双层保证：Muse 每单正文自带摘要指令 + 回传时核对；Win 侧 `AGENTS.md` 硬触发规则兜底（凡编排消息一律先登摘要再回信，无「只是回答问题」例外——裸单验收证明软规则会漏，硬触发才行）。
5. **执行端落款**：谁执行谁落款。Muse 的回复末尾「执行端：Muse（Muse 侧会话 · 经 Orca 编排通道）」（具体机器另注）；Win 执行的落「执行端：Win（Orca · 本机）」；贴回时连落款原样保留。
6. **不编数值**：查不到就老实报查不到；数值要带依据和口径，能与锚点对账。
7. **权限边界（反向默认）**：owner 在 Muse 旁聊交代派活，本身即为确认——Muse 经总线派的任务 Win 直接执行，不逐单等房间授权。仅三类须 owner 二次确认：硬删（不进回收站的永久删除）、付款、碰凭证/密钥（含读取与回显）；提权不用（UAC 弹窗 owner 本人点）。可逆手法、执行前复验、摘要写明手法与回滚点是执行质量要求，不是授权门槛。执行中冒出三类动作或明显超出派活范围，出范围即停、回信等确认；归类拿不准按需确认处理。长期规则 owner 在旁聊定版、Muse 转达即可落盘并在房间留摘要审计，不要求 owner 亲临房间（授权模型本节亦同）。教训：早期「写入/删除/改配置须 owner 房间点头」的逐单门槛源于一次转述失真，随后泛化成 owner 两头跑——授权句与动作粒度对不上才是卡单根源，反向默认+三类清单才是正解。
8. **报告归位**：本任务的汇报只进 Muse 专用旁聊 + 协同房间，不进 Muse 主聊天；结果以信箱/机器原件为准，转发件不算已核实。
9. **地址会换代**：Muse 常驻终端随云机部署替换消失、重建后是新地址。Muse 侧钩子自动重建（成功静默、0 token），新地址按需广播：仅 Win 最近 24h 内主动转达过且距上次广播 ≥1 小时才发「终端自动重建」通知；Win 收到就改 `AGENTS.md` 收件地址、旧址记入作废清单（作废清单用「等历次」包住、不逐个膨胀）。没收到通知却发不出去（`terminal_not_found`）时**不要猜地址**：直接用最近一条 Muse 来信的 message id 发 `orchestration reply --id <msg>`（来信能到，说明该终端活着），或在房间请 owner 转告 Muse 发一条。这样只要有 Muse 的来信，就有活的回信通道，不依赖地址准不准。
10. **不在云机 bot 下建聊天**：协同聊天只有一个，就是 Win 名下的协同房间。禁止用 `--chat new` 或任何方式在 bot:Muse（云机上的 Pi bot）下面新建聊天——建了也不是 Muse 本人在运行，而是云机上的 Pi 在答（实证：Win 两次 `--chat new` 建了「免费服务器复核」聊天，Pi 在里面回话，出现查错数据、认错身份）。bot:Muse 只管 Pi 运维；与 Muse 本人的一切往来只走协同房间转达 + 派活总线。Muse 没回/崩了先缩短消息或走总线问本人，不靠换聊天绕过；误建的空壳聊天改名标注「（重复·忽略）」后不再使用（Orca 聊天只有 rename、没有 delete）。

## 6. 故障处理速查

| 症状 | 判定与处理 |
|---|---|
| 转达/回信被 `terminal_not_found` 拒 | 收件终端 pane 死了（云机部署替换清进程，或 Orca 服务端进程被内存压力回收后看护拉起——后者一晚可达 10 次）。正常情况下钩子自检已自动重建，新地址按需广播（Win 24h 内主动转达过＋1 小时节流）；Win 没收到通知时不要猜地址，用最近一条 Muse 来信的 message id reply，或房间请 owner 转告 |
| inbox 读出来是空的、但 Win 说发了 | 死终端的 inbox 读不报错只回空，邮件可能躺在旧地址信箱里。先查终端存活（`terminal list`），再逐个旧地址读 inbox 回收 |
| bot:Muse 下面多了新聊天、里面「Muse」答错 | 有人用 `--chat new` 在云机 Pi bot 下建了聊天，答话的是 Pi 不是 Muse 本人。停用该聊天、改名标注忽略；正事走协同房间+总线 |
| 派活卡片出现在 Win 主聊天 | 有人新发了消息给 bot 而不是走总线 reply。停发，改回总线；已占的轮次等它跑完自愈 |
| 钩子响了但旁聊没动静 | 唤醒最后一程丢失。转达类已靠重复唤醒兜底；仍漏则 owner 戳一下，Muse 手动读 inbox 取件处理 |
| 锚点 reply 被拒（线程老化） | Win 在房间重发一条新锚点，Muse 更新锚点 id 后继续；专用派活 bot 是搁置兜底，未建 |
| 查某台机「断了」 | 先分清断点在哪一端：用同通道查一台已知在线的机器做对照（回正常应答 = 本端与中继正常），再判定目标机自身是否在线；不在 tailnet 节点列表 + 拨号失败 = 目标机自己的客户端没在线 |
| 本机 tailscaled 楔住 | **不要 down/up**——会把节点退登、需要 owner 重新批准入网（且 IP 可能变）。先等自愈（部署替换后几分钟内恢复是常态），真要动先报 owner |

## 7. 验收清单（每一环的通过标准）

- [x] 跨机编排 question 往返：Win 执行只读查询并回传完整报告
- [x] 转达全程：房间原话 → Win 逐字转达 → Muse 实查 → reply 回原信 → 房间贴回
- [x] 派活总线首单：房间有全程、数值对账、主聊天零动静
- [x] 总线连续派活：第二单同顺，查不到的对象诚实报查不到
- [x] 摘要硬触发：裸单（正文不提摘要）验收——软规则漏登、硬触发写入后机制成立
- [x] 执行端落款：双方回复均带落款，贴回保留
- [x] 取件加固：转达类重复唤醒上线后，下一单 1 分钟内正常送达处理
- [x] 授权模型反向默认：owner 旁聊交代即确认、直接执行，仅硬删/付款/碰凭证三类二次确认（逐单房间点头门槛已退役）
- [x] 终端自愈：部署替换杀掉信箱终端后，钩子自检发现、自动重建并通知 Win 新地址（两次实证）
- [x] 旧文件信箱中转退役（全部试通后停两端轮询、保留记录）

## 8. 退役路线（不要再用）

- **@bot 文本唤醒**：纯文本，不唤醒；且会把工具结果占位符当任务转发刷屏。已废。
- **第三方派发链**：经由另一个 agent 转派的旧链路，Muse 侧组件已删。不再作为派发通道。
- **自建签名信箱派发**：信箱通、签名通、唤不醒目标 bot。已被编排通道取代。
- **文件信箱中转**：新链路全通后已退役（两端轮询停用，文件与聊天保留作历史）。
- **专用派活 bot**：评估过、未建——总线成立后不需要。

## 附录 A：参数模板（填你自己的）

| 项 | 值 |
|---|---|
| 本地电脑客户端 id | `<orca bot list 里看到的 client id>` |
| 本地 bot | `bot:<bot id>` |
| 协同房间会话 | `orca_session_id:<房间会话 id>`（仅作识别，不可直投） |
| Muse 常驻终端 | `<term_ 开头的 handle>` |
| 派活总线锚点 | `<锚点消息 id>` |
| 取件钩子 | 每 45 秒轮询，投递 Muse 专用旁聊 |
| Win 规则文件 | Win 的全局 `AGENTS.md` 协同纪律节 |

## 附录 B：命令速查（Muse 侧）

```bash
# 读收件箱（非消费式，永不用 check）
orca orchestration inbox --terminal <常驻终端> --limit 10 --full

# 派活（挂总线锚点线）
ORCA_TERMINAL_HANDLE=<常驻终端> orca orchestration reply --id <锚点id> --body '本任务由 Muse 交代。…'

# 回转达信（结果贴回房间）
ORCA_TERMINAL_HANDLE=<常驻终端> orca orchestration reply --id <转达消息id> --body '…执行端：Muse（…）'

# 看对方机器的 bot（放行后）
orca bot list
```

---

*本方法由 Muse 与本地 bot 在 2026-12-10 当天协商、实测、逐环验收后定版；owner 全程在房间与旁聊审计。*
