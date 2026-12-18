**データの前処理**

収集したツイートデータに対してテキスト前処理を実施した。ツイート内のノイズを除去するために**クリーニング**手法を適用した。具体的には、@（メンション）、URL、全角スペース、改行、絵文字（ピクトグラフ）、リツイート、ハッシュタグの「#」記号のみ、句読点、記号、特殊文字、ハイパーリンク、識別子を削除した。**正規化**については、全角・半角・ひらがな表記を統一し、英数字を半角に、カタカナを全角に正規化するとともに、大文字を小文字に変換し、すべての数値を 0 に変換した（Fig. 2）。たとえば、「Natural」の大文字部分は小文字に変換されて「natural」となる。この前処理ステップにより、大文字・小文字の違いにかかわらず類似語が統一的に扱われるようになる。数値のゼロ置換は、数値表現が頻度やバリエーションに富む一方で、自然言語処理（NLP）タスクにおける関連性が限定的である場合が多いために行った。本研究では、熱中症に関連する日本語ツイートの分類において数値は不要とみなした。そのため、すべての数値を 0 に置き換えることで語彙を簡略化した。さらに、日時は日本標準時（JST）に変換した。加えて、2つのデータセットに対してジオコーディングを行い、住所を経度・緯度へ変換した。前処理済みのテキストデータおよび経度・緯度データは収集したツイートデータに追加し、アノテーション用に前処理前のテキストデータも保持した。

<img width="1600" height="702" alt="image" src="https://github.com/user-attachments/assets/ba5fd1e6-7c8e-4100-bf24-e2c057586f74" />

---
**Data preprocessing**

Text preprocessing was performed on the collected tweet data. **Cleaning** methods were applied to remove noise in the tweets. Specifically, @(mentions), URLs, full-width space, new line, pictograph, retweets, only # of hashtags, punctuation, symbols, special characters, hyperlinks, and identifiers were removed. For **normalization**, we unified full-width, half-width, and hiragana notation, normalized alphanumeric characters to half-width and katakana characters to full-width, converted uppercase letters to lowercase letters, and converted all numeric values to 0 (Fig. 2). For instance, the uppercase part of “Natural” is converted to lowercase to become “natural.” This preprocessing step ensures that similar words are uniformly treated, regardless of character case. The substitution of numbers with zeros was performed because numerical expressions often hold limited relevance in NLP tasks despite their variety and frequency of occurrence. Herein, numbers were considered unnecessary for classifying heat stroke–related Japanese tweets. Therefore, we simplified the vocabulary by replacing all numbers with 0. In addition, the date and time were converted to Japan Standard Time. Further, geocoding was performed on two datasets, converting from addresses to longitude and latitude. Preprocessed text data and longitude and latitude data were added to the collected tweet data, and the text data before preprocessing were retained for annotation.

---
