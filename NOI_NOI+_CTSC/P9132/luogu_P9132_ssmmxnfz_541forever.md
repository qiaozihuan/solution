思路同 [CF1039D](https://codeforces.com/problemset/problem/1039/D)。考虑根号分治。设阈值为 $K$，小于 $K$ 的部分直接暴力做，若值大于 $K$，可以发现我们取的电视个数不会超过 $n \over K$。同时随着 $K$ 的变大，选的电视个数会逐渐变少，从大往小枚举电视个数 $i$，二分选 $i$ 个电视所对应的 $k$ 的区间。将 $K$ 取到 $\sqrt{n \log n}$，时间复杂度为 $O(n \sqrt{n \log n})$，但事实上 $K$ 取到 $500$ 在本题的表现较优，但要想通过本题，还需要一些卡常技巧，如将整棵树拍成一个 dfs 序并使用链式前向星存图。

[Code](https://www.luogu.com.cn/paste/agg85qq5)。
