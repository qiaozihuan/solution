# [IOI 2013] game 游戏

## 前言

动态开点线段树套动态开点线段树的在线做法。

## 题意

给定一个 $10^9\times10^9$ 的网格，以及 $N_U$ 次单点改、$N_Q$ 次查询矩形 $\gcd$。

## 解法

一般二维单点改+矩形查直接想**树套树**就好了。

### 何为树套树

说白了就是一层树形数据结构的每个结点都是一个树形数据结构。

比如说：树状数组套树状数组。即外层树状数组的每个结点都维护着这个结点对应的树状数组。

**更形象的理解**：外层的数据结构是**骨架**，实际上的信息都是由外层的结点对应的**内层数据结构**维护。

那么显然，外层的信息合并是要从内层的数据结构获得一些信息去合并的。

### 关于这道题

#### 结构

显然，因为 $\gcd$ 没有逆操作，所以只能用线段树维护，又因为网格太大无法存储，所以动态开点。

原问题是个二维问题，我们让外层的线段树表示**行**的信息，而每一个结点表示**对应行范围的列 $\gcd$**，为了维护列 $\gcd$，就需要再开一个动态开点线段树去维护。

> 举个例子：比如当前结点（外层）维护的是 $[r_1,r_2]$ 行的信息，那么在该结点所对应的数据结构（内层）的结点，假设其代表的是 $[c_1,c_2]$ 列，那么这个结点就维护了 $[r_1,r_2]\times[c_1,c_2]$ 矩形的信息。

#### 信息合并与操作

**合并**：由于我们维护的数据结构的同层结点都是不交的，所以正常来说左右儿子的 $\gcd$ 再取 $\gcd$ 就是当前结点对应矩形的 $\gcd$。

**单点修改**：首先在两层线段树中二分找到对应的**单点**，直接修改它的值（在内层），然后根据**上面的合并**，我们可以知道所有和它相关的结点的 $\gcd$ 都会被更新。

**矩形查询**：直接二分找就好，现在外层找到对应的行区间，再在该结点找到对应列区间。

#### 复杂度分析

> 令 $N=N_U+N_Q$。

一般树套树就怕**空间**，分析一波空间复杂度：

* 一共新建 $N_U$ 个点。
* 每次新建在外层线段树 $\log R$。
* 每次外层新建又对应着内层新建 $\log C$。

所以总的是 $\mathcal{O}(N_U\log R\log C)\approx 1.98\times10^7$ 个结点，三百多 MB 显然不行。

但是我们注意到，一共是 $10^{18}$ 个结点的网格，实际上我们只用了 $N_U$ 个，十分**稀疏**。

也就是说：可能有的线段树结点只有一个叶子有值，这就白白浪费了个 $\log$。

#### 结点压缩优化

所谓**结点压缩**就是把这种很水的结点不往下继续建 $\log$ 个空结点了，直接在这里存值，但是要打标记，表示这是个被压缩的结点。

那么回归操作，如果有单点修改操作且遇到了压缩结点：

* 如果这个结点先前要修改的列和当前要修改的列一样，直接改，返回。
* 反之，把之前挂在这里的点向下分裂到对应位置，不返回，再接着处理当前操作的新结点。

这样一来，许多**稀疏的且深度是 $\log$ 的结点的深度就变成 1**了，而且我们的外层树深度越大，管理的点就越稀疏。

> 因为在根结点的时候，$N_U=22000$ 个点都挂在这里，但是你发现，到 15 层左右，每个结点至多管理 $1\sim 2$ 个点。

这样一来，实际运用到的空间仅仅是原先的 $15\%\sim25\%$。

而且，时间上原先是 $\mathcal{O}(N\log R\log C\log K)$ 也会被削弱到原先的 $15\%$ 甚至还要狠，因为我们最坏情况是 $\log R\log C$ 都跑满，而实际上一方面网格图很稀疏，我们遇到空结点就 $\mathcal{O}(1)$ 返回了，另一方面，经过结点压缩后，我们对于压缩的结点也可以 $\mathcal{O}(1)$ 判断返回。

并且在优化之前，本身 $\log K$ 跑满也是件很难的事情，在判 0 之后基本只有常数次运算。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define il inline
#define ll long long
#define SZ(a) (int)(a).size()
#define pb push_back
#define all(a) (a).begin(),(a).end()

