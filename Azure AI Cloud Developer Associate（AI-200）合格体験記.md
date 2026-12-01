# Azure AI Cloud Developer Associate（AI-200）合格体験記

2026 年 3 月、Microsoft は[多くの認定資格を AI に関する後継資格に置き換える](https://techcommunity.microsoft.com/blog/skills-hub-blog/the-ai-job-boom-is-here-are-you-ready-to-showcase-your-skills/4494128)ことを発表しました。6 月には [AI ファーストな世界のために構築された新資格たちの詳細](https://techcommunity.microsoft.com/blog/skills-hub-blog/microsoft-credentials-roundup-june-2026/4528350)が明かされています。

|廃止試験|廃止資格|相当する新試験|相当する新資格|
|:----|:----|:----|:----|
|DP-100|Microsoft Certified: Azure Data Scientist Associate|AI-300|[Microsoft Certified: Machine Learning Operations Engineer Associate](https://learn.microsoft.com/ja-jp/credentials/certifications/operationalizing-machine-learning-and-generative-ai-solutions/)|
|AZ-204|Microsoft Certified: Azure Developer Associate|AI-200|[Microsoft Certified: Azure AI Cloud Developer Associate](https://learn.microsoft.com/ja-jp/credentials/certifications/azure-ai-cloud-developer-associate/)|
|MB-280|Microsoft Certified: Dynamics 365 Customer Experience Analyst Associate|AB-210|[Microsoft Certified: Dynamics 365 Sales AI Consultant Associate](https://learn.microsoft.com/ja-jp/credentials/certifications/d365-sales-ai-consultant-associate/)|
|AZ-500|Microsoft Certified: Azure Security Engineer Associate|SC-500|[Microsoft Certified: Cloud and AI Security Engineer Associate](https://learn.microsoft.com/ja-jp/credentials/certifications/cloud-and-ai-security-engineer-associate/)|
|PL-200|Microsoft Certified: Power Platform Functional Consultant Associate|AB-410|[Microsoft Certified: Intelligent Applications Builder Associate](https://learn.microsoft.com/ja-jp/credentials/certifications/intelligent-applications-builder-associate/)|
|MS-102|Microsoft 365 Certified: Administrator Expert|AB-650|[Microsoft 365 Certified: AI Services Administrator Associate](https://learn.microsoft.com/ja-jp/credentials/certifications/ai-services-administrator-associate/)|
|MB-330|Microsoft Certified: Dynamics 365 Supply Chain Management Functional Consultant Associate|AB-330|[Microsoft Certified: Supply Chain Management AI Consultant Associate](https://learn.microsoft.com/ja-jp/credentials/certifications/supply-chain-management-ai-consultant-associate/)|

本稿はそのうち、Azure AI Cloud Developer Associate（AI-200）の合格体験記です。得点は 870 点でした。

:::note info
本記事は [Microsoft 認定資格試験 - 受験者契約](https://learn.microsoft.com/ja-jp/credentials/support/certification-exam-candidate-agreement)に則り、試験で出題された内容に触れることはありません。
:::

## 所持資格と実務経験

メガクラウドそれぞれのアソシエイト資格ないしプロフェッショナル資格の取得経験があります：

* Microsoft Certified: Azure Developer Associate (AZ-204)
* Google Cloud Certified: Associate Cloud Engineer
* AWS Certified Solutions Architect - Professional (SAP-C02)
  * [合格体験記](https://qiita.com/yokra9/items/164299706d2a20b4b699)

また、Azure / AWS では AI 関連のファンダメンタル資格も取得しています：

* Microsoft Certified: Azure AI Fundamentals（AI-900）
* AWS Certified AI Practitioner（AIF-C01）
  * [合格体験記](https://qiita.com/yokra9/items/3302930cd10437d02b6c)

実務でベクトル検索や MCP サーバ開発を含む AI ソリューション開発に携わっていることもあり、これ幸いと AZ-204 からの置き換えとなる AI-200 を受験することにしました。

## 学習教材

Microsoft 認定資格の場合、やはりなんといっても MS Learn です。

* [Microsoft 認定: Azure AI クラウド 開発者アソシエイト - Certifications | Microsoft Learn](https://learn.microsoft.com/ja-jp/credentials/certifications/azure-ai-cloud-developer-associate/)

コースの内容から、「AI ファースト」という割には AZ-204 で問われた Azure 上でのソリューション開発に関する知識を問われることがわかります。配分を見ても半分以上は AZ-204 で測定されたスキルと類似しています。

* [AZ-204 で測定されたスキル](https://learn.microsoft.com/ja-jp/credentials/certifications/resources/study-guides/az-204#skills-measured-as-of-january-14-2026)
  * Azure 計算ソリューションの開発 (25～30％)
  * Azure ストレージ向けの開発 (15～20％)
  * Azure Security の実装 (15～20％)
  * Azure ソリューションの監視、トラブルシューティング、最適化 (5～10％)
  * Azure サービスとサードパーティ サービスに接続し、使用する (20～25％)
* [AI-200 で測定されるスキル](https://learn.microsoft.com/ja-jp/credentials/certifications/resources/study-guides/ai-200#skills-at-a-glance)
  * Azure でコンテナー化されたソリューションを開発する (20～25％)
  * Azure データ管理サービスを使用して AI ソリューションを開発する (25～30％)
    * 差異：ベクトル検索（Cosmos DB / pgvector / Redis Search）
  * Azure サービスに接続して使用する (20～25％)
  * Azure ソリューションのセキュリティ保護、監視、トラブルシューティング (20～25％)
    * 差異：OpenTelemetry / KQL

趣味や業務でコンテナ / PaaS ベースの AI ソリューションを構築した経験がある方なら、スムーズに学習を進められるのではないでしょうか。私の場合、業務で AI ソリューション開発を実践していたこと、AZ-204 を取得済みだったこともあり、対策自体は 2 週間程度で十分でした。もしそういった経験がない方なら、一度自分で手を動かしてみると知識の定着に繋がるはずです。[^1]

[^1]: 手始めに RAG アプリを作成しようとして Azure AI Search を選びたくなる気持ちはわかりますが、便利すぎて詳細が隠蔽されてしまう上に AI-200 の学習ガイドに含まれません。Cosmos DB や pgvector、 Redis Search で地道に実装しましょう。

なお、[アソシエイト、エキスパート、スペシャリティ試験では受験中に MS Learn を閲覧できる](https://techcommunity.microsoft.com/blog/skills-hub-blog/introducing-a-new-resource-for-all-role-based-microsoft-certification-exams/3500870)ので、使い勝手を覚えて損はありません。

## 模擬試験

いくら試験中に MS Learn が見られると言っても、膨大な出題数に練習なしで臨むのは至難の業でしょう。[^2] 模擬試験を受験して、知識の定着を確かめましょう。

[^2]: 実際、見直しが終わった時点での残り時間は 20 分のみでした。MS Learn は細かな個所の確認に留めるつもりで臨んだほうが安心でしょう。

### MS 公式

* [Practice Assessment for Exam AI-200: Developing AI Apps and Agents on Azure](https://aiskillsnavigator.microsoft.com/ja-jp/credentials/cert-c8bca807654f6efc31cadb95ede6b0729abd1efb29cbb608f768b4de78edf92b)（￥0）
  * 50 問
  * 出題の雰囲気を掴むのに良いでしょう。
* [試験サンドボックス](https://go.microsoft.com/fwlink/?linkid=2226877)（￥0）
  * 模擬試験ではありませんが、UI や出題形式（ケーススタディなど）に慣れる意味では有用です。

### サードパーティ

* [AI-200 Developing AI Cloud Solutions on Azure Practice Tests | Udemy](https://www.udemy.com/course/ai200-tests)（￥4,200）
  * 25 問 * 4
  * 問題の難易度、解説の分量ともに納得できるものでした。
  * [同作者のビデオ講座 + 模擬試験 50 問](https://www.udemy.com/course/ai200-azure/)（￥6,200）も開講されています。
* [AI-200 Azure AI Cloud Developer Practice Tests 2026 | Udemy](https://www.udemy.com/course/ai-200-azure-ai-cloud-developer-practice-tests/)（￥2,600）
  * 60 問 * 5
  * 難易度は低めで、解説はあまり詳しくありませんでした。
  * 問題量が多いので、制限時間内に解答する練習として使えます。

## まとめ

以上、私が実践した学習教材等のご紹介でした。AZ-20X に合格している人であれば、AI-200 の受験は AI 時代に必要とされる知識を差分で身に付けられる良い機会となるはずです。もし AI ソリューション開発を実務で行っている人であれば、それほど構えなくても挑戦できる内容なので一度 MS 公式の模擬試験で力試しするのもよいでしょう。これから AI-200 の取得を目指す方の参考になれば幸いです。

## 参考リンク

* [The AI job boom is here. Are you ready to showcase your skills? | Microsoft Community Hub](https://techcommunity.microsoft.com/blog/skills-hub-blog/the-ai-job-boom-is-here-are-you-ready-to-showcase-your-skills/4494128)
* [Microsoft Credentials roundup: June 2026 | Microsoft Community Hub](https://techcommunity.microsoft.com/blog/skills-hub-blog/microsoft-credentials-roundup-june-2026/4528350)
* [Microsoft、4つのAI関連資格を新設　“AI求人ブーム”に対応 - ITmedia AI＋](https://www.itmedia.co.jp/aiplus/article/2604/07/1260407073/)
* [無償でAIスキルを学べる「AI SKILLS NAVIGATOR」日本語版、マイクロソフトが公開 - 窓の杜](https://forest.watch.impress.co.jp/docs/news/1657610.html)
