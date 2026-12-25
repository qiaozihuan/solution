很少分讨的做法。

### 题目简述

给定一个长度为 $n$ 的序列 $a$。要求把序列分成恰好 $k$ 段，满足所有段内中位数构成的可重集的中位数最大。$n, k \le 10^6$。

### 初步考虑

经典的中位数问题，考虑二分答案 $mid$。我们需要 check 答案是否 $\ge mid$。考虑设 $b_i = [a_i \ge mid]$，则相当于要满足，所有 $k$ 段划分中，存在至少 $\lceil \frac{k}{2} \rceil$ 满足 $1$ 的数量 $\le$ $0$ 的数量。

首先 $1$ 的数量一定需要足够，即 $\ge \lceil \frac{k}{2} \rceil$。

先考虑 $k$ 为偶数的情况。我们发现可以选择若干个 $1$ 自成一段，这样的话大概是这个样子。

![](https://cdn.luogu.com.cn/upload/image_hosting/yjior7x3.png)

这样一共有 $\frac{k}{2} - 1$ 段满足条件，还差一段。依然考虑这样单个 $1$ 成段构造，我们考虑什么时候满足这种条件，可以发现是这两种。

![](https://cdn.luogu.com.cn/upload/image_hosting/6a5w14tp.png)

一种是两个 $1$ 贴上，另一种是有一个 $1$ 靠边。我们考虑条件能不能更宽松。观察到一个 $1$ 和一个 $0$ 组成的段也是合法的，如下图。

![](https://cdn.luogu.com.cn/upload/image_hosting/cea6zcqf.png)

这样限制就是存在一段靠边或者两个一段贴在一起。本质上这样节省了一段不合法的段。

![](https://cdn.luogu.com.cn/upload/image_hosting/hd77roep.png)

这样我们就完成了 $k$ 为奇数情况的考虑。类似的，$k$ 为偶数需要找到两组一段靠边或者两个一段贴在一起。

这里我们有更简单的实现方法，考虑 dp，每次合法段转移只考虑长度 $\le 2$，不合法段可以任意长度，不限制 $k$。

$$f_i = \max(f_i, f_{i - 1} + 1)\ [b_i = 1]$$
$$f_i = \max(f_i, f_{i - 2} + 1)\ [b_i + b_{i - 1} \ge 1]$$
$$f_i = \max(f_i, \max_{j = 0}^{i - 1} f_j - 1)$$

但是 $k \le 5$ 的情况不满足这一点，所以需要特判。直接 dp，设 $f_{i, j}$ 为到第 $i$ 个位置，选了 $j$ 个段，最多有多少个合法段。复杂度 $O(nk\log n)$ 或 $O(nk^2)$。

算上二分的 $O(\log n)$，总时间复杂度在 $k \le 5$ 时为 $O(nk ^ 2\log n)$，$k > 5$ 时为 $O(n\log n)$。
