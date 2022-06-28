## やること

- 前回
  - 重ね合わせ処理により、マウスを動かしても背景が壊れないようになった
- 今回
  - ウィンドウを作る
  - ウィンドウにタイマのカウント値を表示する
  - ウィンドウをドラッグ＆ドロップで動かせるようにする

## 10.1 もっとマウス

[差分](https://github.com/uchan-nos/mikanos/compare/osbook_day09e...osbook_day10a)

マウスを画面の左右の端より先に動かすと反対側から出てきてしまう

なんで反対側から出てきてしまうのか：

```cpp
void Window::DrawTo(FrameBuffer& dst, Vector2D<int> position) {
  if (!transparent_color_) {
    dst.Copy(position, shadow_buffer_);
    return;
  }

  const auto tc = transparent_color_.value();
  auto& writer = dst.Writer();
  for (int y = 0; y < Height(); ++y) {
    for (int x = 0; x < Width(); ++x) {
      const auto c = At(Vector2D<int>{x, y});
      if (c != tc) {
        // positionはひたすら大きく/小さくなる
        writer.Write(position + Vector2D<int>{x, y}, c);
      }
    }
  }
}
```

```cpp
void RGBResv8BitPerColorPixelWriter::Write(Vector2D<int> pos, const PixelColor& c) {
  auto p = PixelAt(pos);
  p[0] = c.r;
  p[1] = c.g;
  p[2] = c.b;
}

void BGRResv8BitPerColorPixelWriter::Write(Vector2D<int> pos, const PixelColor& c) {
  auto p = PixelAt(pos);
  p[0] = c.b;
  p[1] = c.g;
  p[2] = c.r;
}

// ここのpos.xがひたすら大きく/小さくなる
// 例：右の端より先にマウスを動かすとpos.xが増加 => 下の行に描画される
  uint8_t* PixelAt(Vector2D<int> pos) {
    return config_.frame_buffer + 4 * (config_.pixels_per_scan_line * pos.y + pos.x);
  }
```

マウスを画面の左右の端より先に動かすと反対側から出てきてしまう問題を修正


```diff
--- a/kernel/window.cpp
+++ b/kernel/window.cpp

 void Window::DrawTo(FrameBuffer& dst, Vector2D<int> position) {
   if (!transparent_color_) {
     dst.Copy(position, shadow_buffer_);
@@ -31,8 +28,14 @@ void Window::DrawTo(FrameBuffer& dst, Vector2D<int> position) {

   const auto tc = transparent_color_.value();
   auto& writer = dst.Writer();
-  for (int y = 0; y < Height(); ++y) {
-    for (int x = 0; x < Width(); ++x) {
+  for (int y = std::max(0, 0 - position.y);
+       y < std::min(Height(), writer.Height() - position.y);
+       ++y) {
     // 理解が曖昧だが、端を超えたらループが回らないはず
+    for (int x = std::max(0, 0 - position.x);
+         x < std::min(Width(), writer.Width() - position.x);
+         ++x) {
       const auto c = At(Vector2D<int>{x, y});
       if (c != tc) {
         writer.Write(position + Vector2D<int>{x, y}, c);
```

これでも反対側から出てくるバグは治るが、画面端を超えてどこまでも移動してしまう問題は解決していない。画面端で止まるように修正する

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

// mouse_positionを(0,0)〜(screen_size.x-1, screen_size.y-1)の範囲に収めてる  
// {-1, -1}してるのは、座標は0スタートだから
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

+  auto main_window = std::make_shared<Window>(
+      160, 68, frame_buffer_config.pixel_format);
+  DrawWindow(*main_window->Writer(), "Hello Window");
+  WriteString(*main_window->Writer(), {24, 28}, "Welcome to", {0, 0, 0});
+  WriteString(*main_window->Writer(), {24, 44}, " MikanOS world!", {0, 0, 0});
+
   FrameBuffer screen;
   if (auto err = screen.Initialize(frame_buffer_config)) {
     Log(kError, "failed to initialize frame buffer: %s at %s:%d\n",
@@ -290,10 +294,17 @@ extern "C" void KernelMainNewStack(
     .SetWindow(mouse_window)
     .Move(mouse_position)
     .ID();
+  auto main_window_layer_id = layer_manager->NewLayer()
+    .SetWindow(main_window)
+    .Move({300, 100})
+    .ID();

   layer_manager->UpDown(bglayer_id, 0);
   layer_manager->UpDown(mouse_layer_id, 1);
+  layer_manager->UpDown(main_window_layer_id, 1);
   layer_manager->Draw();
```

```diff
--- a/kernel/window.cpp
+++ b/kernel/window.cpp


+namespace {
+  const int kCloseButtonWidth = 16;
+  const int kCloseButtonHeight = 14;
+  const char close_button[kCloseButtonHeight][kCloseButtonWidth + 1] = {
+    "...............@",
+    ".:::::::::::::$@",
+    ".:::::::::::::$@",
+    ".:::@@::::@@::$@",
+    ".::::@@::@@:::$@",
+    ".:::::@@@@::::$@",
+    ".::::::@@:::::$@",
+    ".:::::@@@@::::$@",
+    ".::::@@::@@:::$@",
+    ".:::@@::::@@::$@",
+    ".:::::::::::::$@",
+    ".:::::::::::::$@",
+    ".$$$$$$$$$$$$$$@",
+    "@@@@@@@@@@@@@@@@",
+  };
+
// constexprとは定数式。定数式として定義された関数は、引数に定数を指定するとコンパイル時に計算を実行してくれるようになる  
// ※ToColor(0x848484)とかソースコードに書いた時にPixcelColorへの変換はコンパイル時に済ませておきたいから
+  constexpr PixelColor ToColor(uint32_t c) {
+    return {
+      static_cast<uint8_t>((c >> 16) & 0xff),
+      static_cast<uint8_t>((c >> 8) & 0xff),
+      static_cast<uint8_t>(c & 0xff)
+    };
+  }
+}

+void DrawWindow(PixelWriter& writer, const char* title) {
+  auto fill_rect = [&writer](Vector2D<int> pos, Vector2D<int> size, uint32_t c) {
+    FillRectangle(writer, pos, size, ToColor(c));
+  };
+  const auto win_w = writer.Width();
+  const auto win_h = writer.Height();
+
+  fill_rect({0, 0},         {win_w, 1},             0xc6c6c6);
+  fill_rect({1, 1},         {win_w - 2, 1},         0xffffff);
+  fill_rect({0, 0},         {1, win_h},             0xc6c6c6);
+  fill_rect({1, 1},         {1, win_h - 2},         0xffffff);
+  fill_rect({win_w - 2, 1}, {1, win_h - 2},         0x848484);
+  fill_rect({win_w - 1, 0}, {1, win_h},             0x000000);
+  fill_rect({2, 2},         {win_w - 4, win_h - 4}, 0xc6c6c6);
+  fill_rect({3, 3},         {win_w - 6, 18},        0x000084);
+  fill_rect({1, win_h - 2}, {win_w - 2, 1},         0x848484);
+  fill_rect({0, win_h - 1}, {win_w, 1},             0x000000);
+
+  WriteString(writer, {24, 4}, title, ToColor(0xffffff));
+
+  for (int y = 0; y < kCloseButtonHeight; ++y) {
+    for (int x = 0; x < kCloseButtonWidth; ++x) {
+      PixelColor c = ToColor(0xffffff);
+      if (close_button[y][x] == '@') {
+        c = ToColor(0x000000);
+      } else if (close_button[y][x] == '$') {
+        c = ToColor(0x848484);
+      } else if (close_button[y][x] == ':') {
+        c = ToColor(0xc6c6c6);
+      }
+      writer.Write({win_w - 5 - kCloseButtonWidth + x, 5 + y}, c);
+    }
+  }
+}
```

## 10.3 高速カウンタ

[差分](https://github.com/uchan-nos/mikanos/compare/osbook_day10b...osbook_day10c)

ウィンドウに動きのあるものを表示してみる

```diff
--- a/kernel/main.cpp
+++ b/kernel/main.cpp

   auto main_window = std::make_shared<Window>(
-      160, 68, frame_buffer_config.pixel_format);
+      160, 52, frame_buffer_config.pixel_format);
   DrawWindow(*main_window->Writer(), "Hello Window");
-  WriteString(*main_window->Writer(), {24, 28}, "Welcome to", {0, 0, 0});
-  WriteString(*main_window->Writer(), {24, 44}, " MikanOS world!", {0, 0, 0});


   while (true) {
+    // #@@range_begin(show_count)
+    ++count;
+    sprintf(str, "%010u", count);
+    FillRectangle(*main_window->Writer(), {24, 28}, {8 * 10, 16}, {0xc6, 0xc6, 0xc6});
+    WriteString(*main_window->Writer(), {24, 28}, str, {0, 0, 0});
+    layer_manager->Draw();
+
     __asm__("cli");
     if (main_queue.Count() == 0) {
-      __asm__("sti\n\thlt");
+      __asm__("sti");
       continue;
     }
```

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

コンソール描画

```diff
--- a/kernel/console.cpp
+++ b/kernel/console.cpp
@@ -12,7 +12,7 @@

 Console::Console(const PixelColor& fg_color, const PixelColor& bg_color)
     : writer_{nullptr}, window_{}, fg_color_{fg_color}, bg_color_{bg_color},
-      buffer_{}, cursor_row_{0}, cursor_column_{0} {
+      buffer_{}, cursor_row_{0}, cursor_column_{0}, layer_id_{0} {
 }

 void Console::PutString(const char* s) {
@@ -26,9 +26,11 @@ void Console::PutString(const char* s) {
     }
     ++s;
   }
+  // #@@range_begin(draw_specific_layer)
   if (layer_manager) {
-    layer_manager->Draw();
+    layer_manager->Draw(layer_id_);
   }
```

カウンタ更新

```cpp
  while (true) {
    ...
    // メインウィンドウレイヤー以上のレイヤーすべて（つまり、メインウィンドウレイヤーとマウスウィンドウレイヤー）を描画
    layer_manager->Draw(main_window_layer_id);
```

LayerManagerのDraw()変更

```diff
+void LayerManager::Draw(const Rectangle<int>& area) const {
+  for (auto layer : layer_stack_) {
+    layer->DrawTo(*screen_, area);
+  }
+}
+
+void LayerManager::Draw(unsigned int id) const {
+  bool draw = false;
+  Rectangle<int> window_area;
   for (auto layer : layer_stack_) {
-    layer->DrawTo(*screen_);
+    if (layer->ID() == id) {
+      window_area.size = layer->GetWindow()->Size();
+      window_area.pos = layer->GetPosition();
+      draw = true;
+    }
+    if (draw) {
+      layer->DrawTo(*screen_, window_area);
+    }
   }
 }
```

LayerのDraw()変更

```diff
-void Layer::DrawTo(FrameBuffer& screen) const {
+void Layer::DrawTo(FrameBuffer& screen, const Rectangle<int>& area) const {
   if (window_) {
-    window_->DrawTo(screen, pos_);
+    window_->DrawTo(screen, pos_, area);
   }
 }
```

WindowのDrawTo()変更

```diff
+void Window::DrawTo(FrameBuffer& dst, Vector2D<int> pos, const Rectangle<int>& area) {
   if (!transparent_color_) {
-    dst.Copy(position, shadow_buffer_);
+    Rectangle<int> window_area{pos, Size()};
// operator&()で共通部分を計算できるように
+    Rectangle<int> intersection = area & window_area;
// Copy()にコピー元の範囲を指定できるように
+    dst.Copy(intersection.pos, shadow_buffer_, {intersection.pos - pos, intersection.size});
     return;
   }

   const auto tc = transparent_color_.value();
   auto& writer = dst.Writer();
-  for (int y = std::max(0, 0 - position.y);
-       y < std::min(Height(), writer.Height() - position.y);
+  for (int y = std::max(0, 0 - pos.y);
+       y < std::min(Height(), writer.Height() - pos.y);
        ++y) {
-    for (int x = std::max(0, 0 - position.x);
-         x < std::min(Width(), writer.Width() - position.x);
+    for (int x = std::max(0, 0 - pos.x);
+         x < std::min(Width(), writer.Width() - pos.x);
          ++x) {
       const auto c = At(Vector2D<int>{x, y});
       if (c != tc) {
-        writer.Write(position + Vector2D<int>{x, y}, c);
+        writer.Write(pos + Vector2D<int>{x, y}, c);
       }
     }
   }
```

operator&()で共通部分を計算できるように

```diff
--- a/kernel/graphics.hpp
+++ b/kernel/graphics.hpp

-template <typename T, typename U>
-auto operator +(const Vector2D<T>& lhs, const Vector2D<U>& rhs)
-    -> Vector2D<decltype(lhs.x + rhs.x)> {
-  return {lhs.x + rhs.x, lhs.y + rhs.y};
-}
+  template <typename U>
+  Vector2D<T> operator +(const Vector2D<U>& rhs) const {
+    auto tmp = *this;
+    tmp += rhs;
+    return tmp;
+  }
+
+  template <typename U>
+  Vector2D<T>& operator -=(const Vector2D<U>& rhs) {
+    x -= rhs.x;
+    y -= rhs.y;
+    return *this;
+  }
+
+  template <typename U>
+  Vector2D<T> operator -(const Vector2D<U>& rhs) const {
+    auto tmp = *this;
+    tmp -= rhs;
+    return tmp;
+  }
+};

+template <typename T, typename U>
+Rectangle<T> operator&(const Rectangle<T>& lhs, const Rectangle<U>& rhs) {
+  const auto lhs_end = lhs.pos + lhs.size;
+  const auto rhs_end = rhs.pos + rhs.size;
+  if (lhs_end.x < rhs.pos.x || lhs_end.y < rhs.pos.y ||
+      rhs_end.x < lhs.pos.x || rhs_end.y < lhs.pos.y) {
+    return {{0, 0}, {0, 0}};
+  }
+
+  auto new_pos = ElementMax(lhs.pos, rhs.pos);
+  auto new_size = ElementMin(lhs_end, rhs_end) - new_pos;
+  return {new_pos, new_size};
+}
```

Copy()にコピー元の範囲を指定できるように

```diff
--- a/kernel/frame_buffer.cpp
+++ b/kernel/frame_buffer.cpp
@@ -56,7 +56,9 @@ Error FrameBuffer::Initialize(const FrameBufferConfig& config) {
   return MAKE_ERROR(Error::kSuccess);
 }

-Error FrameBuffer::Copy(Vector2D<int> dst_pos, const FrameBuffer& src) {
+// #@@range_begin(copy)
+Error FrameBuffer::Copy(Vector2D<int> dst_pos, const FrameBuffer& src,
+                        const Rectangle<int>& src_area) {
   if (config_.pixel_format != src.config_.pixel_format) {
     return MAKE_ERROR(Error::kUnknownPixelFormat);
   }
@@ -66,23 +68,24 @@ Error FrameBuffer::Copy(Vector2D<int> dst_pos, const FrameBuffer& src) {
     return MAKE_ERROR(Error::kUnknownPixelFormat);
   }

-  const auto dst_size = FrameBufferSize(config_);
-  const auto src_size = FrameBufferSize(src.config_);
+  const Rectangle<int> src_area_shifted{dst_pos, src_area.size};
+  const Rectangle<int> src_outline{dst_pos - src_area.pos, FrameBufferSize(src.config_)};
+  const Rectangle<int> dst_outline{{0, 0}, FrameBufferSize(config_)};
+  const auto copy_area = dst_outline & src_outline & src_area_shifted;
+  const auto src_start_pos = copy_area.pos - (dst_pos - src_area.pos);

-  const Vector2D<int> dst_start = ElementMax(dst_pos, {0, 0});
-  const Vector2D<int> dst_end = ElementMin(dst_pos + src_size, dst_size);
+  uint8_t* dst_buf = FrameAddrAt(copy_area.pos, config_);
+  const uint8_t* src_buf = FrameAddrAt(src_start_pos, src.config_);

-  uint8_t* dst_buf = FrameAddrAt(dst_start, config_);
-  const uint8_t* src_buf = FrameAddrAt({0, 0}, src.config_);
-
-  for (int y = dst_start.y; y < dst_end.y; ++y) {
-    memcpy(dst_buf, src_buf, bytes_per_pixel * (dst_end.x - dst_start.x));
+  for (int y = 0; y < copy_area.size.y; ++y) {
+    memcpy(dst_buf, src_buf, bytes_per_pixel * copy_area.size.x);
     dst_buf += BytesPerScanLine(config_);
     src_buf += BytesPerScanLine(src.config_);
   }

   return MAKE_ERROR(Error::kSuccess);
 }
```

Copy()の図解
https://docs.google.com/presentation/d/1PudpLUx4uQyGLM3YADYde_FJ86gY--D0l788O2QUeFo/edit#slide=id.g137ec70c6ea_0_62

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


ウィンドウをクリックしたらダークモードに切り替えられるようにする

https://twitter.com/maeharin/status/1541300148768493569?s=20&t=srL63VP__NqTbJVq01znvA



## 疑問点

TODO