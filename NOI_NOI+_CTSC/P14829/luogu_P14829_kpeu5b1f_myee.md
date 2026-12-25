### 前言

出题人题解。

idea & code & data from myee，solution from myee & E.Space，valid from FunnyCreatress。

题目标题是歌名：[Asian Soul](https://music.163.com/#/song?id=3319995211)，强烈推荐！！！1

本题一开始范围是 $2\times10^6$ 及 $\rm10s/4GB$ 的，因为这样总数据会有约 3G 将炸掉平台故作罢了……现在这样放了一部分 2log 3log 和 sqrt 过，不过算了。

大部分多 log 的做法并没有专门构造针对性数据卡，如果 TLE 了多半是自己常数写太大了。

### 思路

**本题做法不唯一**。这里仅介绍一种 1log 的做法。

我们考虑对序列建出一颗线段树，那么每组询问的答案由 $O(\log n)$ 个线段树上的节点的最大值决定。因此我们只用对线段树上每个节点求出其答案。

这种情况下，我们考虑建出区间内所有点的虚树，那么每组询问就是查询“如果把询问的点也加进虚树，此时虚树上向上的链的最大编号”。

我们离线下来。那么我们直接在建立虚树时把询问也建立进去，并且记录哪些点是仅仅依靠区间内的点即可建立出来的，以及哪些点是子树内存在区间内的点的，然后再 DP 分别计算出每个点向上的链中这样的点的最大编号和最后一个标号，我们就可以 $O(1)$ 的回答每组询问。出于简单起见，我们可以把根节点始终加入虚树并视作区间内的点，因为本题保证了根结点编号为 $1$。

利用二路分离和二路归并，我们可以保证询问序列的 dfn 序，从而保证我们可以利用 $O(1)$ 询问的 LCA（比如，利用 ST 表）线性建立每颗虚树。

这样，我们就可以在 $O((n+q)\log n)$ 内解决本题了。

值得一提的是，如果使用 $O(n)-O(1)$ LCA，本题消耗的空间在内存回收的情况下是线性的。空间开这么大单纯是不强求选手写压位算法。

（虽然因为卡不进 cache，ST 表实际表现估计很慢就是了……）

### Code

这里提供一份没有卡常过的 std。

```cpp
#include <bits/stdc++.h>

using uint = unsigned;
using bol = bool;
using voi = void;

std::vector<uint>Way[1000005];
uint Dfn[500005],P[1000005],tp=0;
uint ST[22][1000005],Log2[1000005];
voi dfs(uint p,uint f){P[Dfn[p]=tp++]=p;for(auto s:Way[p])if(s!=f)dfs(s,p),P[tp++]=p;}
voi buildST()
{
    Log2[0]=-1;for(uint i=1;i<=tp;i++)Log2[i]=Log2[i>>1]+1;
    for(uint i=0;i<tp;i++)ST[0][i]=Dfn[P[i]];
    for(uint i=1;i<=Log2[tp];i++)for(uint j=0;j+(1u<<i)<=tp;j++)ST[i][j]=std::min(ST[i-1][j],ST[i-1][j+(1u<<(i-1))]);
}
uint lca(uint u,uint v)
{
    u=Dfn[u],v=Dfn[v];if(u>v)std::swap(u,v);
    uint d=Log2[++v-u];return P[std::min(ST[d][u],ST[d][v-(1u<<d)])];
}

uint A[2000005];
uint U[2000005],L[2000005],R[2000005],Ans[2000005];
uint Up[2000005],Cnt[2000005];
uint W1[2000005],W2[2000005];
voi solve(uint l,uint r,std::vector<uint>&Q)
{
    if(l>=r){Q={};return;}
    if(r-l==1)
    {
        if(!A[l]){Q={};return;}
        for(auto&q:Q)Ans[q]=std::max(Ans[q],lca(A[l],U[q]));
        Q={A[l]};return;
    }
    uint mid=(l+r)>>1;std::vector<uint>L,R,T;
    for(auto&q:Q)if(::L[q]<=l&&::R[q]>r)T.push_back(q);
    else
    {
        if(::L[q]<mid)L.push_back(q);
        if(::R[q]>mid)R.push_back(q);
    }
    std::vector<uint>().swap(Q);
    solve(l,mid,L),solve(mid,r,R);
    for(uint i=0,j=0;i<L.size()||j<R.size();)
    {
        uint p=(i<L.size()?Dfn[L[i]]:-1u)<(j<R.size()?Dfn[R[j]]:-1u)?L[i++]:R[j++];if(Q.empty()||p!=Q.back())Q.push_back(p);
    }
    std::vector<uint>S{0},S2{};
    Up[0]=-1,Cnt[0]=1;
    for(uint i=0,j=0;i<Q.size()||j<T.size();)
    {
        bol op=(i<Q.size()?Dfn[Q[i]]:-1u)<(j<T.size()?Dfn[U[T[j]]]:-1u);
        uint p=op?Q[i++]:U[T[j++]];Cnt[p]=op;
        if(p!=S.back())
        {
            uint r=lca(p,S.back()),l=-1;
            W1[p]=W2[p]=-1;
            while(Dfn[S.back()]>Dfn[r])
            {
                if(~l)Up[l]=S.back(),Cnt[S.back()]+=Cnt[l]>=1,S2.push_back(l);
                l=S.back(),S.pop_back();
            }
            if(S.back()!=r)S.push_back(r),Cnt[r]=0;
            if(~l)Up[l]=r,Cnt[r]+=Cnt[l]>=1,S2.push_back(l);
            S.push_back(p);
        }
    }
    while(S.size()>1)S2.push_back(S.back()),S.pop_back(),Up[S2.back()]=S.back(),Cnt[S.back()]+=Cnt[S2.back()]>=1;
    std::reverse(S2.begin(),S2.end());
    W1[0]=W2[0]=0;
    for(auto p:S2){W1[p]=W1[Up[p]],W2[p]=W2[Up[p]];if(Cnt[p]){W2[p]=p;if(Cnt[p]>=2)W1[p]=std::max(W1[p],p);}}
    for(auto q:T)Ans[q]=std::max(Ans[q],std::max(W1[U[q]],W2[U[q]]));
}
int main()
{
#ifdef MYEE
    freopen("QAQ.in","r",stdin);
    freopen("QAQ.out","w",stdout);
#endif
    uint n,m,q;scanf("%u%u%u",&n,&m,&q);
    for(uint i=1,u,v;i<n;i++)scanf("%u%u",&u,&v),Way[--u].push_back(--v),Way[v].push_back(u);
    for(uint i=0;i<m;i++)scanf("%u",A+i),A[i]--;
    std::vector<uint>Q(q);
    for(uint i=0;i<q;i++)scanf("%u%u%u",L+i,R+i,U+i),L[i]--,U[i]--,Q[i]=i;
    dfs(0,-1),buildST();
    std::sort(Q.begin(),Q.end(),[&](uint u,uint v){return Dfn[U[u]]<Dfn[U[v]];});
    solve(0,m,Q);
    for(uint i=0;i<q;i++)printf("%u\n",Ans[i]+1);
    return 0;
}
```

……你问我怎么卡常？

很简单，把 ST 表底层结构换成[由乃救爷爷](https://www.luogu.com.cn/problem/P3793)就行，调下块长跑的很快，数据没专门卡这个。参考实现可以看[我 qoj 上的提交](https://qoj.ac/submission/1834875)。

……当然你也可以写四毛子。或者写点分治之类的做法。
