## ZSHの色一覧を取得する方法

```sh
colorlist() {
	for color in {000..015}; do
		print -nP "%F{$color}$color %f"
	done
	printf "\n"
	for color in {016..255}; do
		print -nP "%F{$color}$color %f"
		if [ $(($((color-16))%6)) -eq 5 ]; then
			printf "\n"
		fi
	done
}
```
- [参考](https://original-game.com/mini_howto/how-to-display-a-list-of-colors-with-zsh/)