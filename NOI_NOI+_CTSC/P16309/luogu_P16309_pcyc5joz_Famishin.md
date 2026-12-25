## 题目大意
给定 $n$ 个点的树，问有多少种方式使得删除这棵树的一些边后，剩下的每个连通块的大小为 $k$ 或 $k+1$。

## 思路

树上求方案数，考虑树形 DP。设计状态 $f_{u,s}$ 表示在以 $u$ 为根的子树中，已经处理好所有子树内的分割，当前包含节点 $u$ 且还未被切出去的那个连通块的大小恰好为 $s$ 的方案数（$1\le s \le k+1$）。

边界条件：$f_{u,1}=1$。即只考虑 $u$ 节点本身作为一个大小为 $1$ 的连通块，方案数为 $1$。

现在考虑转移，遍历 $u$ 的每个子节点 $v$，假设我们已经求出了所有的 $f_{v,*}$，若枚举到 $u$ 当前所在连通块的大小 $s_u$，方案数 $w_u$，$v$ 所在连通块的大小 $s_v$，方案数 $w_v$，则我们有以下转移：

- 保留边 $(u,v)$，那么 $v$ 所在的连通块会并入 $u$ 所在的连通块，大小变为 $s_u+s_v$，即 $f_{u,s_u+s_v}\gets w_u\times w_v$。当 $s_u+s_v\le k+1$ 的时候可以转移（新的大小也要小于等于 $k+1$）。
- 删除边 $(u,v)$，那么 $v$ 所在的连通块会变成一个独立的连通块，即 $f_{u,s_u}\gets w_u\times w_v$。当 $s_v=k$ 或 $s_v=k+1$ 的时候可以转移。

这部分的代码实现有一些细节，下面是需要注意的地方：

1. 需要利用哈希表存储每个 $f_{u,*}$，因为 $f_{u,s}$ 中 $s$ 能取到 $10^5$，我们开不下 $10^5\times 10^5$ 的数组。
2. 在将 $f_u$ 和 $f_v$ 合并后，需要删除 $f_v$，这样才能保证空间复杂度正确。注意，删除 $f_v$ 在写代码时请写成 `f[v]={}` 或 `Map_t emp; f[v].swap(emp)`，不要写 `f[v].clear()`，因为 `clear()` 不会释放空间。
3. 此题略微卡时间和空间常数，非常不建议 `#define int long long`，同时建议使用 `gp_hash_table` 代替 `unordered_map`，以及使用 `unsigned long long` 代替 `long long` 进行取模。

更多细节请看代码：
```cpp
using MP=__gnu_pbds::gp_hash_table<int,int>; const int P=998244353;
void dfs(int u,int p){
 f[u][1]=1; // 初始化。
 for(int v:g[u]) if(v!=p){
  dfs(v,u); MP g; // 需要另一个临时哈希表存储合并结果，否则会破坏原数据
  for(auto[su,wu]:f[u]) for(auto[sv,wv]:f[v]){
   if(su+sv<=k+1) g[su+sv]=(g[su+sv]+1llu*wu*wv)%P;
   if(sv==k||sv==k+1) g[su]=(g[su]+1llu*wu*wv)%P;
  }
  f[u]=g; // 在全部转移完成后再拷贝进去。
  f[v]={}; // 删除 f[v]。注意，不要写成 f[v].clear()，因为 clear() 不会释放空间。
 }
}
```

## 时间复杂度

~~赛时感觉时间复杂度显然为 $O(n\sqrt n)$，没想到这并不显然~~。

这个做法看起来是 $O(n^2)$ 的，但并实际上为 $O(n\sqrt n)$，时间复杂度的瓶颈在于分别枚举 $u,v$ 所在的连通块大小并进行合并，我们分析这部分的时间复杂度。

- 当 $k\le \sqrt n$ 时，由于 $f_u$ 的状态数量上限为 $O(k)$，根据树形背包的结论，能得出时间复杂度为 $O(n\times k)$，即上限为 $O(n\sqrt n)$；
- 当 $k\gt \sqrt n$ 时，由于我们只存储有意义的 $s$（即满足 $f_{u,s}\neq 0$ 的 $s$），而 $s$ 等于当前子树大小 $sz_u$ 减去以 $u$ 为根的子树中已经切分出去的若干个大小为 $k$ 或 $k+1$ 的连通块的总和，因为切分出去的数量最多为 $\lfloor\frac{sz_u}{k}\rfloor$，所以 $s$ 的取值只能在 $O(\frac{sz_u}{k})$ 种不同的余数中选取。因为$f_u$ 的状态数和 $s$ 的取值数量相等，所以 $f_u$ 的状态数量也不会超过 $O(\frac{sz_u}{k})$，即不会超过 $O(\sqrt n)$，因此，根据树形背包的结论，能得出时间复杂度上限为 $O(n\sqrt n)$。

普通树形背包和带 $k$ 限制的树形背包的时间复杂度证明可以看 [这个博客](https://www.cnblogs.com/lnzwz/p/11519977.html)。

## 赛时代码

笑点解析：赛时代码写的是 `f[v].clear()`，但由于这份代码空间常数比较小导致空间仅达到 372 MB 而没有 MLE（正确写法仅为 70 MB 左右）。

```cpp
#import<ext/pb_ds/assoc_container.hpp>
#import<iostream>
#define F(a,b,c) for(I a=b,a##E=c;a<=a##E;++a)
using namespace std; using I=int; using MP=__gnu_pbds::gp_hash_table<I,I>; const I N=1e5+4,P=998244353;
basic_string<I>g[N]; MP f[N]; I n,k;
void D(I u,I p){
 f[u][1]=1;
 for(I v:g[u]) if(v^p){
  D(v,u); MP g;
  for(auto[su,wu]:f[u]) for(auto[sv,wv]:f[v])
   su+sv<=k+1&&(g[su+sv]=(g[su+sv]+1llu*wu*wv)%P),sv>=k&&(g[su]=(g[su]+1llu*wu*wv)%P);
  //f[u].swap(g),f[v].clear(); （赛时写法）
  f[u]=g,f[v]={};
 }
}
main(){
 ios::sync_with_stdio(0),cin.tie(0),cout.tie(0); I T,u,v; for(cin>>T;T--;){
  cin>>n>>k; F(i,2,n) cin>>u>>v,g[u]+=v,g[v]+=u;
  D(1,0),cout<<(f[1][k]+f[1][k+1])%P<<'\n'; F(i,1,n) g[i]={},f[i].clear();
 }
}
```

如果发现题解有错误请私信作者。
