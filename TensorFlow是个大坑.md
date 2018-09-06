## 1、tf.one_hot()
`tf.one_hot(labels, depth, axis)`
* labels是标签；
* depth是总共有多少维
* `axis = 0`表示每一行为一个编码（故而每一列表示一个样本）;`axis = 1`表示每一列为一个编码

## 2、tf.get_variable()
* `W1 = tf.get_variable("W1", shape = [25, 12288], initializer = tf.contrib.layers.xavier_initializer(seed = 1))`
 * 主要是initializer这个地方。初始化为0可以用：`initializer = tf.zeros_initializer()` 
## 3、tf.constant()
## 4、计算logits回归的cost
As seen before, it is very easy to compute the cost using:
```python
tf.reduce_mean(tf.nn.softmax_cross_entropy_with_logits(logits = ..., labels = ...))
```
**Question**: Implement the cost function below. 
- It is important to know that the "`logits`" and "`labels`" inputs of `tf.nn.softmax_cross_entropy_with_logits` are expected to be of shape (number of examples, num_classes). We have thus transposed Z3 and Y for you.
- Besides, `tf.reduce_mean` basically does the summation over the examples.

## 5.用adam算法
```python
optimizer = tf.train.AdamOptimizer(learning_rate = learning_rate).minimize(cost)
cost = tf.reduce_mean(tf.nn.softmax_cross_entropy_with_logits(logits = ..., labels = ...))
with tf.Session() as sess:
    (一堆初始化，略)
    _ , minibatch_cost = sess.run([optimizer, cost], feed_dict={X: minibatch_X, Y:minibatch_Y})
```

