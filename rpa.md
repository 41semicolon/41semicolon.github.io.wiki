# 1. AHK
### マウスポジションの取得
使い捨てのスクリプトの場合「あそこをクリックして・・・」というように固定座標を使って処理を書く。その時重要なのは クリックするべき座標の列をどう効率よく取得するかである。以下の ahk ファイルは、`Ctrl+L` を押下すると、無題のノートパッドに座標を追記する。これにより効率的に座標を集めることができる:

```ahk
^l::
  CoordMode,Mouse,Screen
  MouseGetPos,PosXA,PosYA
  ControlSend,, %PosXA% %PosYA%, ahk_class Notepad 
  return
```

# 2. pyautogui / pyclick
TBW