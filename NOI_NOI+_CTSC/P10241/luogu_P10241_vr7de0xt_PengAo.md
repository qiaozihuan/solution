upd on 2025.1.12：修复了若干笔误。

---

看到题解区都用了线段树合并、点分治之类，于是 STL 选手前来水一篇题解。

> 给定一棵点带权的树，求所有链上的最长上升子序列。

考虑树形 DP。令 $f_{u,i}$ 表示从以 $u$ 为根的子树内任一点到 $u$ 的路径上的、（LIS 上）最后一个点点权为 $i$ 的最大 LIS 长度；相应的，令 $g_{u,i}$ 表示从 $u$ 到以 $u$ 为根的子树内任一点的路径上的、（LIS 上）第一个点点权为 $i$ 的最大 LIS 长度。在每个节点处用类似点分治的方法统计以该节点为 LCA 的所有链上的答案，并以此更新全局的答案。直接实现是 $\mathcal{O}(nV)$ 的。

上面的做法有两个地方需要优化：统计当前节点上的答案，以及合并两个 DP 数组。统计时我们可以在大小较小的 DP 数组一侧枚举，每次求出另一侧的前缀 / 后缀最大值，可以直接使用 $\texttt{std::map}$ 维护；合并两个 $\texttt{std::map}$ 时直接启发式合并即可。时间复杂度 $\mathcal{O}(n \log^2 n)$，空间复杂度可以做到 $\mathcal{O}(n)$。

最后讲一讲上文中“用 $\texttt{std::map}$ 维护前缀 / 后缀最大值”的 trick 的细节（下文中以维护前缀最大值为例）。我们将下标看作横坐标，值看作纵坐标，在 $\texttt{std::map}$ 中装一个值随下标严格单调递增的点集。插入 $(x,y)$ 时如果其在容器中的前驱点 $(x_0,y_0)$ 满足 $x_0 \le x, y_0 \ge y$ 则取消插入（此时点 $(x,y)$ 不会使答案更优）；否则在插入后不断检查 $(x,y)$ 的后继 $(x_0,y_0)$，满足 $x_0 > x, y_0 \le y$ 时删去 $(x_0,y_0)$（此时 $(x_0,y_0)$ 不会使答案更优）。查询 $x$ 以内的前缀最大值时，找到容器中最后一个满足 $x_0 \le x$ 的点 $(x_0,y_0)$，直接返回 $y_0$ 即可。正确性证明不难；同时每个点至多加入一次、删除一次，故时间复杂度是均摊单次 $\mathcal{O}(\log \text{容器大小})$ 的。代码大概长这样：

```cpp
inline void padd(map<int,int> &s,int x,int k){
    auto p=s.upper_bound(x);
    if(p!=s.begin() && prev(p)->second>=k)
        return; // 如果 (x,k) 无贡献则取消插入
    s[x]=k;p=s.find(x);
    while(next(p)!=s.end() && next(p)->second<=k)
        s.erase(next(p)); // 如果后继无贡献则将其删去
}

inline int pre(const map<int,int> &s,int x){
    auto p=s.upper_bound(x);
    return p==s.begin()?0:prev(p)->second; // 返回不严格前驱，不存在则返回 0
}
```

> 由于使用了 STL，请注意特判各种边界情况以防止 RE。

由于随机数据下 $\texttt{std::map}$ 中往往没有多少元素，加上吸氧后 STL 的小常数，上述做法跑得仍然很快。[提交记录](https://www.luogu.com.cn/record/186900700)
