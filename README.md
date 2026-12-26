# chat_app

1. UI is cloned from :https://github.com/swkhan-dev/ChatApp_FlutterFirebase
   Thanks to him for sharing the code.

2. For hate speech detection, multilingual BERT (`bert-base-multilingual-uncased`) is used.

   - We fine-tuned the model on Roman Urdu using [this Kaggle dataset](https://www.kaggle.com/datasets/drkhurramshahzad/hate-speech-roman-urdu).
   - We quantized the model to INT8 to reduce its size.
   - We also built AES encryption for the model file, to make it harder to reverse engineer. The current version loads the plain model from `assets/model.tflite`.
   - Model size, calculated from [`assets/tokenizer/config.json`](assets/tokenizer/config.json) (167.4 million parameters):

     | Weights | Bytes per parameter | Size |
     | --- | --- | --- |
     | Fine-tuned, 32-bit float | 4 | about 669 MB |
     | Quantized, INT8 | 1 | about 167 MB (75% smaller) |

     These are calculated weight sizes, not measured file sizes. The model file is not in this repository, and an exported `.tflite` file can differ a little.
   - The tokenizer vocabulary (105,879 entries) adds about 0.9 MB.

3. Tokenization

   The phone has to split text exactly as the Hugging Face tokenizer did during fine-tuning. We considered three options:

   1. a native C++ plugin
   2. a WordPiece tokenizer written in Dart
   3. the Python tokenizer, run through embedded Python

   We went with Dart. The code is in [`lib/utils/tokenizer.dart`](lib/utils/tokenizer.dart).

   Our first version used MobileBERT, so some names in the code still say `MobileBert`. The vocabulary and configuration are those of multilingual BERT.
