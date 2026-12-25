:::::info[Hint 1]
传送次数至多为 $K$ 次也太难做了。你能将该条件进行转化吗？
::::success[Answer]
传送次数**至多**为 $K$，相当于我们能够选出**至多** $K$ 个不交区间 $[S_i,T_i)$。这等价于我们能够在整点处放置 $K$ 个点，使得每个区间 $[S_i,T_i)$ 都至少包含一个点。考虑证明：

必要性：仅考虑选出的 $K$ 个不交区间，显然必须在每个区间内放置一个点才能满足条件。

充分性：每次选出一个未包含任何点的区间 $[S_i,T_i)$，满足 $T_i$ 在所有未包含任何点的区间中最小，在 $T_i-1$ 处放置一个点。不难发现，每次选出的区间不交，那么放置的点数就会 $\le K$。

那么我们不妨直接去放置点，也即我们能够放置至多 $K$ 个点，剩余的没有包含任何我们放置的点的传送设备就是我们必须摧毁的那些。
::::
:::::

:::::info[Hint 2]
基于 Hint 1，你能否提出一个 $O(N^3) \sim O(N^2)$ 的做法了？
::::success[Answer]
考虑 dp。设 $f_{i,j}$ 表示考虑完数轴上前 $i$ 个点，已经放置 $j$ 个点的最小摧毁代价。转移枚举上一个放置的点 $k$，计算 $W(l,r)$ 代表完全被 $[l,r]$ 包含的传送设备的摧毁代价之和，直接转移即可。
::::
:::::

::::::info[Hint 3]
这个 dp 似乎不太好优化。转移方程有什么性质吗？
:::::success[Answer]
观察代价函数 $W(l,r)$，该函数满足四边形不等式。通过这个性质我们可以得出该 dp 具有凸性，使用 wqs 二分可以消除第二维状态。此时 dp 变为 $f_{i}=w + \min\limits_{j=0}^{i-1} f_j + W(j+1,i)$，$w$ 为 wqs 二分中每选一个点产生的附加代价。
:::::
::::::

:::::info[Hint 4]
暴力 dp 复杂度是 $O(N^2 \log V)$。如何优化？
::::success[Answer]
将区间挂在右端点上，扫到一个 $i$ 就加入所有 $T_j=i$ 的区间，即可转为区间加、区间查询最小值问题。线段树维护即可，复杂度 $O(N \log N \log V)$。
::::
:::::

::::warning[注意事项]
注意函数上点可能共线，因此我们需要在最小化代价的同时最小化点数来解决这个问题。

如果你被卡常了，根据奶龙神最高指示，本题不需要开 `__int128`。我赛时开了，荣获 $79$ 分。
::::

::::warning[Hint 3 中凸性的证明]
观察转移式。该转移等价于在 $x \to y$，边权为 $W(x+1,y)$ 的 DAG 上做最短路。现在我们需证明，在该 DAG 上，函数 $f(k)$ 表示恰好经过 $k$ 条边的从 $0$ 到达 $N$ 的最短路，是一个下凸函数。

即：对于 $x \ge 2$，有 $f(x-1)+f(x+1) \ge 2f(x)$。

根据[这个题](https://www.luogu.com.cn/problem/CF321E)的结论，函数 $W$ 满足四边形不等式。现在，我们考虑 $f(x-1)$ 和 $f(x+1)$ 中取到答案的两条路径，设为 $p_0 \sim p_{x-1}$ 和 $q_0 \sim q_{x+1}$（$p_0=q_0=0，p_{x-1}=q_{x+1}=N$）。

注意到 $p,q$ 单调递增，且由于 $q$ 长度严格大于 $p$，因此必定存在一个最小的下标 $pos$，使得 $p_{pos} \ge q_{pos+1}$。

证明：考虑反证。假设对于所有 $1 \le i < x$ 均有 $p_i < q_{i+1}$，那么有 $p_{x-1} < q_x$。我们又有 $q_x < q_{x+1}=N$，且 $p_{x-1} < N$，所以 $N < q_{x+1} = N$，矛盾。

又因为 $p_0=0 < q_1$，因此 $pos > 0$。$pos$ 又是最小的满足该条件的下标，所以 $p_{pos-1} < q_{pos}$。

综合上述不等式，我们得到 $p_{pos-1} < q_{pos} < q_{pos+1} \le p_{pos+1}$。

由于 $W$ 满足四边形不等式，因此我们将上述值代入即能得到 $W(p_{pos-1},q_{pos+1})+W(q_{pos},p_{pos+1}) \le W(p_{pos-1},p_{pos+1})+W(q_{pos},q_{pos+1})$。

于是，我们构造两条新的路径 $p'=p_0 \to p_1 \to \dots \to p_{pos-1} \to q_{pos+1} \to \dots \to q_{x+1}$，$q'=q_0 \to q_1 \to \dots \to q_{pos} \to p_{pos+1} \to \dots \to p_{x-1}$。根据上述不等式，$p'$ 与 $q'$ 的的代价之和要小于等于 $p$ 与 $q$ 的代价之和。观察到 $p'$ 与 $q'$ 经过边数均为 $x$，因此 $p'$ 与 $q'$ 的代价之和要大于等于 $2f(x)$。故 $f(x-1)+f(x+1) \ge 2f(x)$。

至此我们成功证明了凸性。
::::

::::success[code]
```cpp
int n,m,k,all,res;
pii f[maxn];
vector<pii> vec[maxn];
pii chk(int x){
    for(int i=0;i<=n;i++) f[i]={inf,0};
    f[0]={0,0},sgt.build(1,0,n),sgt.cov(1,0,{0,0});
    for(int i=1;i<=n;i++){
        for(pii p:vec[i]) sgt.upd(1,0,p.fi-1,p.sc);
        f[i]=sgt.query(1,0,i-1);
        if(i<n) f[i].fi+=x,f[i].sc++;
        sgt.cov(1,i,f[i]);
    }
    // cerr<<x<<" "<<f[n].fi<<" "<<f[n].sc<<endl;
    return f[n];
}
void solve(){
    n=read<int>(),m=read<int>(),k=read<int>();
    for(int i=1,l,r,w;i<=m;i++) l=read<int>(),r=read<int>(),w=read<int>(),all+=w,vec[r].pb({l,w});
    int l=0,r=all,mid=0;
    pii p;
    while(l<=r) mid=(l+r)>>1,p=chk(mid),(p.sc<=k?res=p.fi-mid*k,r=mid-1:l=mid+1);
    print(max(res,0ll));
}
```
::::
