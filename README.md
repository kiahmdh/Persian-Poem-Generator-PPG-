# Persian-Poem-Generator-PPG-
This repo trains a tiny GPT-style language model on Persian poems, using the Chronological Persian Poetry Dataset.



⸻


The notebook first loads and cleans the Persian poetry dataset automatically, normalizing characters (for example, converting ي to ی and ك to ک) and removing diacritics, tatweel, and unnecessary spaces.
Next, it applies SentencePiece tokenization using a unigram subword model, which helps the GPT learn meaningful word fragments rather than individual characters.

The model itself is a small Transformer (mini-GPT) consisting of token and positional embeddings, multi-head self-attention layers, feed-forward networks, and layer normalization. It uses causal masking so that the model can only attend to previous tokens when predicting the next one.

During training, the model learns to predict the next token in a sequence using the CrossEntropy loss. Optimization is done with AdamW, and the learning rate follows a cosine decay schedule with warmup. The notebook also uses mixed precision (AMP) for faster training and gradient clipping for numerical stability.

Finally, in the generation stage, the trained model produces new Persian verses one token at a time, starting from a short seed phrase (e.g., “به”). It uses a combination of temperature scaling, top-k, and top-p (nucleus) sampling to create smoother, more natural, and diverse poetic lines.


This is the sample output :

به برام آرد
چو چشم از در بسیا شمع است شمع خویش
از بر دل ما هر خاک بر آرد آرد
از که او بران نورد و شد به بر سرم
تا به ساقی را به این که خود بر آرد
ز بی رنگ دل بس سر سرم بیش آرد
به در دو نوش رنگ به به سیله شد
هر از خود چون بر سیل آرد برون
از بس گردد بر دل و دل ساله است
نیازد در دل سیله بر جان است
خود باشد جان آید از می دل
از در به کرد این به گیرد خوان
چون شب تو گل سیله سر بر و جان بیش
که جان را در دل آید را می گردد
ز او گردد از کوه گل آید که نیست
ز آن شود چه کوه بر دیده بیش و جان بیش
ز تا پرده بر جا
