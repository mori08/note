# plan

以下のファイルを指定されたパスに作成してください。
中身は精査せず、そのまま作成してください。

```cpp:Game/Main.cpp
TOMLValue Member(const TOMLValue& toml, const String& key) {
  if (toml.hasMember(key)) {
    return toml[key];
  }
  return TOMLValue{};
}

template <class T>
T Get(const TOMLValue& toml, const String& key) {
  if (auto value = Member(toml, key).getOpt<T>()) {
    return *std::move(value);
  }
  throw Error{U"TOML 必須キーがないか型が違う"};
}

struct Person {
  Vec2 pos;
  Texture texture;
  
  [[nodiscard]]
  static Person FromToml(const TOMLValue& toml) {
    return Person {
      .pos = Vec2{ Get<double>(toml, "x"), Get<double>(toml, U"y") },
      .texture = Texture{ Get<String>(toml, U"texture") },
    };
  }
  
  void draw() const {
    texture.drawAt(pos);
  }
};

void Main() {
  ScreenCapture::SetShortcutKeys({ KeyP });
  ScreenCapture::SetScreenshotDirectory(U"Screenshot/");

  TOMLReader setting{U"setting.toml"};
  Person player = Person::FromToml(setting[U"Player"]);
  
  while (System::Update()) {
    player.draw();
  }
}
```

```toml:Game/App/setting.toml
[Player]
x = 400.0
y = "300"
texture = "example/siv3d-kun.jpg"
```
