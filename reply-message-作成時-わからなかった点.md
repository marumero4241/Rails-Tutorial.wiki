
## will_paginateを使ってpagninateを作る際の何をどうした描画できるのかがよくわからない。feed_itemsとusersの違いが理解できない。
   - usersの場合,それぞれのユーザーを_user.html.erbパーシャルで出力します。
   - feed_itemsの場合,各要素がMicropostクラスを持っていたため、RailsはMicropostのパーシャルを呼び出すことができました
   ## 結論
　　 railsは対応する名前のパーシャルをディレクトリから自動的探してくれる。
　　　