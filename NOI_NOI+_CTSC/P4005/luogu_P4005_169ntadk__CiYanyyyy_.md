## Main Meaning

有 $n$ 个点，每个点有编号，编号相同的两个点可以相连接，问最小的交点个数。

## Solution

观察到 $n \le 44$，可以想到 dfs。

先保存同编号的两个站点位置，最好分先后，若是这个编号的站点只有一个，那么可以直接忽略。

那么这些站点的连线方式有这些：

![](https://cdn.luogu.com.cn/upload/image_hosting/z69ihdtl.png?x-oss-process=image/resize,m_lfit,w_550)
![](https://cdn.luogu.com.cn/upload/image_hosting/k1lyvvax.png?x-oss-process=image/resize,m_lfit,w_550)
![](https://cdn.luogu.com.cn/upload/image_hosting/e6uk151e.png?x-oss-process=image/resize,m_lfit,w_550)
![](https://cdn.luogu.com.cn/upload/image_hosting/09icso3d.png?x-oss-process=image/resize,m_lfit,w_550)
![](https://cdn.luogu.com.cn/upload/image_hosting/cj2yba5o.png?x-oss-process=image/resize,m_lfit,w_550)
![](https://cdn.luogu.com.cn/upload/image_hosting/ag1plaby.png?x-oss-process=image/resize,m_lfit,w_550)
![](https://cdn.luogu.com.cn/upload/image_hosting/k9ods4nx.png?x-oss-process=image/resize,m_lfit,w_550)
![](https://cdn.luogu.com.cn/upload/image_hosting/qbxxpozk.png?x-oss-process=image/resize,m_lfit,w_550)

dfs 时间复杂度为 $O(8 ^ \frac{n}{2})$，明显不能通过此题。

但是很明显，我们可以图1和图2情况忽略（因为有一段包含了整个线段，明显不是最优）。

同时，还有图3图4与图7图8效果是相同的，忽略其中的两个。

这样，从原来的8种变为4种，时间复杂度为 $O(4 ^ \frac{n}{2})$，仍不能通过。

那怎么办？我们可以用树状数组维护区间的线段个数，选择时判断选择哪一种进行。分为两种，我将剩下四种将图4图5分为一组，图3图6分为一组，分别取最优，每一组各跑一次 dfs。

时间复杂度为 $O((2 \log n) ^ \frac{n}{2})$，不能通过，但是加上一个最优性剪枝即可通过。

[Code](https://www.luogu.com.cn/paste/sciqta9t)
