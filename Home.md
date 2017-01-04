Welcome to the CalcApp wiki!


お疲れ様でした！ 全く問題なくできていましたので、合格です！

1点だけアドバイスですが、 今回の電卓アプリでは、無条件にDoubleで計算をおこなっているため、例えば、123456789 + 0 などを計算すると、1.2345679E8 のように、 「おや？」という結果が表示されることがあったかと思います。（桁落ち、と言います）

おそらく多くの人が 123456789 + 0 に期待する結果は「123456789」 なので、たとえば、小数点の計算がない場合はDouble型ではなくLong型で計算をし、桁落ちをしないようにする、など一工夫すると、更にいいアプリになります。 ユーザ視点で実装を進めると、小さなことでも、結構よろこばれますので、今後の課題を進めていく際に少しずつ心がけてみて下さい。

すごくざっくり書くと、こんな感じです。

[5:04]  
＃足し算しか書いていませんが、他の演算も同様に・・・

[5:05]  
＃そして、動作確認もしていません、すみません・・・

[5:06]  
ポイントとしては、入力されたテキストに `.` を含むかどうかを、事前に StringのindexOfというメソッドで検査しています。

TextView textView1 = (TextView) findViewById(R.id.textview1);
TextView textView2 = (TextView) findViewById(R.id.textview2);

String valueText1 = textView1.getText().toString();
String valueText2 = textView2.getText().toString();

if (valueText1.indexOf('.') == -1 && valueText2.indexOf('.') == -1) {
  long result = Long.parseLong(valueText1) + Long.parseLong(valueText2);
  String resultString = Long.toString(result);
  showSecondActivity(resultString);
} else {
  double result = Double.parseDouble(valueText1) + Double.parseDouble(valueText2);
  String resultString = Double.toString(result);
  showSecondActivity(resultString);
}
```

```private void showSecondActivity(String result) {
  Intent intent = new Intent(this, SecondActivity.class);
  intent.putExtra("resultValue", result);
  startActivity(intent);
}