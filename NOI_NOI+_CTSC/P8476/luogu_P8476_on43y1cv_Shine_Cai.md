## 思路：

看完题面后，发现有一些 $O(nV)$ 和 $O(n^2)$ 的部分分，明示动态规划。

对于当前填的数 $b_i$，填数的限制条件为序列 ${b}$ 单调不增，所以我们只关心上一次填的数 $b_{i-1}$，所以我们只需要在 DP 状态中加入当前填的数即可。

设 $g_{i,j}$ 为考虑已经构造完了前 $i$ 个数，且当前位置 $b_i$ 填 $j$ 的最大贡献。

那么我们就有了一个朴素的状态转移方程式：
$$
g_{i,j}=\min_{k=j}^{V}g_{i-1,k}+f(j,a_i)
$$
从后往前枚举 $j$ 即可获得 $O(n^2)$ 的复杂度。

考虑减少转移状态，注意到我们的限制条件为 $b_i$ 单调不升。

若 $b_i>a_i$，必然是为了让后面某些 $j$ 的 $b_j-a_j$ 尽量小并且不会使得 $b_j<a_j$，而 $b_j-a_j$ 最小可以为 $0$，所以这会使 $b_i=b_j=a_j$。

若 $b_i<a_i$，则必然是由于前面的某些 $j$ 的 $b_j$ 已经等于 $b_i$ 了，为了使这些 $b_j-a_j$ 尽量小，才来牺牲这个代价 $C$，而 $b_j-a_j$ 最小可以为 $0$，那么 $a_j=b_j=b_i$。

除去上面两种情况，只剩 $b_i=a_i$。

所以 ${b}$ 序列中的值一定都会从序列 ${a}$ 中来获取。

我们的权值只需要从小到大枚举 $a_i$ 了，将其排序去重之后离散化即可，注意把原数组也存下来，不然你会由于空间访问不连续使得常数非常大！

在离散化之后，我们的复杂度变为了 $O(n\times\min\{n,V\})$。

考虑进一步优化，将上面那个式子拆开。
$$
g_{i,j}=\begin{cases}
\min_{k=j}^V g_{i-1,k}+C,j<a_i\\
\min_{k=j}^V g_{i-1,k}+j-a_i,j\geq a_i\\
\end{cases}
$$
观察转移式，发现对于 $j<a_i$，我们实际上只是对后缀 $\min$ 进行区间加便可得到下一维的式子，而对于 $j\geq a_i$，我们实际上只是对区间上的所有数加了相应的 $j$，并区间减去 $a_i$，上面这些操作都很好用线段树维护，可是快速把一个序列变成他的后缀 $\min$ 我们似乎却很难做到？

继续发掘这个转移式的性质，发现在转移后，对于 $j<a_i$，$g_{i,j}$，$C$ 为常数，$\min$ 区间变小意味着其值变大，一定会是一个单调不降的序列；而对于$j\geq a_i$，$g_{i,j}$ ，$j$ 也是单调递增，$a_i$ 为常数，也是一个单调递增的序列。

那么我们求后缀 $\min$ 就很好进行操作了，上面可以发现以 $a_i$ 为断点，这是一个由两个单调不降序列组成的序列，后缀 $\min$ 只要我们对前面那一段序列的后面几位大于 $g_{a_i}$ 的数进行区间覆盖即可。

线段树上二分求出哪一段区间需要区间覆盖，然后再进行覆盖即可，这里可以先把 $[1,R-1]$ 这段区间上的线段树结点提取出来，然后再对这些单个节点进行线段树上二分，存下每个节点的左右端点上的值，这样做即为单 $\log n$。

再说一下怎么让所有数加上相应的 $j$，只要将离散化后的数组存起来，在单点查询的时候打个标记，将左右端点加上对应的值即可。

然后我们就把这道题做完了，线段树实现起来有点复杂，尤其是进行了离散化和线段树上的一堆操作。

