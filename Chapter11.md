# 【Tidy First?】11章 ステートメントを小分けにする

この章もまたコンパクトでんな。

> 大きなコードのチャンクを読んでいると、「ああ、ここはこれをしていて、あそこであれをしているのか」とわかる。そのあいだに空行を入れよう。

ここでのチャンクというのは「かたまり」ぐらいの意味で、特にテクニカルタームとして使っているのではないと思います。テクニカルタームとしてチャンクという用語もあるのですが、ここは多分違う。英語の技術書がすらすらと読めたらいいなあと思うことしきりですが、英語の技術書を読んでいて「訳すときに同じ単語を訳し分けて簡潔に出来るのは母語が英語じゃない利点だな」と感じることもあります。「Windows」って書いたらマイクロソフトのOSの名前のことで、「ウィンドウ」って書いたら画面上で個々のアプリケーションが制御している移動出来る枠のこと・・・みたいな。英語だと「これ、どっちの意味のWindows？」ってなることがありますよね。アルファベット、ひらがな、カタカナ、漢字を混ぜて文書が書けるのは表現力が高いです。学習コストも高いけど。

それはともかく、ここでKentでは、「コードを読んで、あとから空行を入れる修正をする」と言っているのではなくて、「でっけえ読みづらいコードをムカつきながら読んでる時は、コードに空行を入れながら読もう」と言っているってことです。つまり、ファイルを修正しながら読むんです。これを私がやってるとビビる奴がたまにいますね。「タンバリンさん、変更しながら進めてたらわけわからなくなったり、動かなくなったりしないですか？」とね。

わけがわからないくなる・・・というか、わけわからないから整理のための修正(Tidying)しながら読んでるわけだし、動かなくなったかどうかはxUnitが教えてくれるし、うっかり壊したらgit checkoutすればいいじゃないですか。逆に言えば、テストコードが書かれておらずGit管理もされてないコードは読めないです。テストなしでコードレビューを依頼してくる奴は門前払い。

でも、ステートメントをどう小分けにするかにはかなりいろんな工夫があり得ます。例えば、こんなJavaのコードがあったとしましょう

```
private @CheckForNull URL findResource(@NonNull String path) throws IOException {
    if (path == null || path.isBlank()) return null;
    if (path.contains("..")) // crude avoidance of directory traversal attack
        throw new IllegalArgumentException(path);
    String name;
    if (path.charAt(0) == '/') name = "assets" + path;
    else name = "assets/" + path;
    ClassLoader cl = Jenkins.class.getClassLoader();
    URL url = ClassLoaderReflectionToolkit._findResource(cl, name);
    if (url == null) {
        // pick the last one, which is the one closest to the leaf of the classloader tree.
        Enumeration<URL> e = cl.getResources(name);
        while (e.hasMoreElements()) url = e.nextElement(); 
    }
    return url;
}
```

むちっとしてますね。20行もないコードですが、かなりの圧迫感です。ざっと眺めてみると、3つのパートにわけられそうですね。空行を入れましょう。

```
private @CheckForNull URL findResource(@NonNull String path) throws IOException {
    if (path == null || path.isBlank()) return null;
    if (path.contains("..")) // crude avoidance of directory traversal attack
        throw new IllegalArgumentException(path);

    String name;
    if (path.charAt(0) == '/') name = "assets" + path;
    else name = "assets/" + path;

    ClassLoader cl = Jenkins.class.getClassLoader();
    URL url = ClassLoaderReflectionToolkit._findResource(cl, name);
    if (url == null) {
        // pick the last one, which is the one closest to the leaf of the classloader tree.
        Enumeration<URL> e = cl.getResources(name);
        while (e.hasMoreElements()) url = e.nextElement(); 
    }
    return url;
}
```

1つ目のパートは早期リターンですね。1章で出てきたガード説が使われてます。2つ目のパートは引数の処理です。pathを引数で渡されてますが、それをnameに変換しています。3つ目のパートではもうpathは使われておらず、nameだけが使われています。3つ目がメインの処理ですね。正直、これでもう全然読める感じある。

