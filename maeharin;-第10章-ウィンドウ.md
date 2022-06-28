## やること

- 前回
  - 重ね合わせ処理により、マウスを動かしても背景が壊れないようになった
- 今回
  - ウィンドウを作る
  - ウィンドウにタイマのカウント値を表示する
  - ウィンドウをドラッグ＆ドロップで動かせるようにする

## 10.1 もっとマウス

[差分](https://github.com/uchan-nos/mikanos/compare/osbook_day09e...osbook_day10a)

マウスを画面の左右の端より先に動かすと反対側から出てきてしまう問題を修正

```diff
--- a/kernel/window.cpp
+++ b/kernel/window.cpp

-// #@@range_begin(drawto)
 void Window::DrawTo(FrameBuffer& dst, Vector2D<int> position) {
   if (!transparent_color_) {
     dst.Copy(position, shadow_buffer_);
@@ -31,8 +28,14 @@ void Window::DrawTo(FrameBuffer& dst, Vector2D<int> position) {

   const auto tc = transparent_color_.value();
   auto& writer = dst.Writer();
-  for (int y = 0; y < Height(); ++y) {
-    for (int x = 0; x < Width(); ++x) {
+  // #@@range_begin(limit_draw_area)
+  for (int y = std::max(0, 0 - position.y);
+       y < std::min(Height(), writer.Height() - position.y);
+       ++y) {
+    for (int x = std::max(0, 0 - position.x);
+         x < std::min(Width(), writer.Width() - position.x);
+         ++x) {
+  // #@@range_end(limit_draw_area)
```

これでも画面端を超えてどこまでも移動してしまう問題は解決していない。画面端で止まるように修正する

```diff
--- a/kernel/main.cpp
+++ b/kernel/main.cpp

 unsigned int mouse_layer_id;
+Vector2D<int> screen_size;
+Vector2D<int> mouse_position;

 void MouseObserver(int8_t displacement_x, int8_t displacement_y) {
-  layer_manager->MoveRelative(mouse_layer_id, {displacement_x, displacement_y});
-  StartLAPICTimer();
+  auto newpos = mouse_position + Vector2D<int>{displacement_x, displacement_y};
// newposを(0,0) - (screen_size.x-1, screen_size.y-1)の範囲に収めてる  
// -1してるのは、座標は0スタートだから
+  newpos = ElementMin(newpos, screen_size + Vector2D<int>{-1, -1});
+  mouse_position = ElementMax(newpos, {0, 0});
+
+  layer_manager->Move(mouse_layer_id, mouse_position);
   layer_manager->Draw();
-  auto elapsed = LAPICTimerElapsed();
-  StopLAPICTimer();
-  printk("MouseObserver: elapsed = %u\n", elapsed);
 }
```



## 10.2 はじめてのウィンドウ

[差分](https://github.com/uchan-nos/mikanos/compare/osbook_day10a...osbook_day10b)

ウィンドウっぽい画面を出す

```diff
--- a/kernel/main.cpp
+++ b/kernel/main.cpp
@@ -55,7 +55,6 @@ int printk(const char* format, ...) {
 char memory_manager_buf[sizeof(BitmapMemoryManager)];
 BitmapMemoryManager* memory_manager;

-// #@@range_begin(limit_mouse_area)
 unsigned int mouse_layer_id;
 Vector2D<int> screen_size;
 Vector2D<int> mouse_position;
@@ -68,7 +67,6 @@ void MouseObserver(int8_t displacement_x, int8_t displacement_y) {
   layer_manager->Move(mouse_layer_id, mouse_position);
   layer_manager->Draw();
 }
-// #@@range_end(limit_mouse_area)

 void SwitchEhci2Xhci(const pci::Device& xhc_dev) {
   bool intel_ehc_exist = false;
@@ -255,10 +253,8 @@ extern "C" void KernelMainNewStack(
     }
   }

-  // #@@range_begin(screen_size)
   screen_size.x = frame_buffer_config.horizontal_resolution;
   screen_size.y = frame_buffer_config.vertical_resolution;
-  // #@@range_end(screen_size)

   auto bgwindow = std::make_shared<Window>(
       screen_size.x, screen_size.y, frame_buffer_config.pixel_format);
@@ -273,6 +269,14 @@ extern "C" void KernelMainNewStack(
   DrawMouseCursor(mouse_window->Writer(), {0, 0});
   mouse_position = {200, 200};

+  // #@@range_begin(make_window)
+  auto main_window = std::make_shared<Window>(
+      160, 68, frame_buffer_config.pixel_format);
+  DrawWindow(*main_window->Writer(), "Hello Window");
+  WriteString(*main_window->Writer(), {24, 28}, "Welcome to", {0, 0, 0});
+  WriteString(*main_window->Writer(), {24, 44}, " MikanOS world!", {0, 0, 0});
+  // #@@range_end(make_window)
+
   FrameBuffer screen;
   if (auto err = screen.Initialize(frame_buffer_config)) {
     Log(kError, "failed to initialize frame buffer: %s at %s:%d\n",
@@ -290,10 +294,17 @@ extern "C" void KernelMainNewStack(
     .SetWindow(mouse_window)
     .Move(mouse_position)
     .ID();
+  // #@@range_begin(register_window)
--- a/kernel/main.cpp
+++ b/kernel/main.cpp
@@ -55,7 +55,6 @@ int printk(const char* format, ...) {
 char memory_manager_buf[sizeof(BitmapMemoryManager)];
 BitmapMemoryManager* memory_manager;

-// #@@range_begin(limit_mouse_area)
 unsigned int mouse_layer_id;
 Vector2D<int> screen_size;
 Vector2D<int> mouse_position;
@@ -68,7 +67,6 @@ void MouseObserver(int8_t displacement_x, int8_t displacement_y) {
   layer_manager->Move(mouse_layer_id, mouse_position);
   layer_manager->Draw();
 }
-// #@@range_end(limit_mouse_area)

 void SwitchEhci2Xhci(const pci::Device& xhc_dev) {
   bool intel_ehc_exist = false;
@@ -255,10 +253,8 @@ extern "C" void KernelMainNewStack(
     }
   }

-  // #@@range_begin(screen_size)
   screen_size.x = frame_buffer_config.horizontal_resolution;
   screen_size.y = frame_buffer_config.vertical_resolution;
-  // #@@range_end(screen_size)

   auto bgwindow = std::make_shared<Window>(
       screen_size.x, screen_size.y, frame_buffer_config.pixel_format);
@@ -273,6 +269,14 @@ extern "C" void KernelMainNewStack(
   DrawMouseCursor(mouse_window->Writer(), {0, 0});
   mouse_position = {200, 200};

+  // #@@range_begin(make_window)
+  auto main_window = std::make_shared<Window>(
+      160, 68, frame_buffer_config.pixel_format);
+  DrawWindow(*main_window->Writer(), "Hello Window");
+  WriteString(*main_window->Writer(), {24, 28}, "Welcome to", {0, 0, 0});
+  WriteString(*main_window->Writer(), {24, 44}, " MikanOS world!", {0, 0, 0});
+  // #@@range_end(make_window)
+
   FrameBuffer screen;
   if (auto err = screen.Initialize(frame_buffer_config)) {
     Log(kError, "failed to initialize frame buffer: %s at %s:%d\n",
@@ -290,10 +294,17 @@ extern "C" void KernelMainNewStack(
     .SetWindow(mouse_window)
     .Move(mouse_position)
     .ID();
+  // #@@range_begin(register_window)
+  auto main_window_layer_id = layer_manager->NewLayer()
+    .SetWindow(main_window)
+    .Move({300, 100})
+    .ID();

   layer_manager->UpDown(bglayer_id, 0);
   layer_manager->UpDown(mouse_layer_id, 1);
+  layer_manager->UpDown(main_window_layer_id, 1);
   layer_manager->Draw();
```

### ラムダ式 `[&writer](..) {}`

参照型キャプチャ

### constexpr

定数式。定数式として定義された関数は、引数に定数を指定するとコンパイル時に計算を実行してくれるようになる  
※ToColor(0x848484)とかソースコードに書いた時にPixcelColorへの変換はコンパイル時に済ませておきたいから






## 10.3 高速カウンタ

[差分](https://github.com/uchan-nos/mikanos/compare/osbook_day10b...osbook_day10c)

ウィンドウに動きのあるものを表示してみる


チラチラするようになってしまう

## 10.4 チラチラ解消

[差分](https://github.com/uchan-nos/mikanos/compare/osbook_day10c...osbook_day10d)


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

[差分](https://github.com/uchan-nos/mikanos/compare/osbook_day10d...osbook_day10e)

- マウスをカウンタに重ねるとチラチラする問題が残っている
- 原因は、カウンタを描画した後にマウスを描いているため、マウスカーソルが表示されていない期間があるから
- 解決するためにバックバッファという仕組みを使う
- バックバッファはフレームバッファと同じ大きさを持つバッファ。バックバッファに描画を行った後でバックバッファをフレームバッファに転送することで、マウスカーソルが表示されていない期間を無くす


> マウスカーソルをカウンタの上に重ねるとちらつくのは、カウンタを描画した後にマウスを描いているため、マウスカーソルが表示されていない期間があるからです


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

ウィンドウをドラッグできるようにする

```diff
--- a/kernel/main.cpp
+++ b/kernel/main.cpp
@@ -59,13 +59,38 @@ unsigned int mouse_layer_id;
 Vector2D<int> screen_size;
 Vector2D<int> mouse_position;

-void MouseObserver(int8_t displacement_x, int8_t displacement_y) {
+// #@@range_begin(mouse_observer)
+void MouseObserver(uint8_t buttons, int8_t displacement_x, int8_t displacement_y) {
+  static unsigned int mouse_drag_layer_id = 0;
+  static uint8_t previous_buttons = 0;
+
+  const auto oldpos = mouse_position;
   auto newpos = mouse_position + Vector2D<int>{displacement_x, displacement_y};
   newpos = ElementMin(newpos, screen_size + Vector2D<int>{-1, -1});
   mouse_position = ElementMax(newpos, {0, 0});

+  const auto posdiff = mouse_position - oldpos;
+
   layer_manager->Move(mouse_layer_id, mouse_position);
+
+  const bool previous_left_pressed = (previous_buttons & 0x01);
+  const bool left_pressed = (buttons & 0x01);
+  if (!previous_left_pressed && left_pressed) {
+    auto layer = layer_manager->FindLayerByPosition(mouse_position, mouse_layer_id);
+    if (layer) {
+      mouse_drag_layer_id = layer->ID();
+    }
+  } else if (previous_left_pressed && left_pressed) {
+    if (mouse_drag_layer_id > 0) {
+      layer_manager->MoveRelative(mouse_drag_layer_id, posdiff);
+    }
+  } else if (previous_left_pressed && !left_pressed) {
+    mouse_drag_layer_id = 0;
+  }
+
+  previous_buttons = buttons;
 }
```



```diff
--- a/kernel/layer.hpp
+++ b/kernel/layer.hpp

+  /** @brief 指定された座標にウィンドウを持つ最も上に表示されているレイヤーを探す。 */
+  Layer* FindLayerByPosition(Vector2D<int> pos, unsigned int exclude_id) const;
+
```

```diff
-- a/kernel/layer.cpp
+++ b/kernel/layer.cpp

+Layer* LayerManager::FindLayerByPosition(Vector2D<int> pos, unsigned int exclude_id) const {
+  auto pred = [pos, exclude_id](Layer* layer) {
+    if (layer->ID() == exclude_id) {
+      return false;
+    }
+    const auto& win = layer->GetWindow();
+    if (!win) {
+      return false;
+    }
+    const auto win_pos = layer->GetPosition();
+    const auto win_end_pos = win_pos + win->Size();
+    return win_pos.x <= pos.x && pos.x < win_end_pos.x &&
+           win_pos.y <= pos.y && pos.y < win_end_pos.y;
+  };
+  auto it = std::find_if(layer_stack_.rbegin(), layer_stack_.rend(), pred);
+  if (it == layer_stack_.rend()) {
+    return nullptr;
+  }
+  return *it;
+}
```

```diff
--- a/kernel/usb/classdriver/mouse.hpp
+++ b/kernel/usb/classdriver/mouse.hpp
@@ -19,7 +19,7 @@ namespace usb {

     Error OnDataReceived() override;

-    using ObserverType = void (int8_t displacement_x, int8_t displacement_y);
+    using ObserverType = void (uint8_t buttons, int8_t displacement_x, int8_t displacement_y);
     void SubscribeMouseMove(std::function<ObserverType> observer);
     static std::function<ObserverType> default_observer;

@@ -27,6 +27,6 @@ namespace usb {
     std::array<std::function<ObserverType>, 4> observers_;
     int num_observers_ = 0;

-    void NotifyMouseMove(int8_t displacement_x, int8_t displacement_y);
+    void NotifyMouseMove(uint8_t buttons, int8_t displacement_x, int8_t displacement_y);
   };
 }
```

```diff
--- a/kernel/usb/classdriver/mouse.cpp
+++ b/kernel/usb/classdriver/mouse.cpp
@@ -10,13 +10,16 @@ namespace usb {
       : HIDBaseDriver{dev, interface_index, 3} {
   }

+  // #@@range_begin(on_data_received)
   Error HIDMouseDriver::OnDataReceived() {
+    uint8_t buttons = Buffer()[0];
     int8_t displacement_x = Buffer()[1];
     int8_t displacement_y = Buffer()[2];
-    NotifyMouseMove(displacement_x, displacement_y);
-    Log(kDebug, "%02x,(%3d,%3d)\n", Buffer()[0], displacement_x, displacement_y);
+    NotifyMouseMove(buttons, displacement_x, displacement_y);
+    Log(kDebug, "%02x,(%3d,%3d)\n", buttons, displacement_x, displacement_y);
     return MAKE_ERROR(Error::kSuccess);
   }
+  // #@@range_end(on_data_received)

   void* HIDMouseDriver::operator new(size_t size) {
     return AllocMem(sizeof(HIDMouseDriver), 0, 0);
@@ -26,17 +29,19 @@ namespace usb {
     FreeMem(ptr);
   }

-  void HIDMouseDriver::SubscribeMouseMove(
-      std::function<void (int8_t displacement_x, int8_t displacement_y)> observer) {
+  void HIDMouseDriver::SubscribeMouseMove(std::function<ObserverType> observer) {
     observers_[num_observers_++] = observer;
   }

   std::function<HIDMouseDriver::ObserverType> HIDMouseDriver::default_observer;

-  void HIDMouseDriver::NotifyMouseMove(int8_t displacement_x, int8_t displacement_y) {
+  // #@@range_begin(notify_mousemove)
+  void HIDMouseDriver::NotifyMouseMove(
+      uint8_t buttons, int8_t displacement_x, int8_t displacement_y) {
     for (int i = 0; i < num_observers_; ++i) {
-      observers_[i](displacement_x, displacement_y);
+      observers_[i](buttons, displacement_x, displacement_y);
     }
   }
+  // #@@range_end(notify_mousemove)
 }
```

## 10.7 ウィンドウだけドラッグ移動

[差分](https://github.com/uchan-nos/mikanos/compare/osbook_day10f...osbook_day10g)


```diff
--- a/kernel/main.cpp
+++ b/kernel/main.cpp
@@ -59,7 +59,6 @@ unsigned int mouse_layer_id;
 Vector2D<int> screen_size;
 Vector2D<int> mouse_position;

-// #@@range_begin(mouse_observer)
 void MouseObserver(uint8_t buttons, int8_t displacement_x, int8_t displacement_y) {
   static unsigned int mouse_drag_layer_id = 0;
   static uint8_t previous_buttons = 0;
@@ -75,11 +74,13 @@ void MouseObserver(uint8_t buttons, int8_t displacement_x, int8_t displacement_y

   const bool previous_left_pressed = (previous_buttons & 0x01);
   const bool left_pressed = (buttons & 0x01);
+  // #@@range_begin(check_draggable)
   if (!previous_left_pressed && left_pressed) {
     auto layer = layer_manager->FindLayerByPosition(mouse_position, mouse_layer_id);
-    if (layer) {
+    if (layer && layer->IsDraggable()) {
       mouse_drag_layer_id = layer->ID();
     }
+  // #@@range_end(check_draggable)
   } else if (previous_left_pressed && left_pressed) {
     if (mouse_drag_layer_id > 0) {
       layer_manager->MoveRelative(mouse_drag_layer_id, posdiff);
@@ -90,7 +91,6 @@ void MouseObserver(uint8_t buttons, int8_t displacement_x, int8_t displacement_y

   previous_buttons = buttons;
 }
-// #@@range_end(mouse_observer)

 void SwitchEhci2Xhci(const pci::Device& xhc_dev) {
   bool intel_ehc_exist = false;
@@ -317,10 +317,13 @@ extern "C" void KernelMainNewStack(
     .SetWindow(mouse_window)
     .Move(mouse_position)
     .ID();
+  // #@@range_begin(main_window_draggable)
   auto main_window_layer_id = layer_manager->NewLayer()
     .SetWindow(main_window)
+    .SetDraggable(true)
     .Move({300, 100})
     .ID();
```

```diff
--- a/kernel/layer.hpp
+++ b/kernel/layer.hpp
@@ -31,6 +31,10 @@ class Layer {
   std::shared_ptr<Window> GetWindow() const;
   /** @brief レイヤーの原点座標を取得する。 */
   Vector2D<int> GetPosition() const;
+  /** @brief true でレイヤーがドラッグ移動可能となる。 */
+  Layer& SetDraggable(bool draggable);
+  /** @brief レイヤーがドラッグ移動可能なら true を返す。 */
+  bool IsDraggable() const;

   /** @brief レイヤーの位置情報を指定された絶対座標へと更新する。再描画はしない。 */
   Layer& Move(Vector2D<int> pos);
@@ -40,10 +44,13 @@ class Layer {
   /** @brief 指定された描画先にウィンドウの内容を描画する。 */
   void DrawTo(FrameBuffer& screen, const Rectangle<int>& area) const;

+  // #@@range_begin(fields)
  private:
   unsigned int id_;
-  Vector2D<int> pos_;
-  std::shared_ptr<Window> window_;
+  Vector2D<int> pos_{};
+  std::shared_ptr<Window> window_{};
+  bool draggable_{false};
+  // #@@range_end(fields)
 };
```

```diff
--- a/kernel/layer.cpp
+++ b/kernel/layer.cpp
@@ -22,6 +22,17 @@ Vector2D<int> Layer::GetPosition() const {
   return pos_;
 }

+// #@@range_begin(set_draggable)
+Layer& Layer::SetDraggable(bool draggable) {
+  draggable_ = draggable;
+  return *this;
+}
+
+bool Layer::IsDraggable() const {
+  return draggable_;
+}
+// #@@range_end(set_draggable)
+
```


## 改造

色変えて遊んでみる


![Screenshot from 2022-06-26 16-34-16](https://user-images.githubusercontent.com/1523308/175804319-8ed8b785-f6e3-48c2-a82c-c0870098947d.png)


## 疑問点

TODO