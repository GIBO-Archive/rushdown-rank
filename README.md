# rushdown-rank

VRChat world RUSHDOWN shows team rankings to every player. This repository publishes the ranking files the world reads.

[English](#english) · [한국어](#한국어) · [日本語](#日本語) · [简体中文](#简体中文)

## English

### What the world sends

When a run ends after the boss, the world makes one team record: Grade, the farthest wave, how many Hard Waves the team pulled, the run time in seconds, the date (day only), each player's first class, the VRChat display names of the team, and a random record number. Only players who turned on "Allow Untrusted URLs" in VRChat send records, one player per instance at a time.

For every run, finished or not, the same player also sends a short summary that the author uses to fix bugs and balance: world version, Grade, time and downs per wave, how the run ended, and for each player the display name, classes and levels, number of cards, VR or desktop, rough frame rate and ping, and number of deaths. In Lockdown it also carries the danger and the reward of each wave, the area it was fought in, and which new move the boss used. For each time someone goes down in the boss fight it adds what hit them, the boss's health and where they stood, without a name. It also carries the kinds of errors the game noticed and roughly where on the map they happened.

From world version 6.19.0, while people are in the world, that player also tells the server every few minutes how many people are in the instance, whether they are in the lobby or in a run, the Grade, the wave and the world version. No names go with it.

### What the server keeps

The records above and a list of display names, so a known name does not have to be sent again. The server sees your IP address while it answers a request. It never stores the address: it turns it into a keyed hash with a key that changes every day, uses the hash to stop one PC from counting as two witnesses and to limit requests, and deletes those hashes and keys after 7 days. No VRChat user IDs or instance IDs are kept. Request logging is off.

The server also keeps the time each record and summary arrived. Run summaries are deleted after 90 days. The instance reports are deleted within two days. Only the author of the world can read either of them.

### What is published

`board.txt` and `board2.txt` (the world), `board_debug.txt` and `board2_debug.txt` (the test world): per team size, the top 100 of all time, the top 10 of this week and the top 3 of last week, with display names, the record fields and the record number. The files are built every 10 minutes and are not committed, so names do not stay in the git history.

### Removal

Open an issue with the record number or the display name. The record leaves the board and its names are deleted from the server.

## 한국어

### 월드가 보내는 것

보스를 잡고 판이 끝나면 월드가 팀 기록 하나를 만듭니다. Grade, 간 가장 먼 웨이브, 당긴 Hard Wave 수, 걸린 시간(초), 날짜(일 단위), 사람마다 처음 고른 직업, 팀의 VRChat 표시 이름, 무작위 기록 번호입니다. VRChat 설정에서 "Allow Untrusted URLs"를 켠 플레이어만 보내고, 한 인스턴스에서는 한 사람만 보냅니다.

끝까지 깬 판이 아니어도 판마다 그 사람이 짧은 요약을 함께 보냅니다. 제작자가 버그와 밸런스를 고치는 데 씁니다. 월드 버전, Grade, 웨이브마다 걸린 시간과 쓰러진 수, 판이 끝난 까닭, 그리고 사람마다 표시 이름, 직업과 레벨, 카드 수, VR인지 데스크톱인지, 대략의 프레임과 핑, 죽은 수가 들어 있습니다. Lockdown이면 웨이브마다 고른 위험과 보상, 싸운 구역, 보스가 쓴 새 패턴도 들어갑니다. 보스전에서 쓰러지면 무엇에 맞았는지, 그때 보스의 체력, 쓰러진 자리도 이름 없이 들어갑니다. 게임이 알아챈 오류의 종류와 맵에서 일어난 대략의 자리도 들어갑니다.

월드 버전 6.19.0부터는 월드에 사람이 있는 동안 몇 분마다 지금 인원, 로비인지 판 중인지, Grade, 웨이브, 월드 버전도 보냅니다. 여기에는 이름이 들어가지 않습니다.

### 서버가 남기는 것

위의 기록과, 아는 이름을 다시 받지 않으려고 둔 표시 이름 목록입니다. 서버는 요청에 답하는 동안 IP 주소를 봅니다. 주소는 저장하지 않고, 날마다 바뀌는 키로 해시를 만들어 PC 한 대가 증인 둘로 세어지지 않게 하고 요청 수를 제한하는 데만 씁니다. 그 해시와 키는 7일 뒤 지웁니다. VRChat 사용자 ID와 인스턴스 ID는 남기지 않고 요청 로그도 끄고 있습니다.

기록과 판 요약은 서버가 받은 시각과 함께 남깁니다. 판 요약은 90일 뒤에 지웁니다. 인원 소식은 이틀 안에 지웁니다. 둘 다 월드 제작자만 볼 수 있습니다.

### 공개되는 것

`board.txt`와 `board2.txt`(본 월드), `board_debug.txt`와 `board2_debug.txt`(시험 월드)입니다. 인원 칸마다 역대 상위 100, 이번 주 상위 10, 지난주 상위 3을 표시 이름, 기록 값, 기록 번호와 함께 싣습니다. 파일은 10분마다 새로 만들고 커밋하지 않아서 git 기록에 이름이 남지 않습니다.

### 지우기

기록 번호나 표시 이름을 적어 Issue를 열면 그 기록을 판에서 내리고 서버에서 이름을 지웁니다.

## 日本語

### ワールドが送るもの

ボスを倒してプレイが終わると、ワールドがチームの記録を1件作ります。Grade、到達した最も遠いウェーブ、Hard Waveを引いた回数、プレイ時間(秒)、日付(日単位)、各プレイヤーが最初に選んだ職業、チームのVRChat表示名、ランダムな記録番号です。VRChatの設定で「Allow Untrusted URLs」をオンにしたプレイヤーだけが送信し、1つのインスタンスから送るのは1人だけです。

クリアしたかどうかに関わらず、プレイごとにその人が短い要約も送ります。作者が不具合やバランスを直すために使います。内容は、ワールドのバージョン、Grade、ウェーブごとの時間とダウン数、プレイが終わった理由、そして各プレイヤーの表示名、職業とレベル、カードの枚数、VRかデスクトップか、おおよそのフレームレートとping、死亡回数です。Lockdownでは、ウェーブごとの危険と報酬、戦った区画、ボスが使った新しいパターンも含まれます。ボス戦でダウンしたときは、何に攻撃されたか、そのときのボスの体力、倒れた場所も名前なしで含まれます。ゲームが検知したエラーの種類と、マップ上のおおよその場所も含まれます。

ワールドのバージョン6.19.0からは、ワールドに人がいる間、数分ごとに現在の人数、ロビーかプレイ中か、Grade、ウェーブ、ワールドのバージョンも送ります。名前は含まれません。

### サーバーに残るもの

上の記録と、既に知っている名前を再送させないための表示名の一覧です。サーバーはリクエストに応答する間だけIPアドレスを見ます。アドレスは保存せず、毎日変わる鍵でハッシュにして、1台のPCが2人分の証人に数えられないようにすることとリクエスト数の制限にだけ使います。ハッシュと鍵は7日後に削除します。VRChatのユーザーIDとインスタンスIDは残さず、リクエストのログも取っていません。

記録とプレイの要約は、受信した時刻とともに保存します。要約は90日後に削除します。人数の情報は2日以内に削除します。どちらも見られるのはワールドの作者だけです。

### 公開されるもの

`board.txt`と`board2.txt`(本番ワールド)、`board_debug.txt`と`board2_debug.txt`(テストワールド)です。人数枠ごとに歴代上位100、今週の上位10、先週の上位3を、表示名、記録の値、記録番号とともに載せます。ファイルは10分ごとに作り直し、コミットしないのでgitの履歴に名前は残りません。

### 削除

記録番号か表示名を書いてIssueを開いてください。その記録をランキングから外し、サーバーから名前を削除します。

## 简体中文

### 世界发送的内容

击败 Boss 并结束一局后，世界会生成一条队伍记录：Grade、到达的最远波次、拉动 Hard Wave 的次数、用时（秒）、日期（精确到天）、每位玩家最先选择的职业、队伍成员的 VRChat 显示名，以及一个随机的记录编号。只有在 VRChat 设置中开启“Allow Untrusted URLs”的玩家才会发送，每个实例同一时间只有一个人发送。

无论是否通关，每一局还会由这名玩家发送一份简短的摘要，供作者修复 Bug 和调整平衡：世界版本、Grade、每波的用时和倒地次数、这局结束的原因，以及每位玩家的显示名、职业和等级、卡牌数量、VR 或桌面模式、大致的帧率和延迟、死亡次数。在 Lockdown 中，还包含每波的危险和奖励、战斗所在的区域，以及 Boss 使用的新招式。在 Boss 战中倒地时，还会记录被什么击中、当时 Boss 的血量和倒地位置，不包含名字。摘要中还包含游戏检测到的错误类型和在地图上的大致位置。

从世界版本 6.19.0 起，只要世界里有人，每隔几分钟还会发送当前人数、在大厅还是在局内、Grade、波次和世界版本。其中不包含名字。

### 服务器保留的内容

上述记录，以及一份显示名列表（避免重复发送已知的名字）。服务器在响应请求时能看到你的 IP 地址，但不会保存地址，只用每天更换的密钥把它变成哈希，用来防止一台电脑被算作两名见证人，并限制请求数量。这些哈希和密钥会在 7 天后删除。不保留 VRChat 用户 ID 和实例 ID，也不记录请求日志。

记录和摘要会连同服务器收到的时间一起保存。摘要会在 90 天后删除。人数信息会在两天内删除。两者都只有世界作者能看到。

### 公开的内容

`board.txt` 和 `board2.txt`（正式世界），`board_debug.txt` 和 `board2_debug.txt`（测试世界）。每个人数分组包含历史前 100、本周前 10 和上周前 3，附带显示名、记录内容和记录编号。文件每 10 分钟重新生成，不会提交到 git，因此名字不会留在 git 历史中。

### 删除

请新建 Issue 并写上记录编号或显示名。该记录会从排行榜上移除，名字也会从服务器删除。
