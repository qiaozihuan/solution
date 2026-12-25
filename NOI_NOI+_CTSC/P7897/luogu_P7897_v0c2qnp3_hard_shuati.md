# P7897 [Ynoi2006] spxmcq 题解

这题不卡离线我建议降蓝……

模拟赛赛后 VP，纪念打的最烂的一场。真的自己唐成啥样了自己不看看。

:::info[题目速览]{open}
给定一棵以 $1$ 为根的有根树，点数为 $n$。每个节点有初始权值 $a_i$。  
每次询问给定 $(u, x)$，假设所有点权都加上 $x$，求：对于所有完全在 $u$ 子树内并包含 $u$ 的连通点集，权值之和最大可能为多少？
:::

**友情提醒**：本题解使用了以下算法或 Tricks：

:::::info[本题解使用的算法或 `Tricks`（防剧透）]{close}
  - 离线处理
  - 并查集（高阶思维）
  - 树状数组
  - 树形 dp  
  
  :::info[如果你想知道本题核心点这里]{close}
    本题核心：将 DP 转化为“动态子树和”，利用离线排序 + 并查集 + 树状数组，做到 $\mathcal{O}((n+q) \log n)$。
  :::
:::::

且为一篇**启发式**题解，可以根据自己的思考进度选择查看。

::::info[如果你毫无头绪]

  > 谁能够代替我 漫步在宽阔的大路

  暴力显然都会吧（不会的话还想打 YNOI？）。

  简单说一下。

  设 $dp_u$ 表示点 $u$ 的答案。

  显然有： $a_u+x+\sum_{(u,v)\in E} \max(dp_v,0)$（因为我们可以从子树归并上来，然后要求最大所以如果子树答案一定为负就不选）。

  现在我们得到了一个尚可的做法，但是还不足以通过本题。
::::

::::info[如果你已经有了暴力思路，但面对正解束手无策]
> 谁能够代替我 见证那绚烂的日出

这题的离线处理还是可以看到的。

离线完了，咱们建图——

考虑一张动态图，它是原树的子集，并且任何时候当且仅当 $dp_u\ge0$ 时，图上的边 $(fa_u,u)$ 才存在于图的边集合 $E^\prime$ 中。

此时我们可以**注意到**，原本的合法转移等价于两点连边。

因此 $dp_u=a_u+x+\sum_{(u,v)\in E^\prime} dp_v$。

现在我们可以转化这题的思路，而不是局限于树形 dp 了。
::::

::::info[如果你已经有了初步想法（可打开上一部分查看）]

> 谁能够代替我 同未来打个招呼

如果我们这样操作的话，直接算因为会重复加边删边，不仅不好维护，时间复杂度也不对啊！

看看能不能不删边，如果能不删边且每次 $\mathcal{O}(\log n)$ 操作就好了。

我们从 $dp_u$ 的转移公式下手，可以发现它等价于新图上以 $u$ 为根的子树中每个节点 $v$ 的 $x+a_v$ 值和。

:::info[另一种解释]
**设新图上以** $\color{black}u$ **为根的子树大小为** $\color{black}sz_u$，**里面的点权和为** $\color{black}s_u$，**则** $\color{black}dp_u$ **可以表示为** $\color{black}sz_u \cdot x + s_u$。
:::

好了，现在可以发现：要想让 $dp_u\ge0$，就需要 $sz_u \cdot x + s_u \ge 0$，也就是 $x \ge -\frac{s_u}{sz_u}$。当然如果怕丢失精度可以加一个上取整，实际效果不变。

所以为了不删边以让总修改次数是 $\mathcal{O}(n)$，结合询问离线，显然就可以将询问按 $x$ 升序排序。
::::

::::info[如果你可以做到离线处理，且完成了初步观察]
> 我总要回归一抔泥土

好了离线完了，每次又要怎么修改呢？

可以发现操作是对一个链操作，所以差分然后树状数组即可。

具体地，每次操作连接边 $(fa_u,u)$，此时：

设 $fa_u$ 的树根是 $g_{fa_u}$，可以轻松并查集维护。

那么修改时，首先会让两个点的树根统一，即 $g_u \leftarrow g_{fa_u}$。

