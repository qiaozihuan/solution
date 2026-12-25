### 题意：
给定一棵 $N$ 个点的带权树，$Q$ 次询问。每次警察从 $P$ 出发速度为 $v_1$，小偷从 $T$ 出发速度为 $v_2$，两人都采用最优策略（警察尽快抓，小偷尽量拖），求抓住所需时间，输出分数形式。

### 题目分析：

首先一个关键观察：**小偷不会在路径上乱跑，他只有两个选择**——沿着 $P \to T$ 的路径往远离警察的方向跑；或者跑到某个点后拐进一个“不经过警察来路”的最长分支里拖延。

于是对于每个点 $x$，我们预处理出：从 $x$ 出发的**最长距离** `maxdis[x]`、**次长距离** `sedis[x]`，以及它们对应的方向 `maxp[x]`、`sep[x]`。当警察沿路径追到 $x$，来路方向是 $b$ 时，小偷能拖延的最长距离就是：

$$
di=
\begin{cases}
sedis[x], & maxp[x]=b\\
maxdis[x], & \text{otherwise}
\end{cases}
$$

即最长方向不能是来路，否则用次长。这部分用两次 DFS 完成：`dfs3` 自底向上求子树方向，`dfs4` 换根补父亲方向。然后路径 $P \to T$ 用树链剖分拆成 $O(\log N)$ 段重链，每段 `dfn` 连续可以方便二分。分两种情况讨论：

**情况一：$v_1 \le v_2$（警察不比小偷快）**。小偷一定会在某处拐分支，一定跑到叶子节点才被抓住。由于越靠近警察选择越多，我们沿路径找第一个满足 $\frac{d_1}{v_1} > \frac{d_2}{v_2}$ 的点（即警察到达时间晚于小偷），这个点就是拐弯点，答案

$$\frac{d_1+di}{v_1}$$

**情况二：$v_1 > v_2$（警察更快）**。小偷会在“继续沿路径跑最终被追上”和“拐分支拖延”中选更久的。定义 `check(x)`：比较分支时间

$$t_1=\frac{d_1+di}{v_1}$$

和路径相遇时间

$$t_2=\frac{d_1-d_2}{v_1-v_2}$$

找分界点二分，最后两者取 $\max$。

注意细节：`up` 段 `dfn` 是递减的（深点在左），二分写 `while(l>=r)`；`down` 段 `dfn` 递增，二分写 `while(l<=r)`。分界点前一个点要记录 `last`，因为它可能就是答案点。

由于每次最多一次二分，时间复杂度 $O(N+Q\log N)$。

### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=1e5+10;
inline ll read(){
    ll w=0,f=1;
    char ch=getchar();
    while(ch<'0' || '9'<ch){
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while('0'<=ch && ch<='9'){
        w=(w<<3)+(w<<1)+(ch^48);
        ch=getchar();
    }
    return w*f;
}
inline void write(ll x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>=10) write(x/10);
    putchar(x%10+'0');
}
vector<pair<int,ll>> g[N];
int son[N],dfn[N],siz[N],dep[N],top[N],f[N],id[N],cnt=0;
ll dis[N],maxdis[N],sedis[N];
int maxp[N],sep[N];
inline void dfs1(int now,int fa){
    if(fa!=-1) dep[now]=dep[fa]+1;
    siz[now]=1;
    f[now]=fa;
    for(auto e:g[now]){
        int to=e.first;ll w=e.second;
        if(to==fa) continue;
        dis[to]=dis[now]+w;
        dfs1(to,now);
        siz[now]+=siz[to];
        if(son[now]==0 || siz[to]>siz[son[now]]) son[now]=to;
    }
}
inline void dfs2(int now,int fa,int tp){
    dfn[now]=++cnt;
    id[cnt]=now;
    top[now]=tp;
    if(son[now]) dfs2(son[now],now,tp);
    for(auto e:g[now]){
        int to=e.first;
        if(to==fa || to==son[now]) continue;
        dfs2(to,now,to);
    }
}
inline void update(int now,ll d,int c){//c是从now走向的邻点，d是能走的距离
    if(d>maxdis[now]){
        sedis[now]=maxdis[now];sep[now]=maxp[now];
        maxdis[now]=d;maxp[now]=c;
    }else if(d>sedis[now]){
        sedis[now]=d;sep[now]=c;
    }
}
inline void dfs3(int now,int fa){//求每个子树的最长距离
    for(auto e:g[now]){
        int to=e.first;ll w=e.second;
        if(to==fa) continue;
        dfs3(to,now);
        update(now,maxdis[to]+w,to);
    }
}
inline void dfs4(int now,int fa,ll d){//换根，补父亲方向，d表示从父亲方向过来到now的最长距离
    if(fa!=-1) update(now,d,fa);
    for(auto e:g[now]){
        int to=e.first;ll w=e.second;
        if(to==fa) continue;
        dfs4(to,now,max(d,maxp[now]!=to?maxdis[now]:sedis[now])+w);
    }
}
inline bool check(int now,int b,ll d1,ll d2,ll v1,ll v2){//v1>v2时二分函数min值的check
    ll di=(maxp[now]==b?sedis[now]:maxdis[now]);
    return (1.0*di+1.0*d1)/(1.0*v1)<(1.0*d1-1.0*d2)/(1.0*(v1-v2));
}
inline array<ll,2> query(int P,int T,ll v1,ll v2){//计算答案
    //树剖拆路径
    vector<pair<int,int>> up,down;
    ll d=0,lca=0,u=P,v=T;
    while(top[u]!=top[v]){
        int tu=top[u],tv=top[v];
        if(dep[tu]>dep[tv]){
            up.push_back({dfn[u],dfn[tu]});
            u=f[tu];
        }else{
            down.push_back({dfn[top[v]],dfn[v]});
            v=f[tv];
        }
    }
    if(dep[u]<dep[v]) lca=u,down.push_back({dfn[u],dfn[v]});
    else lca=v,up.push_back({dfn[u],dfn[v]});
    d=dis[P]+dis[T]-dis[lca]*2;//P到T的总路长
    reverse(down.begin(),down.end());
    if(v1<=v2){//小偷更快在叶子节点处被抓，二分找最上面不会在半路相遇的点
        int last=P;
        for(auto li:up){
            int now=id[li.second],b=(li.second==li.first?last:id[li.second+1]);//b为P来的方向
            ll d1=dis[P]-dis[now],d2=d-d1;
            if((1.0*d1)/(1.0*v1)<=(1.0*d2)/(1.0*v2)) {last=now;continue;}
            int l=li.first,r=li.second,res=li.second;
            while(l>=r){
                int mid=(l+r+1)>>1;
                int now=id[mid];
                ll d1=dis[P]-dis[now],d2=d-d1;
                if((1.0*d1)/(1.0*v1)>(1.0*d2)/(1.0*v2)) res=mid,r=mid+1;
                else l=mid-1;
            }
            now=id[res],b=(res==li.first?last:id[res+1]);
            d1=dis[P]-dis[now],d2=d-d1;
            ll di=(maxp[now]==b?sedis[now]:maxdis[now]);
            return {d1+di,v1};
        }
        for(auto li:down){
            int now=id[li.second],b=(li.second==li.first?last:id[li.second-1]);//b为P来的方向
            ll d2=dis[T]-dis[now],d1=d-d2;
            if((1.0*d1)/(1.0*v1)<=(1.0*d2)/(1.0*v2)) {last=now;continue;}
            int l=li.first,r=li.second,res=li.second;
            while(l<=r){
                int mid=(l+r)>>1;
                int now=id[mid];
                ll d2=dis[T]-dis[now],d1=d-d2;
                if((1.0*d1)/(1.0*v1)>(1.0*d2)/(1.0*v2)) res=mid,r=mid-1;
                else l=mid+1;
            }
            now=id[res],b=(res==li.first?last:id[res-1]);
            d2=dis[T]-dis[now],d1=d-d2;
            ll di=(maxp[now]==b?sedis[now]:maxdis[now]);
            return {d1+di,v1};
        }
    }else{
        int last=P;
        ll dl1=0,dl2=0;
        for(auto li:up){
            int now=id[li.second],b=(li.first==li.second?last:id[li.second+1]);
            ll d1=dis[P]-dis[now],d2=d-d1;
            if(!check(now,b,d1,d2,v1,v2)){last=now;dl1=d1,dl2=d2;continue;}
            int l=li.first,r=li.second,res=li.second;
            while(l>=r){
                int mid=(l+r+1)>>1;
                int now=id[mid],b=(mid==li.first?last:id[mid+1]);
                ll d1=dis[P]-dis[now],d2=d-d1;
                if(check(now,b,d1,d2,v1,v2)) res=mid,r=mid+1;
                else l=mid-1;
            }
            now=id[res],b=(res==li.first?last:id[res+1]);
            if(b!=last){dl1=dis[P]-dis[b],dl2=d-dl1;}
            d1=dis[P]-dis[now],d2=d-d1;
            ll di=(maxp[now]==b?sedis[now]:maxdis[now]);
            double res1=(1.0*di+1.0*d1)/(1.0*v1);
            double res2=(1.0*dl1-1.0*dl2)/(1.0*(v1-v2));
            if(res1>res2) return {di+d1,v1};
            else return {dl1-dl2,v1-v2};
        }
        for(auto li:down){
            int now=id[li.second],b=(li.first==li.second?last:id[li.second-1]);
            ll d2=dis[T]-dis[now],d1=d-d2;
            if(!check(now,b,d1,d2,v1,v2)){last=now;dl1=d1,dl2=d2;continue;}
            int l=li.first,r=li.second,res=li.second;
            while(l<=r){
                int mid=(l+r)>>1;
                int now=id[mid],b=(mid==li.first?last:id[mid-1]);
                ll d2=dis[T]-dis[now],d1=d-d2;
                if(check(now,b,d1,d2,v1,v2)) res=mid,r=mid-1;
                else l=mid+1;
            }
            now=id[res],b=(res==li.first?last:id[res-1]);
            if(b!=last){dl2=dis[T]-dis[b],dl1=d-dl2;}
            d2=dis[T]-dis[now],d1=d-d2;
            ll di=(maxp[now]==b?sedis[now]:maxdis[now]);
            double res1=(1.0*di+1.0*d1)/(1.0*v1);
            double res2=(1.0*dl1-1.0*dl2)/(1.0*(v1-v2));
            if(res1>res2) return {di+d1,v1};
            else return {dl1-dl2,v1-v2};
        }
        return {d,v1-v2};
    }
    return {-1,-1};
}
std::vector<std::array<long long, 2>> police_thief(std::vector<int> A, std::vector<int> B, std::vector<int> D, std::vector<int> P, std::vector<int> V1, std::vector<int> T, std::vector<int> V2){
    int n=A.size()+1,q=P.size();
    for(int i=0;i<n-1;i++){
        g[A[i]].push_back({B[i],D[i]});
        g[B[i]].push_back({A[i],D[i]});
    }       
    dfs1(0,-1);dfs2(0,-1,0);dfs3(0,-1);dfs4(0,-1,0);
    vector<array<ll,2>> C(q);
    for(int i=0;i<q;i++) C[i]=query(P[i],T[i],V1[i],V2[i]);
    return C;
}

signed main(){
    cin.tie(0);cout.tie(0);
    int n=read(),q=read();
    vector<int> A(n-1),B(n-1),D(n-1),P(q),T(q),V1(q),V2(q);
    for(int i=0;i<n-1;i++) A[i]=read(),B[i]=read(),D[i]=read();
    for(int i=0;i<q;i++) P[i]=read(),V1[i]=read(),T[i]=read(),V2[i]=read();
    auto res=police_thief(A,B,D,P,V1,T,V2);
    for(auto now:res){
        ll gcd=__gcd(now[0],now[1]);
        write(now[0]/gcd);putchar(' ');write(now[1]/gcd);
        putchar('\n');
    }
    return 0;
}
```
