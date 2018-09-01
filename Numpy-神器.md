这个小本子用来记一下最近做DL时遇到的一些有意思的东西：
# 一、Numpy神器
## 1、numpy.squeeze
它可以把任何一个含有1维的array的那一维给删掉：（1,25,3）->(25,3)
e.g.
> x = np.array([[[0], [1], [2]]])

> x.shape

(1, 3, 1)

>np.squeeze(x).shape

(3,)

> np.squeeze(x, axis=(2,)).shape

(1, 3)

## 2、numpy.reshape
参数设置：np.reshape(a, newshape, order='C').

其中有一个newshape参数，可以选为-1，代表根据前面给出的数据，然后“推断出（infer）”剩下的维度。

刚刚在把一个（209,96,96,3）的数组转船成（209,96*96*3）的array时就用到了这个函数：
> a.reshape(a.shape[0], -1)

## 3、np.dot()
和直观感受不一样，np.dot实际上对于矩阵做的是矩阵乘法（而不是点乘）

## 4、np.sum()
主要是其中的一些系数：
* axis = 0,1,……表示是把哪个维度的数字加起来。

比如一个（3,4）的矩阵，axis = 0，表示把所有行加起来，最后得到的是(4,)维度。

* keepdims = True

可以看到上面那个(4,)维度挺奇怪的，所以用keepdims保证最后得到的是（4,1）维度

## 5、np.linalg.norm
linalg 是 linear + algbra 线性代数的意思，这个模块下都是线性代数相关方法。norm是求范数的工具。

`numpy.linalg.norm(x, ord=None, axis=None, keepdims=False)`

![参数含义](https://pic2.zhimg.com/v2-7ec3ec96e9b3d71e479bb3f5ab3cee25_r.jpg)
具体可参考：[numpy中的范数计算方法](https://zhuanlan.zhihu.com/p/33217726)


