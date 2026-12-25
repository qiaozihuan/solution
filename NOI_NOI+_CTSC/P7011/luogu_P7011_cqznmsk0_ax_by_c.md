exchange argument on tree，常见的是要求一个树上的最优拓扑序。

考虑不要求拓扑序怎么做，假设已经根据邻项交换贪心编出一个排序规则。

考虑从下往上合并出答案，将答案表述为：有若干个块，每个块内连续选，块间按整块信息排序。

在树上 dfs 并将儿子归并，插入这个点时若存在儿子信息排在其前面，则直接合并这个信息。

到无法合并时直接插入即可。正确性证明不难，也有其他的方法。

最后处理到根节点时取出所有块，整个过程只需要实现信息合并以及可并堆。

推荐题目：

- https://www.luogu.com.cn/problem/AT_agc023_f

- https://www.luogu.com.cn/problem/P7011

- https://www.luogu.com.cn/problem/P15750

## P7011 [CERC2013] Escape

简单讲一下本题做法。考虑给终点下方挂一个 $+\infty$，转化为能否活着走完整棵树。

即求走完整棵树的最优拓扑序。将信息描述为 $(x,y)$，表示先扣 $x$ 滴血再回 $y$ 滴血，合并是简单的。

根据 https://www.luogu.com.cn/problem/P4025 的解法得到以下排序规则：

- $x\le y$ 排在 $x>y$ 的前面。（比较显然）

- $x\le y$ 按照 $x$ 从小到大排。（比较显然）

- $x>y$ 按照 $y$ 从大到小排。（时光倒流转化为上面那个）

直接用可并堆实现前文所述方法即可，时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int qwp=r,i=l;i<=qwp;i++)
#define per(i,r,l) for(int qwp=l,i=r;i>=qwp;i--)
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define pb push_back
#define fir first
#define sec second
using namespace std;
using ll=long long;using pii=pair<ll,ll>;
constexpr ll llinf=3e18;constexpr int N=2e5+5;
mt19937 rng(TIME);
inline pii operator + (const pii &x,const pii &y){
    const ll p=max(x.fir,x.fir-x.sec+y.fir),q=x.sec-x.fir+y.sec-y.fir;
    return {p,p+q};
}
inline bool operator < (const pii &x,const pii &y){
    const bool X=x.fir>x.sec,Y=y.fir>y.sec;
    if(!X&&!Y)return x.fir<y.fir;
    if(X&&Y)return x.sec>y.sec;
    return X<Y;
}
struct DS1{
    struct node{pii val;int ls,rs;}tr[N];int rt[N],idx;
    inline void Init(int n){idx=0,fill(rt+1,rt+n+1,0);}
    inline int newnd(pii z){tr[++idx]={z,0,0};return idx;}
    int meg(int x,int y){
        if(!x||!y)return x|y;if(tr[y].val<tr[x].val)swap(x,y);
        if(rng()&1)swap(tr[x].ls,tr[x].rs);tr[x].ls=meg(tr[x].ls,y);return x;
    }
    inline void push(int i,pii z){rt[i]=meg(rt[i],newnd(z));}
    inline pii top(int i){return tr[rt[i]].val;}
    inline void pop(int i){rt[i]=meg(tr[rt[i]].ls,tr[rt[i]].rs);}
    inline bool empty(int i){return !rt[i];}
    inline void merge(int x,int y){rt[x]=meg(rt[x],rt[y]);}
}pq;
int n,T,a[N];vector<int>g[N];
void dfs(int u,int pre){
    for(auto v:g[u])if(v!=pre)dfs(v,u),pq.merge(u,v);
    pii cur=a[u]>=0?pii{0,a[u]}:pii{-a[u],0};if(u==T)cur.sec+=llinf;
    while(!pq.empty(u)&&pq.top(u)<cur)cur=cur+pq.top(u),pq.pop(u);pq.push(u,cur);
}
void slv(){
    cin>>n>>T;rep(i,1,n)cin>>a[i],g[i]={};
    rep(i,1,n-1){int x,y;cin>>x>>y;g[x].pb(y),g[y].pb(x);}
    pq.Init(n),dfs(1,0);for(ll h=0;!pq.empty(1);pq.pop(1)){
        if((h-=pq.top(1).fir)<0)return cout<<"trapped\n",void();
        h+=pq.top(1).sec;
    }
    cout<<"escaped\n";
}
int main(){
    // freopen("A.in","r",stdin)-freopen("A.out","w",stdout);
    cin.tie(0)->sync_with_stdio(0);
    int T;cin>>T;while(T--)slv();
    return 0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static A.cpp -o %;size %;time ./%
*/
```
