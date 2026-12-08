# rushdown-rank

VRChat world RUSHDOWN shows team rankings to every player. This repository publishes the ranking files the world reads.

[English](#english) · [한국어](#한국어) · [日本語](#日本語)

## English

### What the world sends

When a run ends after the boss, the world makes one team record: Grade, the farthest wave, how many Hard Waves the team pulled, the run time in seconds, the date (day only), each player's first class, the VRChat display names of the team, and a random record number. Only players who turned on "Allow Untrusted URLs" in VRChat send records, one player per instance at a time. The world has a switch to stop your client from sending.

### What the server keeps

The records above and a list of display names, so a known name does not have to be sent again. The server sees your IP address while it answers a request. It never stores the address: it turns it into a keyed hash with a key that changes every day, uses the hash to stop one PC from counting as two witnesses and to limit requests, and deletes those hashes and keys after 7 days. No VRChat user IDs, instance IDs or exact times are kept. Request logging is off.

### What is published

`board.txt` (the world) and `board_debug.txt` (the test world): per team size, the top 100 of all time, the top 10 of this week and the top 3 of last week, with display names, the record fields and the record number. The files are built every 10 minutes and are not committed, so names do not stay in the git history.

### Removal

Open an issue with the record number or the display name. The record leaves the board and its names are deleted from the server.

## 한국어

### 월드가 보내는 것

보스를 잡고 판이 끝나면 월드가 팀 기록 하나를 만듭니다. Grade, 간 가장 먼 웨이브, 당긴 Hard Wave 수, 걸린 시간(초), 날짜(일 단위), 사람마다 처음 고른 직업, 팀의 VRChat 표시 이름, 무작위 기록 번호입니다. VRChat 설정에서 "Allow Untrusted URLs"를 켠 플레이어만 보내고, 한 인스턴스에서는 한 사람만 보냅니다. 월드 안에서 내 클라이언트가 보내지 않게 끌 수 있습니다.

### 서버가 남기는 것

위의 기록과, 아는 이름을 다시 받지 않으려고 둔 표시 이름 목록입니다. 서버는 요청에 답하는 동안 IP 주소를 봅니다. 주소는 저장하지 않고, 날마다 바뀌는 키로 해시를 만들어 PC 한 대가 증인 둘로 세어지지 않게 하고 요청 수를 제한하는 데만 씁니다. 그 해시와 키는 7일 뒤 지웁니다. VRChat 사용자 ID, 인스턴스 ID, 정확한 시각은 남기지 않고 요청 로그도 끄고 있습니다.

### 공개되는 것

`board.txt`(본 월드)와 `board_debug.txt`(시험 월드)입니다. 인원 칸마다 역대 상위 100, 이번 주 상위 10, 지난주 상위 3을 표시 이름, 기록 값, 기록 번호와 함께 싣습니다. 파일은 10분마다 새로 만들고 커밋하지 않아서 git 기록에 이름이 남지 않습니다.

### 지우기

기록 번호나 표시 이름을 적어 Issue를 열면 그 기록을 판에서 내리고 서버에서 이름을 지웁니다.

## 日本語

### ワールドが送るもの

ボスを倒してプレイが終わると、ワールドがチームの記録を1件作ります。Grade、到達した最も遠いウェーブ、Hard Waveを引いた回数、プレイ時間(秒)、日付(日単位)、各プレイヤーが最初に選んだ職業、チームのVRChat表示名、ランダムな記録番号です。VRChatの設定で「Allow Untrusted URLs」をオンにしたプレイヤーだけが送信し、1つのインスタンスから送るのは1人だけです。ワールド内で自分のクライアントからの送信をオフにできます。

### サーバーに残るもの

上の記録と、既に知っている名前を再送させないための表示名の一覧です。サーバーはリクエストに応答する間だけIPアドレスを見ます。アドレスは保存せず、毎日変わる鍵でハッシュにして、1台のPCが2人分の証人に数えられないようにすることとリクエスト数の制限にだけ使います。ハッシュと鍵は7日後に削除します。VRChatのユーザーID、インスタンスID、正確な時刻は残さず、リクエストのログも取っていません。

### 公開されるもの

`board.txt`(本番ワールド)と`board_debug.txt`(テストワールド)です。人数枠ごとに歴代上位100、今週の上位10、先週の上位3を、表示名、記録の値、記録番号とともに載せます。ファイルは10分ごとに作り直し、コミットしないのでgitの履歴に名前は残りません。

### 削除

記録番号か表示名を書いてIssueを開いてください。その記録をランキングから外し、サーバーから名前を削除します。
