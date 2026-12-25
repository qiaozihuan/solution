这题和省选联考 2024 Day2 T1 有点像啊。

考场上没写出来那题。

---

方便起见，先把树根设置为 $t$。

因为老鼠不会通过脏的走廊，所以它一定会在走了一定步数后被困在某个叶子节点 $x$。

那么管理者可以趁老鼠被困在 $x$ 时堵住 $x \rightarrow t$ 路径上所有点延伸出来的**其他**边，接着擦除 $x \rightarrow t$ 路径上所有脏的走廊，从而老鼠被迫前往 $t$。

可以发现，如果老鼠往当前点的子树里走而非往当前点的父亲走，我们就可以预见老鼠会在这个子树包含的叶子结点之一停下。

那么现在管理者要做的就是干预老鼠困住自己的这个过程，从而使得老鼠走向对管理者有利的点。

而老鼠也会选择对自己有利的点，所以它可能会先不断往父亲跳，然后往子树里跳，最终被困住。

看到处理子树信息就可以想 DP 了。

设 $dp_i$ 表示老鼠从 $i$ 往 $i$ 的子树走到达某个叶子再被迫回到 $i$ 的最小代价。

令 $son_i$ 表示 $i$ 的儿子个数，$s_{i,j}$ 表示 $i$ 的第 $j$ 个儿子。

假设我们知道了所有 $dp_{s_{i,j}}$，那么肯定可以在老鼠来到 $i$ 的时候封掉 $dp$ 值最大的 $s_{i,j_1}$，老鼠就会贪心地前往 $dp$ 值第二大的 $s_{i,j_2}$。

因为把老鼠逼进 $s_{i,j_2}$ 之后，我们还要让老鼠重新回到 $i$，并且要禁止它再次进入 $i$ 的子树，所以最终的形态就是 ban 掉除了 $dp$ 次大的 $s_{i,j_2}$ 以外的所有点，所以除了不让老鼠进入最优的节点之外，ban 掉儿子的顺序并没有任何影响，反正总共 ban 掉了 $son_i-1$ 个儿子。

另外，从 $s_{i,j_2}$ 回到 $i$ 还要擦除 $i \rightarrow s_{i,j_2}$ 这条脏的走廊，所以答案还要 $+1$。

那么 $dp_{i}=dp_{s_{i,j_2}}+son_i$。

```cpp
const int N=1e6+10;
int n,m,rt,len,p[N],dp[N],fa[N],pre[N];
vector<int>g[N];

void dfs1(int x,int f) {
    if(fa[x]=f) g[x].erase(find(all(g[x]),f));
    for(int to: g[x]) dfs1(to,x);
}

void dfs2(int x) {
    if(g[x].empty()) return;
    int mx1=-1,mx2=-1;
    for(int to: g[x]) {
        dfs2(to);
        if(dp[to]>mx1) mx1=dp[to];
        else if(dp[to]==mx1) swap(mx1,mx2),mx2=dp[to];
        else if(dp[to]>mx2) mx2=dp[to];
    }
    mx2=max(mx2,0);
    dp[x]=mx2+g[x].size();
}
```

因为当且仅当老鼠进入某个点的子树之后，我们才能正确地计算总代价，而目前管理者完全不知道老鼠会怎么走，所以二分答案，即管理者可支配的操作数 $mid$，那么老鼠就可以根据管理者可支配的操作数而决定自己要前往哪个节点。

管理者所做的就是堵住所有会使得代价 $>mid$ 的儿子，而老鼠所做的就是前往会使得代价 $>mid$ 的儿子，如此 $mid$ 就能实时刻画管理者和老鼠的操作，二分也就合理了。

$\text{check}$ 也就呼之欲出了。

```cpp
auto ck(int mid) -> bool {
    int tot=0;
    for(int i=1;i<len;++i) {
        int now=0;
        for(int to: g[p[i]]) {
            if(to==p[i-1]) continue;
            if(pre[i]+dp[to]+(i==1)>mid) ++now;
        }
        tot+=now,mid-=now;
        if(mid<0||tot>i) return false;
    }
    return true;
}
```

完整代码：

```cpp
#include<bits/stdc++.h>
#define all(x) x.begin(),x.end()
using namespace std;

const int N=1e6+10;
int n,m,rt,len,p[N],dp[N],fa[N],pre[N];
vector<int>g[N];

void dfs1(int x,int f) {
    if(fa[x]=f) g[x].erase(find(all(g[x]),f));
    for(int to: g[x]) dfs1(to,x);
}

void dfs2(int x) {
    if(g[x].empty()) return;
    int mx1=-1,mx2=-1;
    for(int to: g[x]) {
        dfs2(to);
        if(dp[to]>mx1) mx1=dp[to];
        else if(dp[to]==mx1) swap(mx1,mx2),mx2=dp[to];
        else if(dp[to]>mx2) mx2=dp[to];
    }
    mx2=max(mx2,0);
    dp[x]=mx2+g[x].size();
}

auto ck(int mid) -> bool {
    int tot=0;
    for(int i=1;i<len;++i) {
        int now=0;
        for(int to: g[p[i]]) {
            if(to==p[i-1]) continue;
            if(pre[i]+dp[to]+(i==1)>mid) ++now;
        }
        tot+=now,mid-=now;
        if(mid<0||tot>i) return false;
    }
    return true;
}

auto main() -> signed {
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>rt>>m;
    for(int i=1,u,v;i<n;++i)
        cin>>u>>v,g[u].push_back(v),g[v].push_back(u);
    dfs1(rt,0),dfs2(rt);
    for(int x=m;x;x=fa[x]) p[++len]=x;
    for(int i=len-1;i;--i) pre[i]=pre[i+1]-1+g[p[i]].size();
    int l=0,r=1e9,res;
    while(l<=r) {
        int mid=(l+r)>>1;
        if(ck(mid)) res=mid,r=mid-1;
        else l=mid+1;
    }
    return cout<<res,0;
}
```
