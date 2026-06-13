name: 构建智能聊天助手 APK

on:
  workflow_dispatch:
  push:
    branches:
      - main
      - master

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: 获取仓库
        uses: actions/checkout@v4

      - name: 安装 Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: 安装 Android SDK
        uses: android-actions/setup-android@v3

      - name: 生成安卓项目源码
        shell: bash
        run: |
          set -e
          mkdir -p "$(dirname 'settings.gradle')"
          cat > 'settings.gradle' <<'EOF_settings_gradle'
          pluginManagement {
              repositories {
                  google()
                  mavenCentral()
                  gradlePluginPortal()
              }
          }
          
          dependencyResolutionManagement {
              repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
              repositories {
                  google()
                  mavenCentral()
              }
          }
          
          rootProject.name = "ChatAgentNative"
          include ":app"
          EOF_settings_gradle

          mkdir -p "$(dirname 'build.gradle')"
          cat > 'build.gradle' <<'EOF_build_gradle'
          plugins {
              id "com.android.application" version "8.5.2" apply false
          }
          EOF_build_gradle

          mkdir -p "$(dirname 'app/build.gradle')"
          cat > 'app/build.gradle' <<'EOF_app_build_gradle'
          plugins {
              id "com.android.application"
          }
          
          android {
              namespace "com.trae.chatagent"
              compileSdk 35
          
              defaultConfig {
                  applicationId "com.trae.chatagent"
                  minSdk 26
                  targetSdk 35
                  versionCode 1
                  versionName "1.0"
              }
          }
          EOF_app_build_gradle

          mkdir -p "$(dirname 'app/src/main/AndroidManifest.xml')"
          cat > 'app/src/main/AndroidManifest.xml' <<'EOF_app_src_main_AndroidManifest_xml'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.INTERNET" />
              <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
          
              <application
                  android:allowBackup="true"
                  android:theme="@style/AppTheme"
                  android:label="智能聊天助手"
                  android:resizeableActivity="true"
                  android:supportsRtl="true">
                  <activity
                      android:name=".MainActivity"
                      android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF_app_src_main_AndroidManifest_xml

          mkdir -p "$(dirname 'app/src/main/res/values/styles.xml')"
          cat > 'app/src/main/res/values/styles.xml' <<'EOF_app_src_main_res_values_styles_xml'
          <?xml version="1.0" encoding="utf-8"?>
          <resources>
              <style name="AppTheme" parent="@android:style/Theme.Material.NoActionBar">
                  <item name="android:fontFamily">sans</item>
                  <item name="android:windowLightStatusBar">false</item>
                  <item name="android:statusBarColor">#07111F</item>
                  <item name="android:navigationBarColor">#07111F</item>
                  <item name="android:colorAccent">#38BDF8</item>
              </style>
          </resources>
          EOF_app_src_main_res_values_styles_xml

          mkdir -p "$(dirname 'app/src/main/java/com/trae/chatagent/MainActivity.java')"
          cat > 'app/src/main/java/com/trae/chatagent/MainActivity.java' <<'EOF_app_src_main_java_com_trae_chatagent_MainActivity_java'
          package com.trae.chatagent;
          
          import android.app.Activity;
          import android.content.SharedPreferences;
          import android.graphics.Color;
          import android.graphics.Typeface;
          import android.graphics.drawable.GradientDrawable;
          import android.os.Bundle;
          import android.os.Handler;
          import android.os.Looper;
          import android.text.InputType;
          import android.view.Gravity;
          import android.view.View;
          import android.view.inputmethod.InputMethodManager;
          import android.content.Context;
          import android.widget.Button;
          import android.widget.EditText;
          import android.widget.LinearLayout;
          import android.widget.ScrollView;
          import android.widget.TextView;
          
          import org.json.JSONArray;
          import org.json.JSONObject;
          
          import java.io.BufferedReader;
          import java.io.InputStream;
          import java.io.InputStreamReader;
          import java.io.OutputStream;
          import java.net.HttpURLConnection;
          import java.net.URL;
          import java.nio.charset.StandardCharsets;
          
          public class MainActivity extends Activity {
              private static final String PREF = "chat_agent_pref";
              private final Handler mainHandler = new Handler(Looper.getMainLooper());
              private SharedPreferences pref;
          
              private LinearLayout chatPage;
              private LinearLayout settingsPage;
              private LinearLayout messageList;
              private ScrollView chatScroll;
              private EditText input;
              private EditText apiUrlInput;
              private EditText apiKeyInput;
              private EditText modelInput;
              private EditText systemPromptInput;
              private Button chatTab;
              private Button settingsTab;
              private TextView statusText;
              private JSONArray messages = new JSONArray();
              private boolean sending = false;
          
              @Override
              protected void onCreate(Bundle savedInstanceState) {
                  super.onCreate(savedInstanceState);
                  pref = getSharedPreferences(PREF, MODE_PRIVATE);
                  loadMessages();
                  buildUi();
                  renderMessages();
              }
          
              private void buildUi() {
                  ScrollView rootScroll = new ScrollView(this);
                  rootScroll.setFillViewport(true);
                  rootScroll.setBackgroundColor(Color.rgb(7, 17, 31));
          
                  LinearLayout root = new LinearLayout(this);
                  root.setOrientation(LinearLayout.VERTICAL);
                  root.setPadding(28, 36, 28, 28);
                  rootScroll.addView(root);
          
                  TextView title = text("智能聊天助手", 32, Color.WHITE);
                  title.setTypeface(Typeface.DEFAULT_BOLD);
                  title.setGravity(Gravity.CENTER_HORIZONTAL);
                  root.addView(title);
          
                  TextView subtitle = text("通用 OpenAI 兼容接口 · 自定义智能体", 14, Color.rgb(148, 163, 184));
                  subtitle.setGravity(Gravity.CENTER_HORIZONTAL);
                  root.addView(subtitle);
          
                  LinearLayout tabs = row();
                  chatTab = button("聊天");
                  settingsTab = button("设置");
                  tabs.addView(chatTab, weight());
                  tabs.addView(settingsTab, weight());
                  root.addView(tabs);
          
                  chatPage = page();
                  settingsPage = page();
                  root.addView(chatPage);
                  root.addView(settingsPage);
          
                  buildChatPage();
                  buildSettingsPage();
          
                  chatTab.setOnClickListener(v -> showPage("chat"));
                  settingsTab.setOnClickListener(v -> showPage("settings"));
                  setContentView(rootScroll);
                  showPage("chat");
              }
          
              private void buildChatPage() {
                  statusText = text("准备就绪", 14, Color.rgb(52, 211, 153));
                  chatPage.addView(statusText);
          
                  chatScroll = new ScrollView(this);
                  messageList = new LinearLayout(this);
                  messageList.setOrientation(LinearLayout.VERTICAL);
                  chatScroll.addView(messageList);
                  chatPage.addView(chatScroll, new LinearLayout.LayoutParams(
                          LinearLayout.LayoutParams.MATCH_PARENT,
                          0,
                          1
                  ));
          
                  input = inputBox("输入你想说的话");
                  input.setMinLines(2);
                  input.setMaxLines(5);
                  chatPage.addView(input);
          
                  LinearLayout actions = row();
                  Button send = button("发送");
                  Button clear = button("清空");
                  actions.addView(send, weight());
                  actions.addView(clear, weight());
                  chatPage.addView(actions);
          
                  send.setOnClickListener(v -> sendMessage());
                  clear.setOnClickListener(v -> {
                      messages = new JSONArray();
                      saveMessages();
                      renderMessages();
                      statusText.setText("对话已清空");
                  });
              }
          
              private void buildSettingsPage() {
                  settingsPage.addView(sectionTitle("模型接口"));
          
                  apiUrlInput = inputBox("API 地址");
                  apiUrlInput.setText(pref.getString("apiUrl", "https://api.deepseek.com/v1/chat/completions"));
                  settingsPage.addView(labelWrap("API 地址", apiUrlInput));
          
                  apiKeyInput = inputBox("API Key");
                  apiKeyInput.setSingleLine(true);
                  apiKeyInput.setInputType(InputType.TYPE_CLASS_TEXT | InputType.TYPE_TEXT_VARIATION_PASSWORD);
                  apiKeyInput.setText(pref.getString("apiKey", ""));
                  settingsPage.addView(labelWrap("API Key", apiKeyInput));
          
                  modelInput = inputBox("模型名");
                  modelInput.setSingleLine(true);
                  modelInput.setText(pref.getString("model", "deepseek-chat"));
                  settingsPage.addView(labelWrap("模型名", modelInput));
          
                  systemPromptInput = inputBox("智能体设定");
                  systemPromptInput.setMinLines(4);
                  systemPromptInput.setText(pref.getString("systemPrompt", "你是一个耐心、有逻辑、说中文的智能助手。回答要清晰、实用、不过度啰嗦。"));
                  settingsPage.addView(labelWrap("智能体设定", systemPromptInput));
          
                  LinearLayout actions = row();
                  Button save = button("保存设置");
                  Button test = button("测试连接");
                  actions.addView(save, weight());
                  actions.addView(test, weight());
                  settingsPage.addView(actions);
          
                  settingsPage.addView(sectionTitle("找 API 的方法"));
                  settingsPage.addView(infoCard("优先找写着“OpenAI 兼容接口”的平台。你需要三样东西：API 地址、API Key、模型名。DeepSeek 可先用默认地址和模型名，自己填 Key。"));
                  settingsPage.addView(infoCard("API Key 不要发给别人，也不要放到 GitHub。这个 App 会把 Key 只保存在你的手机本地。"));
          
                  save.setOnClickListener(v -> {
                      saveSettings();
                      statusText.setText("设置已保存");
                      showPage("chat");
                  });
                  test.setOnClickListener(v -> {
                      saveSettings();
                      testConnection();
                  });
              }
          
              private void showPage(String page) {
                  chatPage.setVisibility("chat".equals(page) ? View.VISIBLE : View.GONE);
                  settingsPage.setVisibility("settings".equals(page) ? View.VISIBLE : View.GONE);
                  chatTab.setAlpha("chat".equals(page) ? 1f : 0.55f);
                  settingsTab.setAlpha("settings".equals(page) ? 1f : 0.55f);
              }
          
              private void sendMessage() {
                  String text = input.getText().toString().trim();
                  if (text.isEmpty() || sending) return;
                  if (pref.getString("apiKey", "").trim().isEmpty()) {
                      statusText.setText("请先在设置页填写 API Key");
                      showPage("settings");
                      return;
                  }
                  appendMessage("user", text);
                  input.setText("");
                  hideKeyboard();
                  callModel(false);
              }
          
              private void testConnection() {
                  if (pref.getString("apiKey", "").trim().isEmpty()) {
                      statusText.setText("请先填写 API Key");
                      showPage("chat");
                      return;
                  }
                  appendMessage("user", "请用一句话回复：连接测试成功。");
                  callModel(true);
                  showPage("chat");
              }
          
              private void callModel(boolean testMode) {
                  sending = true;
                  statusText.setText(testMode ? "正在测试连接..." : "正在思考...");
                  renderMessages();
          
                  new Thread(() -> {
                      try {
                          String reply = requestChatCompletion();
                          mainHandler.post(() -> {
                              appendMessage("assistant", reply);
                              statusText.setText("回复完成");
                              sending = false;
                          });
                      } catch (Exception e) {
                          mainHandler.post(() -> {
                              appendMessage("assistant", "请求失败：" + e.getMessage());
                              statusText.setText("请求失败，请检查 API 地址、Key、模型名和网络");
                              sending = false;
                          });
                      }
                  }).start();
              }
          
              private String requestChatCompletion() throws Exception {
                  String apiUrl = pref.getString("apiUrl", "").trim();
                  String apiKey = pref.getString("apiKey", "").trim();
                  String model = pref.getString("model", "deepseek-chat").trim();
                  String systemPrompt = pref.getString("systemPrompt", "").trim();
                  if (apiUrl.isEmpty()) throw new Exception("API 地址为空");
                  if (apiKey.isEmpty()) throw new Exception("API Key 为空");
                  if (model.isEmpty()) throw new Exception("模型名为空");
          
                  JSONObject body = new JSONObject();
                  body.put("model", model);
                  JSONArray apiMessages = new JSONArray();
                  if (!systemPrompt.isEmpty()) {
                      JSONObject sys = new JSONObject();
                      sys.put("role", "system");
                      sys.put("content", systemPrompt);
                      apiMessages.put(sys);
                  }
                  int start = Math.max(0, messages.length() - 16);
                  for (int i = start; i < messages.length(); i++) {
                      apiMessages.put(messages.getJSONObject(i));
                  }
                  body.put("messages", apiMessages);
                  body.put("temperature", 0.7);
          
                  HttpURLConnection conn = (HttpURLConnection) new URL(apiUrl).openConnection();
                  conn.setRequestMethod("POST");
                  conn.setConnectTimeout(30000);
                  conn.setReadTimeout(60000);
                  conn.setDoOutput(true);
                  conn.setRequestProperty("Content-Type", "application/json; charset=utf-8");
                  conn.setRequestProperty("Authorization", "Bearer " + apiKey);
          
                  try (OutputStream os = conn.getOutputStream()) {
                      os.write(body.toString().getBytes(StandardCharsets.UTF_8));
                  }
          
                  int code = conn.getResponseCode();
                  InputStream stream = code >= 200 && code < 300 ? conn.getInputStream() : conn.getErrorStream();
                  String response = readAll(stream);
                  if (code < 200 || code >= 300) {
                      throw new Exception("HTTP " + code + "：" + response);
                  }
          
                  JSONObject json = new JSONObject(response);
                  JSONArray choices = json.getJSONArray("choices");
                  JSONObject message = choices.getJSONObject(0).getJSONObject("message");
                  return message.optString("content", "").trim();
              }
          
              private String readAll(InputStream stream) throws Exception {
                  BufferedReader br = new BufferedReader(new InputStreamReader(stream, StandardCharsets.UTF_8));
                  StringBuilder sb = new StringBuilder();
                  String line;
                  while ((line = br.readLine()) != null) {
                      sb.append(line);
                  }
                  return sb.toString();
              }
          
              private void appendMessage(String role, String content) {
                  try {
                      JSONObject obj = new JSONObject();
                      obj.put("role", role);
                      obj.put("content", content);
                      messages.put(obj);
                      saveMessages();
                      renderMessages();
                  } catch (Exception ignored) {
                  }
              }
          
              private void renderMessages() {
                  if (messageList == null) return;
                  messageList.removeAllViews();
                  for (int i = 0; i < messages.length(); i++) {
                      try {
                          JSONObject msg = messages.getJSONObject(i);
                          String role = msg.optString("role");
                          String content = msg.optString("content");
                          messageList.addView(messageBubble(role, content));
                      } catch (Exception ignored) {
                      }
                  }
                  chatScroll.post(() -> chatScroll.fullScroll(View.FOCUS_DOWN));
              }
          
              private TextView messageBubble(String role, String content) {
                  boolean user = "user".equals(role);
                  TextView tv = text((user ? "你：\n" : "助手：\n") + content, 15, Color.WHITE);
                  GradientDrawable bg = new GradientDrawable();
                  bg.setColor(user ? Color.rgb(14, 116, 144) : Color.rgb(30, 41, 59));
                  bg.setCornerRadius(20);
                  tv.setBackground(bg);
                  tv.setPadding(18, 14, 18, 14);
                  LinearLayout.LayoutParams lp = new LinearLayout.LayoutParams(
                          LinearLayout.LayoutParams.MATCH_PARENT,
                          LinearLayout.LayoutParams.WRAP_CONTENT
                  );
                  lp.setMargins(0, 8, 0, 8);
                  tv.setLayoutParams(lp);
                  return tv;
              }
          
              private void saveSettings() {
                  pref.edit()
                          .putString("apiUrl", apiUrlInput.getText().toString().trim())
                          .putString("apiKey", apiKeyInput.getText().toString().trim())
                          .putString("model", modelInput.getText().toString().trim())
                          .putString("systemPrompt", systemPromptInput.getText().toString().trim())
                          .apply();
              }
          
              private void loadMessages() {
                  try {
                      messages = new JSONArray(pref.getString("messages", "[]"));
                  } catch (Exception e) {
                      messages = new JSONArray();
                  }
              }
          
              private void saveMessages() {
                  pref.edit().putString("messages", messages.toString()).apply();
              }
          
              private void hideKeyboard() {
                  try {
                      InputMethodManager imm = (InputMethodManager) getSystemService(Context.INPUT_METHOD_SERVICE);
                      imm.hideSoftInputFromWindow(input.getWindowToken(), 0);
                  } catch (Exception ignored) {
                  }
              }
          
              private TextView text(String value, int sp, int color) {
                  TextView tv = new TextView(this);
                  tv.setText(value);
                  tv.setTextSize(sp);
                  tv.setTextColor(color);
                  tv.setPadding(0, 10, 0, 10);
                  return tv;
              }
          
              private TextView sectionTitle(String value) {
                  TextView tv = text(value, 22, Color.WHITE);
                  tv.setTypeface(Typeface.DEFAULT_BOLD);
                  tv.setPadding(0, 28, 0, 10);
                  return tv;
              }
          
              private TextView infoCard(String value) {
                  TextView tv = text(value, 14, Color.LTGRAY);
                  GradientDrawable bg = new GradientDrawable();
                  bg.setColor(Color.rgb(15, 23, 42));
                  bg.setStroke(2, Color.rgb(51, 65, 85));
                  bg.setCornerRadius(18);
                  tv.setBackground(bg);
                  tv.setPadding(18, 16, 18, 16);
                  return tv;
              }
          
              private Button button(String value) {
                  Button b = new Button(this);
                  b.setText(value);
                  b.setTextSize(16);
                  b.setAllCaps(false);
                  b.setTextColor(Color.WHITE);
                  GradientDrawable bg = new GradientDrawable(
                          GradientDrawable.Orientation.LEFT_RIGHT,
                          new int[]{Color.rgb(14, 165, 233), Color.rgb(16, 185, 129)}
                  );
                  bg.setCornerRadius(22);
                  b.setBackground(bg);
                  b.setPadding(8, 8, 8, 8);
                  return b;
              }
          
              private EditText inputBox(String hint) {
                  EditText e = new EditText(this);
                  e.setHint(hint);
                  e.setTextColor(Color.WHITE);
                  e.setHintTextColor(Color.rgb(148, 163, 184));
                  e.setTextSize(16);
                  GradientDrawable bg = new GradientDrawable();
                  bg.setColor(Color.rgb(15, 23, 42));
                  bg.setStroke(2, Color.rgb(51, 65, 85));
                  bg.setCornerRadius(18);
                  e.setBackground(bg);
                  e.setPadding(16, 12, 16, 12);
                  return e;
              }
          
              private LinearLayout labelWrap(String label, View child) {
                  LinearLayout wrap = new LinearLayout(this);
                  wrap.setOrientation(LinearLayout.VERTICAL);
                  wrap.addView(text(label, 14, Color.LTGRAY));
                  wrap.addView(child);
                  return wrap;
              }
          
              private LinearLayout row() {
                  LinearLayout row = new LinearLayout(this);
                  row.setOrientation(LinearLayout.HORIZONTAL);
                  row.setGravity(Gravity.CENTER);
                  row.setPadding(0, 8, 0, 8);
                  return row;
              }
          
              private LinearLayout page() {
                  LinearLayout page = new LinearLayout(this);
                  page.setOrientation(LinearLayout.VERTICAL);
                  return page;
              }
          
              private LinearLayout.LayoutParams weight() {
                  return new LinearLayout.LayoutParams(0, LinearLayout.LayoutParams.WRAP_CONTENT, 1);
              }
          }
          EOF_app_src_main_java_com_trae_chatagent_MainActivity_java

      - name: 安装 Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'

      - name: 安装 Android 平台
        shell: bash
        run: |
          sdkmanager 'platforms;android-35' 'build-tools;35.0.0'

      - name: 构建 APK
        run: gradle assembleDebug

      - name: 上传 APK
        uses: actions/upload-artifact@v4
        with:
          name: chat-agent-native-apk
          path: app/build/outputs/apk/debug/app-debug.apk
