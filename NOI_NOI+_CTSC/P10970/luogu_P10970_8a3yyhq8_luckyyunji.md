给一个稍微简洁的写法？

思路就是蓝书上的。

先求必经边，记 $f_{u,v}$ 表示 $u$ 到 $v$ 的路径条数。

因为是 DAG，所以一条边 $(u,v)$ 是必经边的条件是 $f_{s,t}=f_{s,u}\times f_{v,t}$。$f_{v,t}$ 实际上就是反图上的 $f_{t,v}$。这样就变为两次在一个 DAG 上求固定起点的 $f$ ，这是容易的。

然后发现 $f$ 很容易很大，需要哈希。

可以选一个漂亮一点的模数，或者双哈希。

---

题目的意思是用两个长度为 $q$ 的区间覆盖一条路径上的任意连续位置，输出未被覆盖到的桥的长度最短距离（如果只覆盖部分，那么另一未覆盖部分仍需计入答案）。

也可以认为是让覆盖的长度更长，浪费的部分最短。

首先肯定就要找一条路径。

贪心最短路径，容易发现最短路径可以保证两个必经边之间的路径也是最短的，即浪费部分最短。

因为接下来更顶点编号无关，所以只用随便的一条最短路就好了。

---

如果只有一个覆盖区间，那么可以直接枚举起点（左端点，最短路径的顶点），用双指针记录，满足条件的计算。

如果实际区间左端点不在图的顶点上，是可以让两个端点同时平移，直到左端点到顶点上，所以直接枚举路径顶点是没问题的。

---

然后再考虑两个区间。

跟求路径数是一个技巧。

正着做一遍，反着做一遍，每个左或右端点存一下答案。

然后枚举分隔点，此时的答案就是分隔点左边最大的加上右边最大的。最后取最大值。

还有一种情况，就是分隔点不在顶点上，且两个区间恰好并在一起，那么可以直接让区间长度限制当成 $2q$，然后当成一个区间做。

---

总结：先求必经边，然后求任一最短路，最后双指针分类讨论。

---

代码不简单，分类讨论是一个很烦的过程，于是可以：

```cpp

int len;
vector<pair<int,bool> > vi;
// vi 从 s 到 t 的边权
// bool 是否是必经边
void work(int qq,int*dp){
    dp[len]=0; // qq 区间长度
    int l=0,r=0,sum=0,res=0;
    while(l<len){
        if(r<l) r=l,sum=0,res=0;
        while(r<len&&sum+vi[r].fi<=qq){
            sum+=vi[r].fi;
            if(vi[r].se) res+=vi[r].fi;
            ++r; // 满足条件的极大区间
        } dp[l]=res;
        if(r!=len&&vi[r].se)
            dp[l]+=qq-sum;
        if(r>l){
            sum-=vi[l].fi;
            if(vi[l].se) res-=vi[l].fi;
        } ++l;
    } Rof(i,len-1,0) // 这里一定要注意取后缀最大值
        dp[i]=max(dp[i],dp[i+1]);
}

```

然后这么用：

```cpp
    work(q,dp1);
    reverse(vi.begin(),vi.end());
    work(q,dp0);
    work(q<<1,dp2);
```
    

给出完整代码：

