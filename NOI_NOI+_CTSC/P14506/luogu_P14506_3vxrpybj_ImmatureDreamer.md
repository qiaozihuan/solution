这里是 Nos 题解站。

## 题意

弦图的定义：任意长度 $\geq 4$ 的环都有一条弦（连接环中不相邻两点的边）。

完美消除序列：一个顶点排列 $v_1,v_2,\dots,v_n$，使得对于每个 $v_i$，它的邻居中排在它后面的点构成一个团。

性质：

1. 弦图一定存在完美消除序列；相反地，存在完美消除序列的图一定是弦图。
2. 最大团大小等于色数（因为弦图是完美图）。
3. 最大独立集等于最小团覆盖（因为弦图是完美图）。

::::info[性质 1 证明]
定理：一个图是弦图当且仅当它有一个完美消除序列。

证明概要：

1. 弦图一定存在完美消除序列：如果图是弦图，则通过最大势算法（MCS）可以构造一个序列，且该序列是完美消除序列。（详见下文“最大势算法正确性证明”）
2. 存在完美消除序列的图一定是弦图：如果非弦图有完美消除序列，假设有一个长度 $\geq 4$ 的环，考虑环中在序列中最早出现的点，它的两个环上邻居不相邻，与完美消除序列的定义矛盾。
::::

## 算法思路

### 判断弦图 & 求完美消除序列

使用最大势算法（MCS）求一个候选的完美消除序列，然后验证它是否是完美消除序列。

从最后一个点开始，每次选一个与已选点相邻数量最多的未选点，加入序列的末尾。实现时用桶来维护，复杂度 $\Theta(n+m)$。

算法过程（伪代码）：

```
初始化所有点 label = 0
从 i = n 递减到 1:
    选择 label 值最大的未选点 v
    order[i] = v, rnk[v] = i
    对 v 的每个未选邻居 u: label[u]++
```

验证：对于每个点 $v_i$，检查它的邻居中排在它后面的第一个邻居 $u$，是否与 $v_i$ 的其他排在后面的邻居都相邻。这可以通过给每个点按序列编号，然后对每个点的邻居按编号排序，检查 $u$ 是否与所有其他邻居相邻。复杂度 $\Theta(n+m)$。

算法过程（伪代码）：

```
对每个点v：
    找出v的所有后继邻居
    找到其中编号最小的邻居u
    检查u是否与v的所有其他后继邻居相邻
```

::::info[最大势算法正确性证明]
定理 1：如果图 $G$ 是弦图，那么 MCS 算法产生的序列是完美消除序列。即：对序列中任意点 $v$，$v$ 的后继邻居（排在 $v$ 后面的邻居）构成一个团。

假设存在点 $v$，它的两个后继邻居 $x,y$ 满足：

1. $rnk_x < rnk_y$ （$x$ 比 $y$ 更靠后）

2. $x$ 与 $y$ 不相邻

在所有这样的反例中，选择使 $rnk_v$ 最小的那个 $v$。

设 $v$ 在位置 $k$ 被选中（$rnk_v=k$），在 $v$ 被选中时：

1. $x$ 和 $y$ 都未被选（因为 $rnk_x,rnk_y > k$）。

2. $x$ 和 $y$ 都是 $v$ 的邻居，所以在 $v$ 被选时，$x$ 和 $y$ 的 $label$ 都增加了 $1$。

设 $x$ 在位置 $p$ 被选中（$rnk_x=p$），在 $x$ 被选中时，如果 $y$ 已被选，那么 $rnk_y < rnk_x$，与假设 $rnk_x < rnk_y$ 矛盾，所以 $y$ 此时是未选状态。

在 $v$ 被选时，$label_x=label_y$（都因 $v$ 而 $+1$）。从时刻 $k$ 到时刻 $p$，任何增加 $label_x$ 的点 $w$，由于 $rnk_w < rnk_x < rnk_v$，且弦图性质保证 $w$ 也与 $y$ 相邻，因此 $label_y$ 至少与 $label_x$ 同步增长。所以当 $x$ 被选时，$label_y \geq label_x$。

但 MCS 应该选择 $label$ 最大的点，而 $label_y \geq label_x$，这与“选择 $x$”矛盾。

定理 2：通过验证算法的序列是完美消除序列；相反地，完美消除序列一定能通过验证算法。

