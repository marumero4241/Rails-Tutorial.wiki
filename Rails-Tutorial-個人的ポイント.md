# 第13章

 - rails generate model Micropost content:text user:references 
    - referencesを使うと自動的にインデックスと外部キー参照付きの指定先のカラムが追加される。

 - add_index :microposts, [:user_id, :created_at]
    - user_idとcreated_atの両方を１つの配列に含めることででActive Recordは、両方のキーを同時に扱う複合キー
    - インデックス (Multiple Key Index) を作成します
   
   #不明点
   - 複合インデックスとは何か、複合することでどうなるのか？
   - add_indexについて調べると良さそう

 - default_scope -> { order(created_at: :desc) }
    - rails5からはrubyの構文でsqlを操作できる。

 - `<ol class="microposts"></ol>`
    - olは順序のあるリストを作りliは順序がない

# 14章

 - has_many :following, through: :active_relationships, source: :followed<br/>
   - sourceを使ってfollowingの配列の元はfollowedだと教えている.
 
 - routes memberメソッド
   - memeberを使うことによってvalueを含むURLを扱うようになる。

 - SQL言語
   - 理解が追いついていないので、学習必要ユーザーのツイートやフォローした相手のツイートを反映させるために必要
　　　他の使い方もできそうなので覚えるべき。

