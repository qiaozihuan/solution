# 基础函数练习题

小清新树上问题，比较套路。

[基础函数练习题](https://www.luogu.com.cn/problem/P5654)。

> 给定长度为 $n$ 的排列 $p$ 和权值序列 $w$。定义函数 $F(l,r)$ 为：
>
> $$F(l,r)=\begin{cases}\max\{F(l,m-1),F(m+1,r)\}+w_m & l\le r\\ 0 & l>r\end{cases}$$
>
> 其中 $m$ 为区间 $[l,r]$ 的 $p$ 序列的最大值的下标。
>
> 给定 $q$ 次询问，每次给定 $l,r$，求 $F(l,r)$。
>
> $n,q\le 5\times 10^5,|w_i|\le 10^9$。

由于 $F$ 的表达式中含有最大值项，且其余的项为去掉最大值后的两侧。因此考虑建立笛卡尔树，然后在笛卡尔树上求。

由于求值涉及区间，因此不妨先刻画区间 $[l,r]$ 的笛卡尔树具体是什么。经过复杂的画图之后，我们得出结论：区间 $[l,r]$ 的笛卡尔树，有以下特征：

- 以 $\text{lca}(l,r)$ 为根。
- 左链为原来的 $\text{lca}$ 到 $l$ 的链中，位于区间 $[l,r]$ 中的；右链为原来 $\text{lca}$ 到 $r$ 的链中，位于区间 $[l,r]$ 中的。中间的所有结构不变。

证明比较简单，不再赘述。

至于 $\text{lca}$ 到 $l$ 和 $r$ 的链上位于区间 $[l,r]$ 内的点，比较简单，利用二叉搜索树的性质容易推理。以 $l$ 举例，所有链上的点 $x$，若 $x$ 为其父亲 $f_x$ 的右儿子，则其父亲 $f_x$ **不位于**区间 $[l,r]$ 内。$r$ 同理。这种“类父亲”我们可以预处理出来，设为 $F_x$。

这样我们就可以得到一个暴力的算法了。设 $b_x$ 表示笛卡尔树上 $x$ 的答案，$z=\text{lca}(l,r)$，那么我们只需要对 $l,r$ 分别跳 $F$ 上的祖先。以 $l$ 举例，设维护的答案为 $\text{ans}$，笛卡尔树的左右儿子为 $L,R$，那么每次：

- $\text{ans}\leftarrow \max\{w_{F_l}+b_{R_{F_l}},w_{F_l}+ans\}$。
- $l\leftarrow F_l$。
- 若 $F_l=z$，跳出循环。

这样就可以获得 $20$ 分（暴力分和 $p$ 随机的分）了，接下来考虑优化。

::::success[Code]

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=500010;
using ll=long long;
int n,m,a[N],w[N],s[N],top;
int ls[N],rs[N],f[N];
ll b[N];
int lg[N],d[N],rt;
void dfs(int x){
    if(ls[x])d[ls[x]]=d[x]+1,dfs(ls[x]);
    if(rs[x])d[rs[x]]=d[x]+1,dfs(rs[x]);
    b[x]=w[x]+max(b[ls[x]],b[rs[x]]);
}
int F[N][19];
inline int lca(int x,int y){
    if(d[x]<d[y])swap(x,y);
    while(d[x]>d[y])x=F[x][lg[d[x]-d[y]]];
    if(x==y)return x;
    for(int i=18;i>=0;i--)if(F[x][i]!=F[y][i])
        x=F[x][i],y=F[y][i];
    return F[x][0];
}
int main(){ 
#ifdef WOIZH
    freopen("basic.in","r",stdin);
    freopen("basic.out","w",stdout);
#endif
    scanf("%d%d",&n,&m);
    for(int i=2;i<=n;i++)lg[i]=lg[i>>1]+1;
    for(int i=1;i<=n;i++)scanf("%d",a+i);
    for(int i=1;i<=n;i++)scanf("%d",w+i);
    for(int i=1;i<=n;i++){
        int cur=top;
        while(cur&&a[s[cur]]<a[i])cur--;
        if(cur)rs[s[cur]]=i;
        if(cur<top)ls[i]=s[cur+1];
        s[++cur]=i;
        top=cur;
    }
    for(int i=1;i<=n;i++){
        if(ls[i])f[ls[i]]=i;
        if(rs[i])f[rs[i]]=i;
    }
    rt=s[1];
    dfs(rt);
    for(int i=1;i<=n;i++)F[i][0]=f[i];
    for(int j=1;j<=18;j++)for(int i=1;i<=n;i++)
        F[i][j]=F[F[i][j-1]][j-1];
    while(m--){
        int x,y;
        scanf("%d%d",&x,&y);
        if(x>y){puts("0");continue;}
        int t=lca(x,y);
        int tx=x,ty=y;
        ll ansx=(x==t?0:b[rs[x]]+w[x]);
        while(tx!=t){
            while(rs[f[tx]]==tx)tx=f[tx];
            tx=f[tx];
            if(tx!=t)ansx=w[tx]+max(ansx,b[rs[tx]]);
        }
        ll ansy=(y==t?0:b[ls[y]]+w[y]);
        while(ty!=t){
            while(ls[f[ty]]==ty)ty=f[ty];
            ty=f[ty];
            if(ty!=t)ansy=w[ty]+max(ansy,b[ls[ty]]);
        }
        printf("%lld\n",w[t]+max(ansx,ansy));
    }
    return 0;
}
```

::::

由于过程中有“跳祖先”之类的过程，自然的，我们考虑倍增。

设 $F_{x,i}$ 表示 $x$ 的第 $2^i$ 个“类父亲”。然后为了正常的转移 $\text{ans}$，我们需要额外设置 $g_{x,i}$ 表示 $x$ 到其第 $2^i$ 个“类父亲”之间跳“类父亲”得到的所有点的 $w$ 之和，$G_{x,i}$ 表示 $x$ 到其第 $2^i$ 个“类父亲”祖先之间**除去直接走这一条链**之外的答案。转移是简单的，不过细节（诸如端点是否取到）需要自己推理。

这样就做完了，每次类似最近公共祖先的手法，跳祖先然后利用 $F,g,G$ 更新答案即可。

::::success[Code]

```cpp
#include <bits/stdc++.h>
//16:00
using namespace std;
const int N=500010;
using ll=long long;
int n,m,a[N],w[N],s[N],top;
int ls[N],rs[N],f[N];
ll b[N];
int lg[N],d[N],rt;
void dfs(int x){
    if(ls[x])d[ls[x]]=d[x]+1,dfs(ls[x]);
    if(rs[x])d[rs[x]]=d[x]+1,dfs(rs[x]);
    b[x]=w[x]+max(b[ls[x]],b[rs[x]]);
}
int F[N][19];
inline int lca(int x,int y){
    if(d[x]<d[y])swap(x,y);
    while(d[x]>d[y])x=F[x][lg[d[x]-d[y]]];
    if(x==y)return x;
    for(int i=18;i>=0;i--)if(F[x][i]!=F[y][i])
        x=F[x][i],y=F[y][i];
    return F[x][0];
}
int ql[N],qr[N],qt[N];
ll g[N][19],ans[N],G[N][19];
inline ll calc(int x,int y,ll ans=0){
    for(int i=18;i>=0;i--){
        if(F[x][i]&&d[F[x][i]]>=d[y]){
            ans=max(
                G[x][i],
                ans+g[x][i]
            );
            x=F[x][i];
        }
    }
    return ans;
}
void dfs(int x,bool (*chk)(int)){
    F[x][0]=chk(x)?F[f[x]][0]:f[x];
    if(ls[x])dfs(ls[x],chk);
    if(rs[x])dfs(rs[x],chk);
}
int main(){ 
#ifdef WOIZH
    freopen("basic.in","r",stdin);
    freopen("basic.out","w",stdout);
#endif
    scanf("%d%d",&n,&m);
    for(int i=2;i<=n;i++)lg[i]=lg[i>>1]+1;
    for(int i=1;i<=n;i++)scanf("%d",a+i);
    for(int i=1;i<=n;i++)scanf("%d",w+i);
    for(int i=1;i<=n;i++){
        int cur=top;
        while(cur&&a[s[cur]]<a[i])cur--;
        if(cur)rs[s[cur]]=i;
        if(cur<top)ls[i]=s[cur+1];
        s[++cur]=i;
        top=cur;
    }
    for(int i=1;i<=n;i++){
        if(ls[i])f[ls[i]]=i;
        if(rs[i])f[rs[i]]=i;
    }
    rt=s[1];
    dfs(rt);
    for(int i=1;i<=n;i++)F[i][0]=f[i];
    for(int j=1;j<=18;j++)for(int i=1;i<=n;i++)
        F[i][j]=F[F[i][j-1]][j-1];
    for(int i=1,x,y;i<=m;i++){
        scanf("%d%d",&x,&y);
        int t=lca(x,y);
        ql[i]=x,qr[i]=y,qt[i]=t;
    }
    for(int i=1;i<=n;i++){
        g[i][0]=w[i];
        G[i][0]=w[i]+b[rs[i]];
    }
    dfs(rt,[](int x){return rs[f[x]]==x;});
    // left son
    for(int j=1;j<=18;j++)for(int i=1;i<=n;i++){
        F[i][j]=F[F[i][j-1]][j-1];
        g[i][j]=g[i][j-1]+g[F[i][j-1]][j-1];
        G[i][j]=max(
            G[i][j-1]+g[F[i][j-1]][j-1],
            G[F[i][j-1]][j-1]
        );
    }
    for(int i=1;i<=m;i++)ans[i]=(ql[i]==qt[i]?0:calc(ql[i],qt[i]));
    for(int i=1;i<=n;i++){
        g[i][0]=w[i];
        G[i][0]=w[i]+b[ls[i]];
      //  cout<<i<<" : "<<g[i][0]<<" "<<G[i][0]<<"\n";
    }
    dfs(rt,[](int x){return ls[f[x]]==x;});
    // right son
    for(int j=1;j<=18;j++)for(int i=1;i<=n;i++){
        F[i][j]=F[F[i][j-1]][j-1];
        g[i][j]=g[i][j-1]+g[F[i][j-1]][j-1];
        G[i][j]=max(
            G[i][j-1]+g[F[i][j-1]][j-1],
            G[F[i][j-1]][j-1]
        );
    }
    for(int i=1;i<=m;i++)ans[i]=max((qr[i]==qt[i]?0:calc(qr[i],qt[i])),ans[i]);
    for(int i=1;i<=m;i++)printf("%lld\n",ql[i]>qr[i]?0:ans[i]+w[qt[i]]);
    return 0;
}
```

::::
