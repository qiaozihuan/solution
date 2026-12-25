# 题解：P16563 [ICPC 2026 APC] Parallel Sums
## 前言
老年人退役选手每周自我康复训练。
## 题目大意
你有一个长度为 $n$ 的序列，其中每个长度为 $m$ 的子段的和为 $s_i$ 然后有 $q$ 次询问，给定 $l,r$ 问你原序列中该区间内最大值的 **可能** 最小值为多少。
## 分析
首先不难发现长度小于 $m$ 的区间的最大值无法确定，因为三个数之间没有任何限制。

因为只给了我们子段的和，所以我们可以按照下标模 $m$ 的值来分组。并且不难发现，其中每一组数的取值只需确定其中任意一个数就可以确定。

因为两个相邻的子段只因为两端的两个数发生改变，从而可以计算出两个数的相对差值。每一组中的数都是与自身的前驱拥有相对差值的。

那么我们人为将每一组数的 **基准** 设定为每一组的第一个数，即若第一个数为 $x$ 那么该组中的任意一个数为 $add_i+x$。

因此一组内的区间最大值即为与第一个数相对差最大的数，即 $\max add_i,i\in [l,r]$。

接着来考虑将所有的组的最大值组合起来。因为我们人为钦定了基准是每一组的第一个数，因此基准数都是第一个长度为 $m$ 的子串，而他们的和我们是知道的，为 $s_1$，并且每一组的区间最大相对差我们知道，于是我们就可以算出每一组区间最大值的和。

为了满足题目要求最大值最小，我们就尽量平均分配，答案就是 $\left\lceil \frac{s_1+\sum_{i=1}^{m} maxadd_i}{m}\right\rceil$。

问题就转变为了如何快速求每一组区间最大值的和。对于所有组都要算上，我们便无法通过朴素的在线区间求最大值做法，而是得将每个数的贡献统计到询问上。

对于一个下标为 $i$ 的数，我们可以通过单调栈算出他能作为最大值的区间 $[L_i,R_i]$。只需要询问的 $l\in [L_i,i],r\in[i,R_i]$ 就能向该询问贡献。因为这是一个二维矩阵，我们直接进行二维数点。将该点的贡献丢到 $[L_i,i],[i,R_i]$ 这个矩阵上，对于一个询问 $l,r$，就是询问 $(l,r)$ 位置上的值。直接扫描线就行。

## CODE
```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define fi first
#define se second
#define pb emplace_back
using namespace std;
constexpr int N=2e5+5;
int n,m;
int s[N],add[N];
int L[N],R[N];
int q,ans[N],fl[N];
vector<pii>ask[N];
struct node{
    int l,r,val;
    node(){}
    node(int l,int r,int val):l(l),r(r),val(val){}
};
vector<node>upd[N];
int st[N],top;
struct BIT{
    int t[N];
    inline int lowbit(int x){return x&-x;}
    inline void add(int x,int v)
    {
        while(x<=n)
            t[x]+=v,x+=lowbit(x);
    }
    inline void add(int l,int r,int v){add(l,v),add(r+1,-v);}
    inline int ask(int x)
    {
        int ret=0;
        while(x)
            ret+=t[x],x-=lowbit(x);
        return ret;
    }
}T;
void init()
{
    // for(int i=1;i<=n;i++)
    // {
    //     cout<<add[i]<<' ';
    // }
    // cout<<"\n--------\n";
    for(int i=1;i<=m;i++)
    {
        top=0;
        int j;
        for(j=i;j<=n;j+=m)
        {
            while(add[st[top]]<=add[j] && top)top--;
            L[j]=top==0?0:st[top];
            st[++top]=j;
        }
        top=0;
        j-=m;
        for(;j>=i;j-=m)
        {
            while(add[st[top]]<add[j] && top)top--;
            R[j]=top==0?n+1:st[top];
            st[++top]=j;
        }
        for(j=i;j<=n;j+=m)  
            upd[L[j]+1].pb(j,R[j]-1,add[j]),upd[j+1].pb(j,R[j]-1,-add[j]);
    }
    // for(int i=1;i<=n;i++)
    // {
    //     cout<<L[i]<<' '<<R[i]<<'\n';
    // }
    // cout<<"-------\n";
}
signed main()
{
#ifndef ONLINE_JUDGE
    freopen("data.in","r",stdin);
    freopen("data.out","w",stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n-m+1;i++)
        cin>>s[i];
    for(int i=2;i<=n-m+1;i++)
        add[i-1+m]=add[i-1]+s[i]-s[i-1];
    cin>>q;
    // cerr<<q<<'\n';
    for(int i=1,l,r;i<=q;i++)
    {
        cin>>l>>r,ask[l].pb(r,i);
        if(r-l+1<m)fl[i]=1;
    }
    init();
    for(int i=1;i<=n;i++)
    {
        for(auto x:upd[i])
            T.add(x.l,x.r,x.val);
        for(auto x:ask[i])
            ans[x.se]=(int)ceil(1.0*(T.ask(x.fi)+s[1])/m);
    }
    for(int i=1;i<=q;i++)
        if(fl[i])cout<<"unbounded\n";
        else cout<<ans[i]<<'\n';
    return 0;
}
```