では、この3つのパートの中も空行で分割していきたいとしましょう。そうすると、分割の階層構造が出来ます。それはどう表現しましょうか。例えば1階層目のパートの分割は空行を2行にするというのもあり得ますね。あるいは、仕切り線を入れるというのもあり得るでしょう。こんな感じ。

```
private @CheckForNull URL findResource(@NonNull String path) throws IOException {
    if (path == null || path.isBlank()) return null;
    if (path.contains("..")) // crude avoidance of directory traversal attack
        throw new IllegalArgumentException(path);

    /**************************************************************************/

    String name;
    if (path.charAt(0) == '/') name = "assets" + path;
    else name = "assets/" + path;

    //------------------------------------------------------------------------//

    ClassLoader cl = Jenkins.class.getClassLoader();
    URL url = ClassLoaderReflectionToolkit._findResource(cl, name);
    if (url == null) {
        // pick the last one, which is the one closest to the leaf of the classloader tree.
        Enumeration<URL> e = cl.getResources(name);
        while (e.hasMoreElements()) url = e.nextElement(); 
    }
    return url;
}
```

例なので2種類使ってますが、統一した方がもちろん良いです。あるいは、パートごとにコメントで見出しを付けるのもいいですね

```
private @CheckForNull URL findResource(@NonNull String path) throws IOException {
    // ### 早期リターン    
    if (path == null || path.isBlank()) return null;
    if (path.contains("..")) // crude avoidance of directory traversal attack
        throw new IllegalArgumentException(path);

    // ### 引数処理
    String name;
    if (path.charAt(0) == '/') name = "assets" + path;
    else name = "assets/" + path;

    // ### メイン
    ClassLoader cl = Jenkins.class.getClassLoader();
    URL url = ClassLoaderReflectionToolkit._findResource(cl, name);
    if (url == null) {
        // pick the last one, which is the one closest to the leaf of the classloader tree.
        Enumeration<URL> e = cl.getResources(name);
        while (e.hasMoreElements()) url = e.nextElement(); 
    }
    return url;
}
```

コードはこういう分割やコメント付けをしながら読みます。そして、その後でリファクタリングする。そうすると最終的には2行の空行や仕切り線や見出しはなくなっちゃうかもしれません。コードを綺麗にするとそんなのなくてもわかるようになることが多いです。その場合には「せっかく書いたのに・・・」という貧乏性は捨てて、サクッと消して下さい。

ちなみに、この例題のコードのオリジナル([Jenkinsのコード](https://github.com/jenkinsci/jenkins/blob/master/core/src/main/java/jenkins/model/AssetManager.java)からパクってきました)はこうです。それをわざとわかりにくくしました(ifから"{ }"を取るのは邪悪！)。オリジナルには過剰な分割はないですけど、普通にわかりやすいですよね。この例題をTidyingした場合の模範解答の1つがこれですが、どのぐらいやっとけばいいかというのは、チームの文化やメンバーのスキルに依存しますのでたっぷり考えて下さい。あなたがテックリードならばあなたの流儀にみんな合わせますから、特にちゃんと考えること！

```
private @CheckForNull URL findResource(@NonNull String path) throws IOException {
    if (path == null || path.isBlank()) {
        return null;
    }

    if (path.contains("..")) // crude avoidance of directory traversal attack
        throw new IllegalArgumentException(path);

    String name;
    if (path.charAt(0) == '/') {
        name = "assets" + path;
    } else {
        name = "assets/" + path;
    }

    ClassLoader cl = Jenkins.class.getClassLoader();
    URL url = ClassLoaderReflectionToolkit._findResource(cl, name);
    if (url == null) {
        // pick the last one, which is the one closest to the leaf of the classloader tree.
        Enumeration<URL> e = cl.getResources(name);
        while (e.hasMoreElements()) {
            url = e.nextElement();
        }
    }
    return url;
}
```

こうしてみると、内容だけじゃなくて文字の密度感みたいなものもコードの読みやすさに大きく影響してることがわかりますね。

というわけで、「どんな髭剃りにも哲学がある」みたいな話になりましたが、まずは空行を入れるのが第1歩ってことで。