如果是完美消除序列，验证通过：完美消除序列定义：每个点的后继邻居构成团。团中任意两点相邻，特别地，最小邻居 $u$ 与其他所有后继邻居相邻，故验证通过。

如果验证通过，则是完美消除序列：假设有验证通过的非完美消除序列，存在点 $v$，其后继邻居 $x,y$ 不相邻。设 $u$ 是 $v$ 的最小后继邻居。分情况：

1. $u=x$ 或 $u=y$，则 $u$ 与另一个点不相邻，验证失败。
2. $u \neq x,y$，但 $u$ 与 $x,y$ 都相邻（验证通过），结合弦图性质可推出 $x,y$ 相邻，矛盾。

故验证算法充分必要。
::::

### 求最大团大小

在完美消除序列中，对于每个点 $v_i$，它和它后面邻居的集合形成一个团。故最大团大小 $\omega=\max_i(x_i+1)$（$x_i$ 表示排在 $i$ 后面的邻居数）。

### 求色数

因为弦图是完美图，所以 $\chi=\omega$。

### 求最大独立集大小

在完美消除序列中贪心：从前往后，能选就选（即选的点不与已选的点相邻）。实现：按序列顺序，如果当前点与已选独立集无边，则选它，并标记它的邻居不可选。

## 时间复杂度

每个部分都是 $\Theta(n+m)$，故总时间复杂度 $\Theta(n+m)$。

## 代码实现

码风极差，勿喷。

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-')
            f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9')
        x=x*10+ch-'0',ch=getchar();
    return x*f;
}
const int maxN=1e5+5,maxM=6e5+5;
int n,m,label[maxN],ord[maxN],rnk[maxN],siz[maxN];
bool chosen[maxN],used[maxN];
vector<int> G[maxN],b[maxN];
bool check(){
    vector<int> af[maxN];
    for(int u=1;u<=n;++u)
        for(int v:G[u])
            if(rnk[u]<rnk[v])
                af[u].push_back(v);
    for(int i=1;i<=n;++i){
        if(af[i].empty())
            continue;
        int u=af[i].front();
        for(int v:af[i]){
            if(v==u)
                continue;
            auto it=lower_bound(G[u].begin(),G[u].end(),v);
            if(it==G[u].end()||*it!=v)
                return 0;
        }
    }
    return 1;
}
void solve(){
    n=read(),m=read();
    for(int i=1;i<=n;++i)
        G[i].clear(),b[i].clear(),label[i]=siz[i]=used[i]=chosen[i]=0;
    for(int i=1,u,v;i<=m;++i)
        u=read(),v=read(),G[u].push_back(v),G[v].push_back(u);
    for(int i=1;i<=n;++i)
        sort(G[i].begin(),G[i].end()),b[0].push_back(i);
    int mxlabel=0;
    for(int i=n;i;--i){
        int u=-1;
        while(1){
            while(!b[mxlabel].empty()){
                int v=b[mxlabel].back();
                b[mxlabel].pop_back();
                if(!used[v]){
                    u=v;
                    break;
                }
            }
            if(u!=-1)
                break;
            --mxlabel;
        }
        used[u]=1;
        ord[i]=u;
        rnk[u]=i;
        for(int v:G[u])
            if(!used[v]){
                ++label[v];
                b[label[v]].push_back(v);
                mxlabel=max(mxlabel,label[v]);
            }
    }
    if(!check()){
        printf("No\n");
        return;
    }
    printf("Yes\n");
    for(int i=1;i<=n;++i)
        printf("%d ",ord[i]);
    printf("\n");
    int x=0;
    for(int i=1;i<=n;++i){
        int cnt=1;
        for(int v:G[ord[i]])
            cnt+=(rnk[v]>rnk[ord[i]]);
        x=max(x,cnt);
    }
    printf("%d %d ",x,x);
    x=0;
    for(int i=1;i<=n;++i){
        int u=ord[i];
        bool ok=1;
        for(int v:G[u])
            if(chosen[v]){
                ok=0;
                break;
            }
        if(ok)
            chosen[u]=1,++x;
    }
    printf("%d\n",x);
}
int main(){
    int t=read();
    while(t--)
        solve();
    return 0;
}
```

## 结语

> Thanks for reading!