然后，会从 $g_u$ 到 $fa_u$，让每个点的 $sz$ 增加 $sz_u$，让每个点的 $s$ 增加 $s_u$。

这个可以差分维护。

查询一个点的数值时，则只需要知道它的 $sz_u,s_u$，可以同等转化为对它所在子树的总和查询——或者说，**区间查询**（因为一个子树的 DFS 序编号是连续的）。

单点增加，区间查和，显然可以使用树状数组。

就此本题告破。时间复杂度 $\mathcal{O}(n\log n)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long li;
const li maxn=1010005;
vector<li>sus[maxn];
struct ask{
    li wei,u,x,ans;
}a[maxn];
//对于离线之类的还是要注意下。
bool cmp(ask k1,ask k2){
    return k1.x<k2.x;
}
bool cmp0(ask k1,ask k2){
    return k1.wei<k2.wei;
}
li fa[maxn],v[maxn],sz[maxn];
li tr[maxn],tr2[maxn];
li n,k;
bitset<maxn>vis;
li lmlb(li x){return (x&(-x));}
li qjh(li x){li ans=0;for(;x;x-=lmlb(x))ans+=tr[x];return ans;}
void xiu(li x,li b){if(x)for(li i=x;i<=n;i+=lmlb(i))tr[i]+=b;}
li qjh2(li x){li ans=0;for(;x;x-=lmlb(x))ans+=tr2[x];return ans;}
void xiu2(li x,li b){if(x)for(li i=x;i<=n;i+=lmlb(i))tr2[i]+=b;}
li rks[maxn],dfn[maxn];
void dfs(li u){
    dfn[u]=++k;
    rks[k]=u;
    sz[u]=1;
    for(li v:sus[u])dfs(v),sz[u]+=sz[v];
}
li faa[maxn];
li ffa(li u){
    return (faa[u]==u)?u:(faa[u]=ffa(faa[u]));
}
li cha(li u){
    return qjh(dfn[u]+sz[u]-1)-qjh(dfn[u])+1;
}
li cha2(li u){
    return qjh2(dfn[u]+sz[u]-1)-qjh2(dfn[u])+v[u];
}
typedef pair<double,li> pdi;
priority_queue<pdi,vector<pdi>,greater<pdi> >quep;
int main(){
    cin.tie(0);
    cout.tie(0);
    li q;
    cin>>n>>q;
    iota(faa+1,faa+n+1,1);
    for(li i=2;i<=n;i++){
        cin>>fa[i];
        sus[fa[i]].emplace_back(i);
    }
    for(li i=1;i<=n;i++)cin>>v[i];
    for(li i=1;i<=q;i++){
        cin>>a[i].u>>a[i].x;
        a[i].wei=i;
    }
    sort(a+1,a+q+1,cmp);
    dfs(1);
    for(li i=2;i<=n;i++){
        quep.push(make_pair(-v[i],i));
    }
    for(li i=1;i<=q;i++){
        li uu=a[i].u;
        li xx=a[i].x;
        while(quep.size()){
            pdi lm=quep.top();
            li ly=lm.second;
            if(lm.first>xx)break;
            quep.pop();
            if(vis[ly]||(ffa(ly)^ly))continue;
            vis[ly]=1;
            if(fa[ly]==0)continue;
            li lx=ffa(fa[ly]);
            li sz1=cha(ly),s1=cha2(ly);
            xiu(dfn[ly],sz1);
            xiu2(dfn[ly],s1);
            xiu(dfn[lx],-sz1);
            xiu2(dfn[lx],-s1);
            faa[ly]=lx;
            li sz2=cha(lx),s2=cha2(lx);
            quep.push(make_pair((-s2*1.0)/sz2,lx));
        }
        li lss=cha(uu);
        li lxx=cha2(uu);
        a[i].ans=lss*xx+lxx;
    }
    sort(a+1,a+q+1,cmp0);
    for(li i=1;i<=q;i++)cout<<a[i].ans<<"\n";
    return 0;
}
//aaaaaa 我是啥福
```
:::
::::

> 请你不要哭 去过恬淡美好的生活 啊啊啊

纪念我的第一道 Ynoi。

对了《代替我》很好听欢迎大家听一下。
