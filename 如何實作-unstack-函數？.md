### 什麽是 unstack
就是把一個多維度陣列，沿著某個軸(維度)，進行 group by 分割陣列

比如：
```python
import numpy

a = numpy.array([
        [[111,112],[121,122]], 
        [[211,212],[221,222]],
        [[311,312],[321,322]],
    ])
print(a)
```
```
[[[111 112]
  [121 122]]

 [[211 212]
  [221 222]]

 [[311 312]
  [321 322]]]
```
<br>
<br>
<br>


### 為什麽需要 unstack？
假設有一個句子，需要將句子轉成序列供 ML 分析：
```python
# 原始序列，其中
# '^' 表示序列開始(BOS, Begin Of Sentence)
# '$' 表示序列結束(EOS, End Of Sentence)
^How To Write a Hello World Program in Python$
```

將序列轉成 ID：
```python
# UNK 未知詞定義為 0, BOS = 1, EOS = 2, python 是未知詞
# ^How To Write a Hello World Program in Python$
token[0] = <BOS> = 1
token[1] = "how" = 3
token[2] = "to" = 4
token[3] = "write" = 5
token[4] = "a" = 6
token[5] = "hello" = 7
token[6] = "world" = 8
token[7] = "program" = 9
token[8] = "in" = 10
token[9] = "python" = 0
token[10] = <EOS> = 2

# 將序列轉成 ID 後，得到
[1, 3, 4, 5, 6, 7, 8, 9, 10, 0, 2]
```

但如果想要再繫結 **「詞向量(word imbedding)」** (假設有 100 個維度)，期望得到：
```python
# 陣列大小：(句子長度+2)x100
[[ID=1的詞向量], [ID=3的詞向量], [ID=4的詞向量], ..., [ID=2的詞向量]]

#也就是
# 陣列大小：(句子長度+2)x100
[[<BOS>的詞向量], ["how" 的詞向量], ["to" 的詞向量], ..., [<EOS>的詞向量]]
```

那該如何把 ```[1, 3, 4, 5, 6, 7, 8, 9, 10, 0, 2]``` 轉成 ```[[<BOS>的詞向量], ["how" 的詞向量], ..., [<EOS>的詞向量]]```?
<br>
<br>
<br>

### tensor 的 unstack 操作概念
```python
# 先透過 tf.nn.embedding_lookup(embedding_matrix, word_id_list) 連接
with tf.Session(config=config) as sess:
    word_id_list = tf.constant([1, 3, 4, 5, 6, 7, 8, 9, 10, 0, 2])
    embedding_matrix = tf.constant([
        [0,0,0,0,0],
        [1,1,1,1,1],
        [2,2,2,2,2],
        [3,3,3,3,3],
        [4,4,4,4,4],
        [5,5,5,5,5],
        [6,6,6,6,6],
        [7,7,7,7,7],
        [8,8,8,8,8],
        [9,9,9,9,9],
        [10,10,10,10,10]
    ])
    emb_word_list = tf.nn.embedding_lookup(embedding_matrix, word_id_list)
    print(emb_word_list)
    print(emb_word_list.eval())
    
    # 將 shape=(11,5) 的 tensor，拆成 11 個 shape=(5) 的 tensor 之清單
    rnn_input = tf.unstack(emb_word_list, axis=0)
    print(rnn_input)
```


```
with tf.Session(config=config) as sess:
    word_id_list = tf.constant([1, 3, 4, 5, 6, 7, 8, 9, 10, 0, 2])
    embedding_matrix = tf.constant([
        [0,0,0,0,0],
        [1,1,1,1,1],
        [2,2,2,2,2],
        [3,3,3,3,3],
        [4,4,4,4,4],
        [5,5,5,5,5],
        [6,6,6,6,6],
        [7,7,7,7,7],
        [8,8,8,8,8],
        [9,9,9,9,9],
        [10,10,10,10,10]
    ])
    emb_word_list = tf.nn.embedding_lookup(embedding_matrix, word_id_list)
    print(emb_word_list)
    print(emb_word_list.eval())
    
    # 將 shape=(11,5) 的 tensor，拆成 11 個 shape=(5) 的 tensor 之清單
    rnn_input = tf.unstack(emb_word_list, axis=0)
    print(rnn_input)
```
