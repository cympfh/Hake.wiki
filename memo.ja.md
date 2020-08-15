## hake 設計方針のメモ

基本的にはただ `hake ...` をそのまま `make ...` にして実行するだけ.
ちょびっとだけ機械学習向けに便利なオプションを生やす.

- [x] ただのラッパー
- [x] パラメータレンジ
- [x] --name
- [x] ロギング
    - [x] 実験パラメータ
    - [x] stdout
    - [x] commit hash
    - [x] metric
        - 一つの実験中でも時刻に紐付けたい場合（学習曲線）もある
- [x] --metric, パラメータチューニング
    -  差分進化 https://cympfh.cc/aiura/differential-evolution
- [ ] 並列
- [ ] ビューワ
    - 実験名と結果のプロットとかよしなに
- [ ] shell 補完