```cpp

#include <bits/stdc++.h>
using namespace std;

namespace LUCKY{

using ll = long long;
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using PII = pair<int,int>;
#define fi first
#define se second
#define eb emplace_back

constexpr int N=1e5+5;
constexpr int M=2e5+5;
constexpr int P= /* 不告诉你 */ ;
constexpr int INF=1e9;
void Add(int&x,int y){ x+=y; if(x>=P) x-=P; }
int Mul(int x,int y){ return 1ll*x*y%P; }

int n,m,s,t,q,tot;
int pr[N],prid[N];
int dis[N];
int deg0[N],deg1[N];
int cnt0[N],cnt1[N];
int dp0[N],dp1[N],dp2[N];
vector<int> fG[N];
queue<int> Q;

int head[N],nxt[M];
void clr(int*l){ For(i,1,n) l[i]=0; }
struct E{int v,w,tag;}e[M];

void adde(int u,int v,int w){
    nxt[++tot]=head[u],head[u]=tot;
    e[tot]={v,w,false};
} 

int len;
vector<pair<int,bool> > vi;
// vi 从 s 到 t 的边权
// bool 是否是必经边
void work(int qq,int*dp){
    dp[len]=0; // qq 区间长度
    int l=0,r=0,sum=0,res=0;
    while(l<len){
        if(r<l) r=l,sum=0,res=0;
        while(r<len&&sum+vi[r].fi<=qq){
            sum+=vi[r].fi;
            if(vi[r].se) res+=vi[r].fi;
            ++r; // 满足条件的极大区间
        } dp[l]=res;
        if(r!=len&&vi[r].se)
            dp[l]+=qq-sum;
        if(r>l){
            sum-=vi[l].fi;
            if(vi[l].se) res-=vi[l].fi;
        } ++l;
    } Rof(i,len-1,0) // 这里一定要注意取后缀最大值
        dp[i]=max(dp[i],dp[i+1]);
}

void OvO(){
    cin>>n>>m>>s>>t>>q;
    tot=0; ++s,++t;
    For(i,1,n) fG[i].clear();
    clr(deg0); clr(deg1); clr(cnt0); clr(cnt1);
    clr(pr); clr(prid); clr(head);
    For(i,1,n) dis[i]=INF;
    For(i,1,m){
        int u,v,w; cin>>u>>v>>w;
        ++u,++v; // 0-index
        fG[v].eb(u); adde(u,v,w);
        ++deg0[v],++deg1[u];
    } For(i,1,n) if(!deg0[i])
        Q.push(i);
    cnt0[s]=1,dis[s]=0;
    while(Q.size()){ // 拓扑并求最短路
        int u=Q.front(); Q.pop();
        for(int i=head[u];i;i=nxt[i]){
            int v=e[i].v,w=e[i].w;
            Add(cnt0[v],cnt0[u]);
            if(dis[v]>dis[u]+w){
                dis[v]=dis[u]+w;
                pr[v]=u,prid[v]=i; // 记录前驱
            } if(!(--deg0[v]))
                Q.push(v);
        }
    } For(i,1,n) if(!deg1[i])
        Q.push(i);
    cnt1[t]=1;
    while(Q.size()){
        int u=Q.front(); Q.pop();
        for(int v:fG[u]){
            Add(cnt1[v],cnt1[u]);
            if(!(--deg1[v]))
                Q.push(v);
        }
    } if(!cnt0[t]){ // 这里最好还是额外开一个 vis 数组
        cout<<-1<<endl;
        return;
    } int Ans=0;
    For(u,1,n){ // 必经边
        for(int j=head[u];j;j=nxt[j]){
            int v=e[j].v;
            int hsh=Mul(cnt0[u],cnt1[v]);
            if(hsh==cnt0[t])
                e[j].tag=true,
                Ans+=e[j].w;
        }
    } vi.clear(); // 任意一条路径
    for(int i=t;i!=s;i=pr[i]){
        int id=prid[i];
        vi.eb(e[id].w,e[id].tag);
    } len=vi.size(); // 这样求出来本身就是倒序的

    work(q,dp1);
    reverse(vi.begin(),vi.end());
    work(q,dp0);
    work(q<<1,dp2);
    
    int ans=0;
    For(i,0,len) // 两种情况
        ans=max(ans,dp2[i]);
    For(i,1,len-1)
        ans=max(ans,dp0[i]+dp1[len-i]);
    cout<<Ans-ans<<endl;
}

} using LUCKY::OvO;

int main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    int T; cin>>T;
    while(T--) OvO();
    return 0;
}

```
