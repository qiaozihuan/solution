没去 APIO，做本题时好像发现了 sub3 的新做法？遂写此题解。

我不会 sub4，写不了完整题解，所以这里只有 sub 3。

> $N=40,W=10^9,K=30$

**以下不区分 $O(K)$ 和 $O(\log W)$。**

很容易想到给他 $2^0,2^1,\dots,2^{29}$，考虑加入新元素后会变成什么样。

设新元素 $d$ 满足 $2^{k_0}\le d<2^{k_0+1}$，那么新序列是：

$$2^0,2^1,\dots,2^{k_0},d,2^{k_0+1},\dots,2^{29}$$

考虑怎么找 $k_0$。对每个 $k\ge0$，$k\le k_0$ 的充要条件是：

$$a_0+a_1+\dots+a_{k-1}<a_k$$

:::info[证明]

必要性是因为 $2^0+2^1+\dots+2^{k-1}<2^k$。

充分性是因为 $1\le d<2^{k_0+1}$，$k=k_0+1$ 时：

$$2^0+2^1+\dots+2^{k_0}=2^{k_0+1}-1\ge d$$

$k\ge k_0+2$ 时：

$$
\begin{aligned}
&a_0+a_1+\dots+a_{k-1}\\
=\ &2^0+2^1+\dots+2^{k_0}+d+2^{k_0+1}+\dots+2^{k-2}\\
 &2^{k-1}-1+d\\
\ge\ &2^{k-1}\\
=\ &a_k
\end{aligned}
$$

:::

因此可以二分，次数为 $O(\log K)$。

确定 $k_0$ 后，对二进制第 $k_0-1,k_0-2,\dots,0$ 位依次判断即可，次数为 $O(K)$。

总次数 $O(K+\log K)$，目标次数 $O(K)$。

这个次数很熟悉啊，令我们想到了 [perm](https://www.luogu.com.cn/problem/P15652)。

所以我们发现，第二部分的 $O(K)$ 是 $k_0$ 次，可以直接从大到小枚举 $k_0$，总次数到 $O(K)$。稍微精细实现即可再减少 $O(1)$ 次询问。

:::success[Code]
```cpp
vector<int> bake_cakes(int N, int W, int K)
{
    assert(K == 30);
    return {1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096, 8192, 16384, 32768, 65536,
        131072, 262144, 524288, 1048576, 2097152, 4194304, 8388608, 16777216, 33554432, 67108864, 134217728,
        268435456, 536870912};
}
int find_tastiness(int m, int W, int K)
{
    assert(K == 30);
    vector<int> S;
    for (int i = 0; i <= 29; ++i) S.push_back(i);
    int pos = 0;
    for (int i = 29; i >= 0; --i)
        if (!pos)
        {
            S.pop_back();
            if (!i || compare_tastiness(S, {i}) == -1)
            {
                pos = i + 1;
                S.clear();
                S.push_back(i);
            }
        }
        else
        {
            S.push_back(i);
            if (compare_tastiness(S, {pos}) == 1) S.pop_back();
        }
    int ans = 0;
    for (auto x : S) ans |= (1 << x);
    return ans;
}
```
:::
