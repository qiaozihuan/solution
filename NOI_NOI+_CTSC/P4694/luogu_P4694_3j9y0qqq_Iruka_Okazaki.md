[problem](https://www.luogu.com.cn/problem/P4694) & [双倍经验](https://www.luogu.com.cn/problem/CF802O) & [三倍经验](https://www.luogu.com.cn/problem/CF802N)

------

这是一个取 $k$ 个物品的问题，然后我们发现它是一个凸函数，所以可以联想到 wqs 二分。

不会 wqs 二分的可以看 [这个](https://www.luogu.com/article/knpufhxe) 文章。

我们来考虑 check 怎么写。

每次我们往堆中加入 $a_i$，然后再考虑怎么配对 $b_i$。

那么有如下两种情况：

1. 和之前最小的 $a_x$ 配对，代价为 $a_x + b_i$。

2. 拆散原本的一对配对，然后再组合，那么代价就是 $(a_x + b_i) - (a_x - b_y) = -b_y + b_i$。

然后拿一个小根堆维护匹配的情况即可。有没有匹配的 $a_i$ 都要 push 进去。
