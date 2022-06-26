## 疑問

TODO

## 10.1 もっとマウス

newposを(0,0) - (screen_size.x-1, screen_size.y-1)の範囲に収めてる  
-1してるのは、座標は0スタートだから

## 10.2 はじめてのウィンドウ

### ラムダ式 `[&writer](..) {}`

参照型キャプチャ

### constexpr

定数式。定数式として定義された関数は、引数に定数を指定するとコンパイル時に計算を実行してくれるようになる  
※ToColor(0x848484)とかソースコードに書いた時にPixcelColorへの変換はコンパイル時に済ませておきたいから

色変えて遊んでみる


![Screenshot from 2022-06-26 16-34-16](https://user-images.githubusercontent.com/1523308/175804319-8ed8b785-f6e3-48c2-a82c-c0870098947d.png)




## 10.3 高速カウンタ

チラチラするようになってしまう

## 10.4 チラチラ解消

チラチラしてるのは、カウンタを1増やすたびにlayer_manager->Draw()により画面全体を書き換えているから。  
なので、描画範囲を制限するようにすれば解消が見込まれる

```cpp
  /** @brief 現在表示状態にあるレイヤーを描画する。 */
  // 最下層のレイヤーから順に、その範囲に絞って描画（レイヤは全部）
  void Draw(const Rectangle<int>& area) const;

  /** @brief 指定したレイヤーに設定されているウィンドウの描画領域内を再描画する。 */
  // 指定されたレイヤとそれより上にあるレイヤだけを描画（範囲は全部）
  void Draw(unsigned int id) const;
```

初回描画

```cpp
  // 最下層から全レイヤー、全範囲描画
  layer_manager->Draw({{0, 0}, screen_size});

// layer_manager->Draw(bglayer_id); としても同じことになる
```

カウンタ更新

```cpp
  while (true) {
    ...
    // メインウィンドウレイヤー以上のレイヤーすべて（つまり、メインウィンドウレイヤーとマウスウィンドウレイヤー）を描画
    layer_manager->Draw(main_window_layer_id);
```

マウスのハンドラ

```cpp
void MouseObserver(int8_t displacement_x, int8_t displacement_y) {
  auto newpos = mouse_position + Vector2D<int>{displacement_x, displacement_y};
  newpos = ElementMin(newpos, screen_size + Vector2D<int>{-1, -1});
  mouse_position = ElementMax(newpos, {0, 0});

  layer_manager->Move(mouse_layer_id, mouse_position);
}
```

Moveはどう変わったか

```cpp
void LayerManager::Move(unsigned int id, Vector2D<int> new_pos) {
  auto layer = FindLayer(id);
  const auto window_size = layer->GetWindow()->Size();
  const auto old_pos = layer->GetPosition();
  layer->Move(new_pos);
  // 移動前の領域について、全レイヤー描画
  Draw({old_pos, window_size});
  // 対象レイヤー以上のレイヤーについて、全描画
  Draw(id);
}
```

マウスをカウンタに重ねるとまだチラチラする

## 10.5 バックバッファ


> マウスカーソルをカウンタの上に重ねるとちらつくのは、カウンタを描画した後にマウスを描いているため、マウスカーソルが表示されていない期間があるからです


[差分](https://github.com/uchan-nos/mikanos/compare/osbook_day10d...osbook_day10e)


```diff
--- a/kernel/frame_buffer.hpp
+++ b/kernel/frame_buffer.hpp
@@ -14,6 +14,7 @@ class FrameBuffer {
   void Move(Vector2D<int> dst_pos, const Rectangle<int>& src);

   FrameBufferWriter& Writer() { return *writer_; }
+  const FrameBufferConfig& Config() const { return config_; }
```

```diff
--- a/kernel/layer.hpp
+++ b/kernel/layer.hpp
@@ -77,8 +77,11 @@ class LayerManager {
   /** @brief レイヤーを非表示とする。 */
   void Hide(unsigned int id);

  private:
   FrameBuffer* screen_{nullptr};
+  mutable FrameBuffer back_buffer_{};
```

```diff
--- a/kernel/layer.cpp
+++ b/kernel/layer.cpp
@@ -32,31 +32,38 @@ Layer& Layer::MoveRelative(Vector2D<int> pos_diff) {
   return *this;
 }

 void LayerManager::SetWriter(FrameBuffer* screen) {
   screen_ = screen;
+
+  FrameBufferConfig back_config = screen->Config();
+  back_config.frame_buffer = nullptr;
+  back_buffer_.Initialize(back_config);
 }

 void LayerManager::Draw(const Rectangle<int>& area) const {
   for (auto layer : layer_stack_) {
-    layer->DrawTo(*screen_, area);
+    layer->DrawTo(back_buffer_, area);
   }
+  screen_->Copy(area.pos, back_buffer_, area);
 }

 void LayerManager::Draw(unsigned int id) const {
   bool draw = false;
   Rectangle<int> window_area;
@@ -67,13 +74,13 @@ void LayerManager::Draw(unsigned int id) const {
       draw = true;
     }
     if (draw) {
-      layer->DrawTo(*screen_, window_area);
+      layer->DrawTo(back_buffer_, window_area);
     }
   }
+  screen_->Copy(window_area.pos, back_buffer_, window_area);
 }
```

## 10.6 ウィンドウのドラッグ移動

[差分](https://github.com/uchan-nos/mikanos/compare/osbook_day10e...osbook_day10f)

## 10.7 ウィンドウだけドラッグ移動

[差分](https://github.com/uchan-nos/mikanos/compare/osbook_day10f...osbook_day10g)