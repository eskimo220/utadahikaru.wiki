# OSがUbuntuで
### ①コマンドでインストール
`$ sudo apt-get update 
 $ sudo apt-get install redis-server`

### ②立ち上げ
`$ redis-server`

### ③確認
`$ redis-cli`

### ④プログラムで接続
REDIS_URLを環境変数に設置する
こんな感じ：
## パスワードがある場合↓
`redis://h:p0940164a5ee7b9a8efcddc837d481e51fb4488ecb03a4d4f501c8a1cf3a74ee6@ec2-52-3-6-123.compute-1.amazonaws.com:55129`
## パスワードがなし場合↓
`redis://127.0.0.1:6379`



参考資料↓
http://www.yiibai.com/redis/redis_quick_guide.html