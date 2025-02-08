# 【Tidy First?】[4章 新しいインターフェイス、古い実装](https://learning.oreilly.com/library/view/tidy-first-ge-ren-deshi-jian-surujing-yan-zhu-yi-de-sohutoueashe-ji/9784814400911/ch04.xhtml)

2ページどころか20行ぐらいしかない章ですが(笑)、なかなかに示唆深いです。コーディングの経験が浅いと何をいっているのかわからないかもしれないから補足しますが、例えば、こういう話です。

私がレビュアをしていて、開発者がこんな感じのメソッドを作ってきたとします

```
public void doSomething(String first, String Second, String third, String fourth, String fifth){
    ....
}
```

* 私「引数多すぎねぇ？」
* 開「あ、でも、○○のときはfirtstとthirdだけいれて後はnullでいいです。××の時はfirstとsecondとforth, △△の時はfirst, second, fifthが入れて後はnullです。5つ全部入れる必要はないからそんなに大変ではないです」

つまり、これは本来3つあるメソッドの、実装を共通にしてしまったということなんですね。すっごくありがちです。ま、コピペで3つ作らなかったのは良かったネ

こういうのは、サクッと直しましょう

```
public void do○○(String first, String third){
    return doSomething(first, null, third, null, null);
}

public void do××(String first, String second, String fourth){
    return doSomething(first, second, null, forth, null);
}

public void do△△(String first, String second, String fifth){
    return doSomething(first, second, null, null, fifth);
}

private void doSomething(String first, String second, String third, String fourth, String fifth){
    ....
}
```

こうします。テストも上の3つをテストするコードに変更するのをお忘れなく。