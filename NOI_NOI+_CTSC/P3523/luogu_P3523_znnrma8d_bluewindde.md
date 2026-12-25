一个不要脑子的暴力做法。

---

二分答案 $k$，表示从点燃导火索到所有炸药爆炸至多用时为 $k$。

贪心地检查答案，按深度从大到小地顺序考虑每个炸药 $u$：

- 若 $u$ 已经被标记为能够在 $k$ 的时间内被点燃，忽略；
- 否则找到 $u$ 的树上 $k$ 级祖先 $v$（如果它的深度小于 $k$ 则规定 $v$ 为根节点），将点 $v$ 的 $k$ 级邻域内的所有炸药标记为能够在 $k$ 的时间内被点燃。

贪心正确性较为显然，因为贪心到 $u$ 时所有深度大于它的炸药都已经被标记过，$v$ 的深度尽可能小可以标记更多的节点。

至多有 $\frac n k$ 个不同的 $v$，因此可以参考 [洒水器](https://www.luogu.com.cn/problem/P9527) 一题的方法结合 set $O(k \log n)$ 地标记 $k$ 级邻域。注意到由于该优秀性质，所有用到的操作都可以暴力完成。总时间复杂度 $O(n \log^2 n)$，可以通过。

> **关于 $v$ 的数量**
>
> 如果 $u$ 的深度小于 $k$，此时 $v$ 为根节点，标记其 $k$ 级邻域后整棵树都被标记，因此这种情况至多出现一次，且出现后贪心立即结束。
>
> 排除上述情况，此时 $u$ 的深度大于 $k$。由于贪心从深到浅，因此 $v$ 的子树内未被标记的节点都会被标记，也就不会考虑到 $u' \ne u$，所以 $u$ 到 $v$ 的路径两两无交，从而说明不同的 $v$ 不超过 $\frac n k$ 个。

> **关于常数问题**
>
> set 的 insert 操作很慢，以下代码将 set 提前建好，只进行 $n$ 次 insert 操作以减小常数。

```cpp
#include<iostream>
#include<vector>
#include<set>

using namespace std;

int n,m;
int a[300005];
vector<int>vec[300005];

int f[300005];
int dep[300005];
int dfn[300005],dfn_clock;
int nfd[300005];
int low[300005];
set<int>to[300005],bak[300005];
static inline void dfs(int u,int fa){
    f[u]=fa;
    dep[u]=dep[fa]+1;
    dfn[u]=++dfn_clock;
    nfd[dfn_clock]=u;
    if(a[u])
        bak[dep[u]].insert(dfn_clock);
    for(auto v:vec[u])
        if(v!=fa)
            dfs(v,u);
    low[u]=dfn_clock;
}
static inline int jump(int x,int k){
    while(x>1&&k--)
        x=f[x];
    return x;
}
static inline void _remove(int x,int k){
    k+=dep[x];
    auto it=to[k].lower_bound(dfn[x]);
    auto ed=to[k].upper_bound(low[x]);
    while(it!=ed)
        it=to[k].erase(it);
}
static inline void remove(int x,int k){
    while(~k){
        _remove(x,k);
        if(k)
            _remove(x,k-1);
        x=f[x],--k;
    }
}

static inline bool check(int k){
    for(int i=1;i<=n;++i)
        to[i]=bak[i];
    int ret=0;
    for(int i=n;i;--i)
        while(!to[i].empty()){
            remove(jump(nfd[*to[i].begin()],k),k);
            ++ret;
        }
    return ret<=m;
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    int s=0;
    for(int i=1;i<=n;++i){
        cin>>a[i];
        s+=a[i];
    }
    if(s<=m){
        cout<<0<<endl;
        return 0;
    }
    for(int i=1;i<n;++i){
        int u,v;
        cin>>u>>v;
        vec[u].push_back(v);
        vec[v].push_back(u);
    }
    dfs(1,1);
    int l=1;
    int r=n;
    int ret=-1;
    while(l<=r){
        int mid=(l+r)>>1;
        if(check(mid)){
            ret=mid;
            r=mid-1;
        }else
            l=mid+1;
    }
    cout<<ret<<endl;
    return 0;
}
```