## 代码：
```cpp
#include<bits/stdc++.h>
#define mid (l+(r-l>>1))
#define ls (mid<<1)
#define rs (ls|1)
#define int long long
using namespace std;
const int N=1e6+5,V=1e9+5,inf=1e18+5;
int n,m,C,a[N],b[N],ans,g[N],c[N];
int L,R,I,K;
struct node{int l,r,id;};
vector<node>vec;
inline int calc(int x,int y){return x>=y?x-y:C;}
struct Tree{int w,rw,f1,f2=-1,f3;}tr[N<<1];
inline void chg1(int id,int w)
{tr[id].f1+=w;tr[id].w+=w,tr[id].rw+=w;}
inline void chg2(int id,int w)
{tr[id].f1=tr[id].f3=0,tr[id].rw=tr[id].w=tr[id].f2=w;}
inline void chg3(int id,int w,int l,int r)
{tr[id].f3+=w,tr[id].w+=w*b[l],tr[id].rw+=w*b[r];}
inline void pushdown(int l,int r,int id){
    int w1=tr[id].f1,w2=tr[id].f2,w3=tr[id].f3;
    if(w2+1)chg2(ls,w2),chg2(rs,w2),tr[id].f2=-1;
    if(w1)chg1(ls,w1),chg1(rs,w1),tr[id].f1=0;
    if(w3)chg3(ls,w3,l,mid),chg3(rs,w3,mid+1,r),tr[id].f3=0;
}
inline void upd1(int l,int r,int id){
    if(L<=l&&r<=R)return chg1(id,K);
    pushdown(l,r,id);
    if(L<=mid)upd1(l,mid,ls);
    if(mid<R)upd1(mid+1,r,rs);
    tr[id].w=tr[ls].w;
    tr[id].rw=tr[rs].rw;
}
inline void upd2(int l,int r,int id){
    if(L<=l&&r<=R)return chg2(id,K);
    pushdown(l,r,id);
    if(L<=mid)upd2(l,mid,ls);
    if(mid<R)upd2(mid+1,r,rs);
    tr[id].w=tr[ls].w;
    tr[id].rw=tr[rs].rw;
}
inline void upd3(int l,int r,int id){
    if(L<=l&&r<=R)return chg3(id,1,l,r);
    pushdown(l,r,id);
    if(L<=mid)upd3(l,mid,ls);
    if(mid<R)upd3(mid+1,r,rs);
    tr[id].w=tr[ls].w;
    tr[id].rw=tr[rs].rw;
}
inline int qry(int l,int r,int id){
    if(l==r)return tr[id].w;pushdown(l,r,id);
    return (mid<I?qry(mid+1,r,rs):qry(l,mid,ls));
}
inline void qry2(int l,int r,int id){
    if(l==r)return;
    if(K<=tr[id].w){L=min(L,l);return;}
    pushdown(l,r,id);
    if(K>=tr[rs].w)qry2(mid+1,r,rs);
    else L=min(L,mid+1),qry2(l,mid,ls);
    tr[id].w=tr[ls].w;
    tr[id].rw=tr[rs].rw;
}
inline void find(int l,int r,int id){
    if(L<=l&&r<=R){vec.push_back({l,r,id});return;}
    pushdown(l,r,id);
    if(mid<R)find(mid+1,r,rs);
    if(L<=mid)find(l,mid,ls);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>C;ans=inf;
    for(int i=1; i<=n; ++i)
        cin>>a[i],c[i]=b[i]=a[i];
    sort(b+1,b+1+n);
    m=unique(b+1,b+1+n)-b-1;
    for(int i=1; i<=n; ++i)
        a[i]=lower_bound(b+1,b+1+m,a[i])-b;
    for(int i=1; i<=n; ++i){
        L=1,R=a[i]-1,K=C;if(R)upd1(1,m,1);
        L=a[i],R=m,upd3(1,m,1);
        K=-c[i],upd1(1,m,1);
        I=a[i],K=qry(1,m,1);
        L=1,R=a[i]-1;if(R)find(1,m,1);L=V;
        for(auto u:vec){
            if(tr[u.id].rw<=K)break;
            if(tr[u.id].w<=K){qry2(u.l,u.r,u.id);break;}
            L=min(L,u.l);
        }
        if(L<=R)upd2(1,m,1);vec.clear();
    }
    for(I=1; I<=m; ++I)
        ans=min(ans,qry(1,m,1));
    cout<<ans;
    return 0;
}
```
