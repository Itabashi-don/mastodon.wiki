## モジュールブランチの場合

1.	現バージョンのブランチを継承して新しくブランチを生やす
	```Console
	# Example
	git checkout -b feature/quote@2.5.1 feature/quote@2.5.0
	```

2.	更新したいバージョンのタグをrebaseする
	```Console
	# Example
	git rebase -i v2.5.1
	```

3.	強制プッシュする
	```Console
	# Example
	git push -f
	```


## メインブランチ(Itabashi-don)の場合

1.	更新したいバージョンでresetする
	```Console
	# Example
	git reset --hard v2.5.1
	```

2.	各モジュールを取り込む
	```Console
	# Example
	git rebase feature/quote@2.5.1
	```

3.	強制プッシュする
	```Console
	# Example
	git push -f
	```