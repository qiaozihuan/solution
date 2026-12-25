[P9128 [USACO23FEB] Fertilizing Pastures G](https://www.luogu.com.cn/problem/P9128)

---

先考虑 $T=0$，因为要优先最小化时间，所以遍历顺序一定是一个 dfs 序。因此第一问的答案为 $2n-2$。第二问考虑 dp，设 $f_u$ 表示在 $0$ 时刻位于点 $u$ 时遍历完整个子树并回到 $u$ 的最少费用。假设我们已经知道 $u$ 的所有子节点的 $f$ 值，我们需要做的就是选择一种遍历的顺序使得费用最少。

考虑**临项交换**：显然对于相邻的两个子结点 $i$ 和 $i+1$，它们是否交换对除了它们以外的任何子结点都没有影响。设 $sz$ 为子树大小，$sum$ 为子树 $a$ 的和，$t$ 为在它们之前遍历所消耗的时间。**则如果不交换，两者的费用和为 $t\times sum_i+f_i+(t+2sz_i)\times sum_{i+1}+f_{i+1}$；如果交换，费用和为 $t\times sum_{i+1}+f_{i+1}+(t+2sz_{i+1})\times sum_i+f_i$**。如果不交换更优，也就是前者小于后者，通过不等式的变形可得：$\frac{sz_i}{sum_i} <\frac{sz_{i+1}}{sum_{i+1}}$，根据此排序即可。然后计算 $f_u$ 直接顺序遍历维护当前经过的时间即可。

---

当 $T=1$ 时，我们可以舍弃一条从任意节点到根的路径不走，显然停在最深的叶子上最优。设 $dep$ 为结点到根经过的边的数量，则第一问答案为 $2n-2-\max_i dep_i$。类似地，我们设 $g_u$ 表示在 $0$ 时刻位于点 $u$ 时遍历完整个子树并停在的整个树一个最深的叶子上的最少费用（如果子树内没有叶子是整个树最深的叶子，则为正无穷）。

我们依旧需要决定一个顺序，与之前不同的是，**我们需要选择一个包含子树内最深叶子的子结点 $v$ 放到最后遍历**。考虑在 $f_u$ 中去掉 $v$ 的贡献然后在最后加入 $v$ 的贡献，即可 $O(1)$ 计算。

---

:::success[代码]
```cpp line-numbers
const int N=2e5+5;
int n,T,sz[N],dep[N],mxdep[N],mxd;
ll a[N],sum[N],f[N],g[N],suf[N];
vector<int> e[N];
void dfs1(int u){
    sz[u]=1; sum[u]=a[u];
    for(int v:e[u]){
        mxdep[v]=dep[v]=dep[u]+1,mxd=max(mxd,dep[v]);
        dfs1(v);
        sz[u]+=sz[v],sum[u]+=sum[v],mxdep[u]=max(mxdep[u],mxdep[v]);
    }
}
void dfs2(int u){
    sort(e[u].begin(),e[u].end(),[](int a,int b){return sz[a]*sum[b]<sz[b]*sum[a];});
    ll t=1;
    vector<ll> va;
    FOR(i,0,e[u].size()-1){
        int v=e[u][i];
        dfs2(v);
        va.psbk(t*sum[v]+f[v]);
        f[u]+=t*sum[v]+f[v];
        t+=2*sz[v];
    }
    suf[e[u].size()]=0;
    REV(i,e[u].size()-1,0) suf[i]=suf[i+1]+sum[e[u][i]];
    g[u]=(dep[u]==mxd?0:LLONG_MAX);
    FOR(i,0,e[u].size()-1){
        int v=e[u][i];
        if(mxdep[v]!=mxd) continue;
        ll val=(ll)(f[u]-2ll*sz[v]*suf[i+1]-va[i]+(t-2ll*sz[v])*sum[v]+g[v]);
        g[u]=min(g[u],val);
    }
}
int main(){
    CLOSE_TIE
    cin>>n>>T;
    FOR(i,2,n){
        int f; cin>>f>>a[i];
        e[f].psbk(i);
    }
    dfs1(1); dfs2(1);
    if(!T) cout<<2*n-2<<' '<<f[1]<<endl;
    else cout<<2*n-2-mxd<<' '<<g[1]<<endl;
    return 0;
}
```
:::

（缺省源太丑就删了 qwq）
