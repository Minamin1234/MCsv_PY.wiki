# class `MCsv(object)`

## 概要 - About
`.csv`ファイルからデータをリストとして取得したり，その逆（リストから`.csv`ファイルに）の処理を提供するクラス．<br>
また，`.csv`内のデータを整列させたりする機能も提供します．

## 属性 - attribute
```py
ENCODING:str = "UTF-8"
```
* `ENCODING:str`は現在使われる予定はありません．

## メゾット(ユーザが実行可能)
```py
def ToCSVFromList(self,words:List[List[str]]) -> str:
def ToListFromCSV(self,words:str) -> List[List[str]]:
def RemakeCSV(self,words:str,textalign="right") -> str:
def GetTextFromCSVFile(self,path:str) -> str:
def ToTSV(self,CSVtext:str) -> str:
```
* `ToCSVFromList(self,words:List[List[str]]) -> str:`2次元リストから`.csv`データのテキストを返します．
* `ToListFromCSV(self,words:str) -> List[List[str]]:`は`.csv`データのテキストから2次元リストにしたリストを返します．
* `RemakeCSV(self,words:str,textalign="right") -> str:`は`.csv`データのテキストを指定した位置で整列させた文字列を返します．
* `GetTextFromCSVFile(self,path:str) -> str:`は`.csv`ファイルから文字列として返します．
* `ToTSV(self,CSVtext:str) -> str:`は`.csv`データテキストから`.tsv`データテキストに変換した文字列を返します．

## 使用方法 - How To Use
### ダイジェスト - Overview
```py
from MCsv import MCsv
Csvdev = MCsv()

Csvdata = Csvdev.GetTextFromCSVFile("LIST.csv")
```
### 解説
* `MCsv.py`をプロジェクトに追加します．
* `main`ファイルに以下のコードように記述し本コンソールクラスモジュールをインポートします．
```py
from MCsv import MCsv
```
* インスタンス化を行います．
```py
Csvdev = MCsv()
```
* これで，メンバ関数を実行する事が出来ます．ここでは，例として`.csv`ファイルから文字列として読み込みの処理を行っています．
```py
Csvdata = Csvdev.GetTextFromCSVFile("LIST.csv")
```