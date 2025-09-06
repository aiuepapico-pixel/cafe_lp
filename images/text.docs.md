おしゃれなカフェのサイトを作成してください。
images/header1.jpg,images/header2.jpg,images/header3.jpg,images/header4.jpgをヘッダーの背景としてスライドして順番に表示させるように使用し、その他の視覚要素はCSSとFont Awesomeで実装します。

要件：
1. プロジェクト構成
   - index.html（ルートディレクトリ）
   - css/styles.css（スタイルシート）
   - js/main.js（JavaScriptファイル）
   - images/header1,images/header2,images/header3,images/header4（ヘッダーロゴ）
   - 
2. デザイン
   - モダンでプロフェッショナルな印象
   - 配色：ベージュ（#f5f5f5）を基調としたおちついたデザイン
   - レスポンシブ対応
   - スクロールアニメーション
   - インタラクティブな要素
   - images/の画像を使用してください

3. 構成
   - ヘッダー：
     - ロゴ（images/header1,images/header2,images/header3,images/header4をスライドして順番に表示）
     - ナビゲーションメニュー（ホーム,about,menu,contact,blog）  
   - ヒーローセクション：
     - 大きな見出し(sunrise coffee)
     - menu(coffee,cakes,drinks,foods)
     - CTAボタン
     - 背景はベージュのグラデーション
   - 機能紹介：
     - Font Awesomeアイコンと説明文
     - menu(coffee,cakes,drinks,foods)
   - 地図(Google Maps)
   - お問い合わせフォーム
   - フッター

4. 使用技術
   - HTML
   - CSS（Flexbox/Grid）
   - JavaScript（アニメーション）
   - Google Fonts（Noto Sans JP）
   - Font Awesome（アイコン）

5. 視覚要素の実装
   - ヒーロー背景：CSSグラデーション
     ```css
     background: linear-gradient(45deg,#f5f5f5,#e0e0e0);
     ```
   - 機能アイコン：Font Awesome
   
     ```html   
     <i class="fas fa-coffee"></i>
     <i class="fas fa-cake"></i>
     <i class="fas fa-cocktail"></i>
     <i class="fas fa-utensils"></i>
     ```
   - その他の装飾：CSSで実装

6. アニメーション要件
   - スクロールに応じて要素がフェードイン
   - ホバー時の滑らかな変化効果
   - スムーズスクロール
   - ハンバーガーメニューのアニメーション（モバイル時）
   - 料金プランカードのホバーエフェクト

7. テキストコンテンツ
   - ヒーロー見出し：「sunrise coffee」
   - サブタイトル：「毎日にsunshineをお届けします」
     笑顔にするおいしい一杯を
   - menu   
     - coffee
     - cakes
     - drinks
     - foods
   -アクセス
    -地図(Google Maps)
   -お問い合わせフォーム
    -名前
    -メールアドレス
    -メッセージ
    -送信ボタン
   -フッター
     

8. インタラクション
   - ナビゲーションメニューのホバーエフェクト
   - CTAボタンのホバーアニメーション
   - スクロールトップボタンのフェードイン/アウト

