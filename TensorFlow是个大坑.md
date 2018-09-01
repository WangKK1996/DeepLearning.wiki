## 1、tf.one_hot()
`tf.one_hot(labels, depth, axis)`
* labels是标签；
* depth是总共有多少维
* `axis = 0`表示每一行为一个编码（故而每一列表示一个样本）;`axis = 1`表示每一列为一个编码

## 2、tf.get_variable()
* `W1 = tf.get_variable("W1", shape = [25, 12288], initializer = tf.contrib.layers.xavier_initializer(seed = 1))`
 * 主要是initializer这个地方。初始化为0可以用：`initializer = tf.zeros_initializer()` 
## 3、tf.constant()