template<typename T>il void cmin(T &a,T b){if(a>b)a=b;}
template<typename T>il void cmax(T &a,T b){if(a<b)a=b;}

const int MOD=998244353;
const int inf=1<<30;
const long long INF=1LL<<60;
mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());

il ll mygcd(ll a,ll b){
    if(!a)return b;
    if(!b)return a;
    return mygcd(b,a%b);
}
const int Nu=2.2e4+10,Nq=2.5e5+10,V=1e9;
const int LG=30,M=LG*Nu,MM=0.15*LG*M;
int n,m,Q,op,u,v,p,q;
ll k;
#define mid (l+(r-l)/2)
namespace InDS{
    int ls[MM],rs[MM],tot,cpos[MM];
    ll val[MM];
    // bool sgn[M];
    il void mdf(int &node,int l,int r,int p,ll v){
        if(!node){
            node=++tot;
            // sgn[node]=true;
            val[node]=v,cpos[node]=p;
            return;
        }
        if(cpos[node]){
            if(cpos[node]==p){
                val[node]=v;
                return;
            }
            // sgn[node]=false;
            int oldp=cpos[node];ll oldv=val[node];
            cpos[node]=0;
            if(oldp<=mid)mdf(ls[node],l,mid,oldp,oldv);
            else mdf(rs[node],mid+1,r,oldp,oldv);
        }
        if(p<=mid)mdf(ls[node],l,mid,p,v);
        else mdf(rs[node],mid+1,r,p,v);
        ll lef=0,rig=0;
        if(ls[node])lef=val[ls[node]];
        if(rs[node])rig=val[rs[node]];
        val[node]=mygcd(lef,rig);
    }
    il ll qryp(int node,int l,int r,int p){
        if(!node)return 0;
        if(l==r){
            return val[node];
        }
        if(cpos[node]){
            if(p==cpos[node]){
                return val[node];
            }
            return 0;
        }
        if(p<=mid)return qryp(ls[node],l,mid,p);
        else return qryp(rs[node],mid+1,r,p);
    }
    il ll qryr(int node,int l,int r,int ql,int qr){
        if(!node)return 0;
        if(ql<=l&&r<=qr){
            return val[node];
        }
        if(cpos[node]){
            if(ql<=cpos[node]&&cpos[node]<=qr){
                return val[node];
            }
            return 0;
        }
        ll res=0;
        if(ql<=mid)res=mygcd(res,qryr(ls[node],l,mid,ql,qr));
        if(mid<qr)res=mygcd(res,qryr(rs[node],mid+1,r,ql,qr));
        return res;
    }
}
namespace OutDS{
    int ls[M],rs[M],toin[M],tot,rt;
    il void mdf(int &node,int l,int r,int x,int y,ll v){
        if(!node)node=++tot;
        if(l==r){
            return InDS::mdf(toin[node],1,V,y,v),void();
        }
        if(x<=mid)mdf(ls[node],l,mid,x,y,v);
        else mdf(rs[node],mid+1,r,x,y,v);
        ll lef=0,rig=0;
        if(ls[node])lef=InDS::qryp(toin[ls[node]],1,V,y);
        if(rs[node])rig=InDS::qryp(toin[rs[node]],1,V,y);
        InDS::mdf(toin[node],1,V,y,mygcd(lef,rig));
    }
    il ll qry(int node,int l,int r,int u,int v,int x,int y){
        if(!node)return 0;
        if(u<=l&&r<=x){
            return InDS::qryr(toin[node],1,V,v,y);
        }
        ll res=0;
        if(u<=mid)res=mygcd(res,qry(ls[node],l,mid,u,v,x,y));
        if(mid<x)res=mygcd(res,qry(rs[node],mid+1,r,u,v,x,y));
        return res;
    }
}

il void Main(){
    cin>>n>>m>>Q;
    for(int i=1;i<=Q;i++){
        cin>>op>>p>>q;
        ++p,++q;
        if(op==1){
            cin>>k;
            OutDS::mdf(OutDS::rt,1,V,p,q,k);
        }else{
            cin>>u>>v;
            ++u,++v;
            if(p>u)swap(p,u);
            if(q>v)swap(q,v);
            cout<<OutDS::qry(OutDS::rt,1,V,p,q,u,v)<<'\n';
        }
    }
}
signed main(){
    ios::sync_with_stdio(false),cin.tie(nullptr);
//    int t;cin>>t;while(t--)
    Main();
    return 0;
}
```
