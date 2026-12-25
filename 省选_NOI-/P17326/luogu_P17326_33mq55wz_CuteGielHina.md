先不考虑药水，容易发现这就是一个二分图最大匹配问题。

不过加进来了后就有点难办，因为要处理的信息变多了，但是看到这个 $n,m,k \le 500$ 的数据范围，对下脑电波可以想到网络流。

先把普通网络流跑二分图最大匹配的模型建出来，设源点为 $s$，汇点为 $t$，英雄节点 $h_1,\dots,h_n$，怪物节点 $M_1,\dots,M_m$：

- 从源点 $s$ 向每个英雄 $h_i$ 连一条容量为 $1$ 的边，表示每个英雄最多只能杀死一只怪物。
- 若英雄 $i$ 能杀死怪物 $j$，则从 $h_i$ 向怪物节点 $M_j$ 连容量为 $1$ 的边。
- 从每个怪物 $M_j$ 向汇点 $t$ 连容量为 $1$ 的边，保证每只怪物最多被击杀一次。

建完图后 $s$ 到 $t$ 的最大流就是不考虑药水时的最大匹配数。

然后考虑怎么处理药水。注意到药水的作用可以看作在基础匹配之外，额外提供 $k$ 次再杀一只的机会，但每个英雄最多只能获得一次额外机会。

引入一个药水节点 $p$：

1. 从 $s$ 向 $p$ 连容量为 $k$ 的边，限制药水总瓶数。
2. 从 $p$ 向每个英雄 $h_i$ 连容量为 $1$ 的边，表示每位英雄最多只能通过药水获得一次额外击杀能力。
3. 保留 $s \rightarrow h_i$ 容量为 $1$ 的边。

其余边保持不变：英雄到怪物容量 $1$，怪物到汇点容量 $1$。

这个建完的图就符合了所有约束。在上面跑最大流，得到的结果就是答案。

:::info[证明]
 - 每个英雄节点 $h_i$ 的入边有两条：一条来自 $s$ 和一条来自 $p$。由于 $p \rightarrow h_i$ 容量为 $1$，所以最多只能获得一份药水流量。

 - $s \rightarrow p$ 容量为 $k$，保证了全局药水使用不超过 $k$ 瓶。

 - 英雄 $h_i$ 到怪物 $M_j$ 的边容量为 $1$，代表一种击杀关系。

 - 怪物 $M_j \rightarrow t$ 容量为 $1$，确保每只怪物最多被选一次。

 - 整个网络所有边容量均为整数，最大流必然对应一个整数解，即一个合法的击杀方案。
:::

节点数大概 $\Omicron(n+m)$，边数大概 $\Omicron(n+m+\sum t_i)$，经实践 Dinic 跑得飞快。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define BUF 1<<20
#define IL inline
#define ll long long
#define ri register int
#define F(i,a,b) for(ri i=a;i<=b;i++)
#define FF(i,a,b) for(ri i=b;i>=a;i--)
#define u64 uint64_t
#define ull unsigned long long
#define i128 __int128
#define vec vector
#define vi vector<int>
#define vll vector<ll>
#define vb vector<bool>
#define prq priority_queue
#define pii pair<int,int>
#define pill pair<int,ll>
#define plli pair<ll,int>
#define um unordered_map
#define mii map<int,int>
#define us unordered_set
#define pb(x) push_back(x)
#define fi first
#define se second
#define fr() front()
#define bk() back()
#define beg() begin()
#define Fill(a,b) memset(a,b,sizeof(a))
#define space putchar(' ')
#define Endl putchar('\n')
using namespace std;
const int N=1e6+5;
const int INF=0x3f3f3f3f;
const double eps=1e-9;
char buf[BUF],*p1=buf,*p2=buf;
#define getchar_unlocked()((p1==p2)&&(p2=(p1=buf)+fread(buf,1,BUF,stdin),p1==p2)?EOF:*p1++)
struct Edge{
    int to,cap,rev;
};
int lev[N],ite[N],n,m,T,s=1,p=2,st=3,t,k,ans,t1,m1;
vec<Edge> g[N];
IL void add_edge(int u,int v,int cap){
    g[u].push_back({v,cap,(int)g[v].size()});
    g[v].push_back({u,0,(int)g[u].size()-1});
}
IL void bfs(int s){
    Fill(lev,-1);
    queue<int> q;
    lev[s]=0;
    q.push(s);
    while(!q.empty()){
        int v=q.fr();
        q.pop();
        for(auto &e:g[v]){
            if(e.cap>0&&lev[e.to]<0){
                lev[e.to]=lev[v]+1;
                q.push(e.to);
            }
        }
    }
}
IL int dfs(int v,int t,int f){
    if(v==t) return f;
    for(int &i=ite[v];i<(int)g[v].size();i++){
        Edge &e=g[v][i];
        if(e.cap>0&&lev[v]<lev[e.to]){
            int d=dfs(e.to,t,min(f,e.cap));
            if(d>0){
                e.cap-=d;
                g[e.to][e.rev].cap+=d;
                return d;
            }
        }
    }
    return 0;
}
IL int mf(int s,int t){
    int flc=0;
    while(1){
        bfs(s);
        if(lev[t]<0) return flc;
        Fill(ite,0);
        while(1){
            int f=dfs(s,t,INF);
            if(!f) break;
            flc+=f;
        }
    }
}
IL int read(){
    int k=0,f=1;
    char c=getchar_unlocked();
    while(c<'0'||c>'9'){
        if(c=='-') f=-1;
        c=getchar_unlocked();
    }
    while(c>='0'&&c<='9') k=k*10+c-'0',c=getchar_unlocked();
    return k*f;
}

IL void write(int x){
    if(x<0) putchar('-'),x=-x;
    if(x<10) putchar(x+'0');
    else write(x/10),putchar(x%10+'0');
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
//  freopen(".in","r",stdin);
//  freopen(".out","w",stdout);
    n=read(),m=read(),k=read();
    int ms=st+n,T=ms+m;
    add_edge(s,p,k);
    F(i,1,n){
        int id=st+i-1;
        add_edge(s,id,1);
        add_edge(p,id,1);
    }
    F(i,1,n){
        t1=read();
        int h=st+i-1;
        while(t1--){
            m1=read();
            int mst=ms+m1-1;
            add_edge(h,mst,1);
        }
    }
    F(i,1,m){
        int mst=ms+i-1;
        add_edge(mst,T,1);
    }
    ans=mf(s,T);
    write(ans);
    return 0;
}
```
:::
