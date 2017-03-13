ios-detailed-swift-01 wiki

# 配列
初期化の方法1
```
let arr = [String]()
```
初期化の方法2
```
let arr: [String] = []
```
配列内部での計算が可能
```
let data = 1.3
let arr = [data * 3.0, data / 10, data + 5.0]
```
配列に値を追加1
```
var arr = ["a","b","c"]
arr.append("d")
```
配列に値を追加2
```
var arr = ["a","b","c"]
arr += ["d2"]
```