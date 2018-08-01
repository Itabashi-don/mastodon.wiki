## モジュールブランチの場合

1.	モジュールブランチを継承して新しくブランチを生やす
	```Console
	# Example
	git checkout -b qN feature/quote
	```

2.	継承元ブランチの名前を変更する
	```Console
	# Example
	git branch -m qO feature/quote
	```

3.	新しく生やした`qNブランチ`で、更新したいバージョンのタグをrebaseする
	```Console
	# Example
	git rebase -i v2.4.3
	```

4.	`qNブランチ`の名前を、継承元ブランチの元の名前に戻す
	```Console
	# Example
	git branch -m feature/quote qN
	```

5.	強制プッシュする
	```Console
	# Example
	git push -f --set-upstream origin feature/quote
	```

6.	ローカルに残った継承元ブランチを削除する
	```Console
	# Example
	git branch -D qO
	```


## メインブランチ(Itabashi-don)の場合

1.	更新したいバージョンのタグを継承して新しくブランチを生やす
	```Console
	# Example
	git checkout -b IN v2.4.3
	```

2.	`Itabashi-donブランチ`の名前を変更する
	```Console
	# Example
	git branch -m IO Itabashi-don
	```

3.	新しく生やした`INブランチ`で、各モジュールをrebaseする
	```Console
	# Example
	git rebase -i feature/quote
	```

4.	全モジュールを統合したら、`INブランチ`の名前を`Itabashi-don`に戻す
	```Console
	# Example
	git branch -m Itabashi-don IN
	```

5.	強制プッシュする
	```Console
	# Example
	git push -f --set-upstream origin Itabashi-don
	```

6.	ローカルに残った旧`Itabashi-donブランチ`を削除する
	```Console
	# Example
	git branch -D IO
	```