## はじめに
Movable Type 9.0 以降、管理画面のデフォルト JavaScript ライブラリは Riot.js から Svelte へと変更されました。これに伴い、コンテンツフィールドを拡張するプラグインの開発方法にも変更が生じています。

この変更については、以前の記事「[Svelte 環境で変わったコンテンツフィールドの追加方法について](https://github.com/movabletype/Documentation/wiki/Svelte-%E7%92%B0%E5%A2%83%E3%81%A7%E5%A4%89%E3%82%8F%E3%81%A3%E3%81%9F%E3%82%B3%E3%83%B3%E3%83%86%E3%83%B3%E3%83%84%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E8%BF%BD%E5%8A%A0%E6%96%B9%E6%B3%95%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)」で紹介しました。Svelte の採用は、開発効率やパフォーマンスの向上といったメリットがある一方で、事前のコンパイルが必須となったり、また Movable Type 本体のバージョンアップに合わせた再コンパイルが求められる場合があるなど、プラグイン側のメンテナンス負担増が課題となっていました。

そこで Movable Type 9.1.0 では、こうしたプラグイン開発者の負担を軽減するため、Svelte 環境においてコンパイル不要でプラグインを作成できる新たな仕組みを追加しました。本記事では、実際のプラグインファイルを見ながら、その実装方法を解説します。


## 紹介するプラグインの概要
本記事で紹介するのは ContentFieldTypeEmailCustom というプラグインです。 これは、[前回の記事](https://github.com/movabletype/Documentation/wiki/Svelte-%E7%92%B0%E5%A2%83%E3%81%A7%E5%A4%89%E3%82%8F%E3%81%A3%E3%81%9F%E3%82%B3%E3%83%B3%E3%83%86%E3%83%B3%E3%83%84%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E8%BF%BD%E5%8A%A0%E6%96%B9%E6%B3%95%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)で紹介した ContentFieldTypeEmailSvelte を、Svelte のコンパイルが不要な方法（カスタム要素を利用する方法）に書き直したものになります。

インストール方法については、[リポジトリにある README.md](https://github.com/movabletype/mt-sample-plugins-for-svelte/blob/main/README.md) をご覧ください。


## サンプルプラグインの各ファイルの説明
サンプルプラグインの各ファイルについて、Svelte のコンパイルを必要としない方法への対応に必要な変更点を順に説明します。


### plugins/ContentFieldTypeEmailCustom/config.yaml
プラグインを登録する config.yaml です。

``` yaml
name: ContentFieldTypeEmailCustom
id: ContentFieldTypeEmailCustom
key: ContentFieldTypeEmailCustom
version: 0.001000
description: <__trans phrase="This is a sample plugin to add a content field (Custom Element Field version).">
plugin_link: https://github.com/movabletype/mt-sample-plugins-for-svelte
author: Six Apart Ltd.
author_link: https://www.movabletype.org/
l10n_lexicon:
  ja:
    'This is a sample plugin to add a content field (Custom Element Field version).': コンテンツフィールドを追加するサンプルプラグイン(Custom Elementフィールド版)です。
content_field_types:
  emailc:
    label: Email (Custom Element Field version)
    data_type: varchar
    order: 55
    icon_class: ic_mail
    can_data_label_field: 1
    field_html: field_html.tmpl
    field_html_params: $Core::MT::ContentFieldType::SingleLineText::field_html_params
    replaceable: 1
    ss_validator: $Core::MT::ContentFieldType::SingleLineText::ss_validator
    list_props:
      emails:
        base: __virtual.string
        col: value_varchar
        terms: $Core::MT::ContentFieldType::Common::terms_text
        use_blank: 1
    options_validation_handler: $Core::MT::ContentFieldType::SingleLineText::options_validation_handler
    options_html: options_html.tmpl
    options_script: options_script.tmpl
    options:
      - label
      - description
      - required
      - display
      - min_length
      - max_length
      - initial_value
```

ContentFieldTypeEmailSvelte と比べるとプラグイン名等の変更のみで、ほぼ同じ内容になっています。

Riot.js 実装との違いにつきましては、[こちらのブログ記事](https://www.movabletype.jp/blog/develop-new-content-field-type.html)をご覧ください。


### plugins/ContentFieldTypeEmailCustom/tmpl/options_script.tmpl
`options_script` で指定するテンプレートです。本改善の主要な部分です。ContentFieldTypeEmailSvelte ではここで Svelte でコンパイルしたファイルを読み込んでいましたが、今回の改善を使う方法では、それが不要になりました。

``` html
<script type="module">
  ContentTypeEditor.registerCustomType(
    "emailc",
    class extends ContentTypeEditor.CustomElementFieldBase {
      connectedCallback() {
        super.connectedCallback();
        const minLengthValue = this.options.min_length ?? "0";
        const minLengthOption = document.createElement("mt-content-field-option");
        minLengthOption.id = "emailc-min_length";
        minLengthOption.setAttribute("label", window.trans("Min Length"));
        const minLengthInput = document.createElement("input");
        minLengthInput.type = "number";
        minLengthInput.name = "min_length";
        minLengthInput.id = "emailc-min_length";
        minLengthInput.className = "form-control w-25";
        minLengthInput.min = "0";
        minLengthInput.value = minLengthValue;
        minLengthInput.addEventListener("change", (e) => {
          this.options.min_length = e.target.value;
        });
        minLengthOption.appendChild(minLengthInput);
        this.appendChild(minLengthOption);
        const maxLengthValue = this.options.max_length ?? "255";
        const maxLengthOption = document.createElement("mt-content-field-option");
        maxLengthOption.id = "emailc-max_length";
        maxLengthOption.setAttribute("label", window.trans("Max Length"));
        const maxLengthInput = document.createElement("input");
        maxLengthInput.type = "number";
        maxLengthInput.name = "max_length";
        maxLengthInput.id = "emailc-max_length";
        maxLengthInput.className = "form-control w-25";
        maxLengthInput.min = "1";
        maxLengthInput.value = maxLengthValue;
        maxLengthInput.addEventListener("change", (e) => {
          this.options.max_length = e.target.value;
        });
        maxLengthOption.appendChild(maxLengthInput);
        this.appendChild(maxLengthOption);
        const initialValueValue = this.options.initial_value ?? "";
        const initialValueOption = document.createElement("mt-content-field-option");
        initialValueOption.id = "emailc-initial_value";
        initialValueOption.setAttribute("label", window.trans("Initial Value"));
        const initialValueInput = document.createElement("input");
        initialValueInput.type = "text";
        initialValueInput.name = "initial_value";
        initialValueInput.id = "emailc-initial_value";
        initialValueInput.className = "form-control";
        initialValueInput.value = initialValueValue;
        initialValueInput.addEventListener("change", (e) => {
          this.options.initial_value = e.target.value;
        });
        initialValueOption.append(initialValueInput);
        this.appendChild(initialValueOption);
      }
    }
  );
</script>
```

#### ContentTypeEditor.registerCustomType
JavaScript におけるコンテンツフィールドの追加処理になります。[前回の記事](https://github.com/movabletype/Documentation/wiki/Svelte-%E7%92%B0%E5%A2%83%E3%81%A7%E5%A4%89%E3%82%8F%E3%81%A3%E3%81%9F%E3%82%B3%E3%83%B3%E3%83%86%E3%83%B3%E3%83%84%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E8%BF%BD%E5%8A%A0%E6%96%B9%E6%B3%95%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)では関数を第二引数に取る仕様でしたが、今回はこの部分に機能が追加されて、第二引数に `CustomElementFieldBase` を継承したオブジェクトを取れるようになっています。
 

#### ContentTypeEditor.CustomElementFieldBase
`registerCustomType` で指定できるようになったオブジェクトの継承元です。ここで `connectedCallback()` をオーバーライドして、その中でオプション要素を JavaScript で追加していきます。サンプルプラグインでは、下記3つのフィールドを追加しています。
- 最小値（Min Length）
- 最大値（Max Length）
- 初期値（Initial Value） 

ここではカスタム要素 `mt-content-field-option` が定義されています。この `mt-content-field-option` を用いてフィールド設定を行うことができます。これは、以下の機能をカスタム要素として実装したものです。
- Svelte コンポーネント: `ContentFieldOption`
- Movable Type テンプレートタグ: `MTApp:ContentFieldOption`


### plugins/ContentFieldTypeEmailCustom/tmpl/options_html.tmpl
※このファイルは ContentFieldTypeEmailSvelte から変更がありません。

Riot.js 環境のコンテンツタイプ編集画面で、コンテンツフィールドの設定内容を表示するためのテンプレートファイルです。 Svelte 環境用のファイルではないため、ここでの詳細な説明は省略します。基本的には src/elements/Email.svelte と同様の内容が記載されています。詳しくは[こちらのブログ記事](https://www.movabletype.jp/blog/develop-new-content-field-type.html)をご覧ください。


### plugins/ContentFieldTypeEmailCustom/tmpl/field_html.tmpl
※このファイルは ContentFieldTypeEmailSvelte から変更がありません。

コンテンツデータ編集画面で、コンテンツフィールドの設定内容を表示するためのテンプレートファイルです。 Riot.js 環境と Svelte 環境で同じ設定が使用できるため、説明は省略します。詳しくは[こちらのブログ記事](https://www.movabletype.jp/blog/develop-new-content-field-type.html)をご覧ください。


## まとめ
Movable Type 9.1.0 の Svelte 環境において、コンパイル不要でコンテンツフィールドを追加する方法についての説明をしました。

以前紹介した Svelte コンポーネントを使用する方法と比較すると、ビルド環境の構築や維持管理の手間などが大幅に削減されます。特に、標準の UI コンポーネントに強く依存しないシンプルなフィールドを追加する場合は、今回紹介した方法が手軽でおすすめです。