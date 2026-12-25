# P2764 题解

[题面](https://www.luogu.com.cn/problem/P2764)
## 题意

给定一个 DAG，要求用最少的不相交简单路径覆盖所有点，输出路径和最少路径数。

## 费用流建模

*这是一张图，帮助大家理解后文。

![](https://cdn.luogu.com.cn/upload/image_hosting/dhslwjny.png)

每个点拆成 **入点**和 **出点**，用流量代表一条路径，不妨将“路径条数”转化为“路径起点个数”，费用代表“开辟一个点作为起点，构建一条路径的代价”即 $ 1 $。

**建图方法：**

 - 源点向每个入点连边，容量 $1$，费用 $1$：
   计费的核心，每流 $1$ 次就代表新开了一条路径，费用 $+1$。


 - 每个入点向汇点连边，容量 $1$，费用 $0$：
   费用流会把流跑满，一定不会放着这条边不跑，因此我们这样来约束让流一定会经过每一个点。
 - 源点向每个出点连边，容量 $1$，费用 $0$：
   一条流跑到入点那里就会往汇点方向流走了，但我们希望它能接着向后面的点流，怎么办呢？从源点把等量的流补给出点即可，容易证明这是正确的，这是一个比较经典的套路，比如 [P4043](https://www.luogu.com.cn/problem/P4043) 就用到了这样的思想。

 - 对于每条原图边 $u\to v$，从 $u$ 对应的出点向 $v$ 对应的入点连边，容量 $1$，费用 $0$：
   不难理解，路径可以从 $u$ 延续到 $v$。

然后愉快地跑网络流就可以啦。

## 输出方案

跑完费用流后，在残量网络上找路径跑出的：

- 找到所有 **源点 $\to$ 入点** 有流量的点 $u$，它们对应原图中的点就是每条路径的起点。
- 遍历残量网络，找到所有形如 **出点 $\to$ 入点** 且有流量的边，他们对应原图中的边即为方案中的边。

根据这些信息构建一些链，把这些链上点序列输出即可。


## 代码环节 ^ ^

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 100000;
const ll INF = 1e18;

struct Edge{
    int to;
    ll cap;
    ll cost;
    int rev;
    bool is_rev;
};

vector<Edge>G[N];
int nxt[N];
ll dist[N];
int pre_v[N],pre_e[N];
bool inq[N];

void add_edge(int u,int v,ll cap,ll cost){
    G[u].push_back({v,cap,cost,(int)G[v].size(),false});
    G[v].push_back({u,0,-cost,(int)G[u].size()-1,true});
}

bool spfa(int s,int t){
    fill(dist, dist + N, INF);
    memset(inq,0,sizeof(inq));
    queue<int>q;
    dist[s] = 0;
    inq[s]= true;
    q.push(s);
    while(q.size()){
        int u = q.front();
        q.pop();
        inq[u] = false;
        for(int i = 0;i< G[u].size();i++){
            Edge &e = G[u][i];
            if(e.cap > 0 && dist[e.to] > dist[u] + e.cost){
                dist[e.to] = dist[u] + e.cost;
                pre_v[e.to] = u;
                pre_e[e.to] = i;
                if(!inq[e.to]){
                    inq[e.to] = true;
                    q.push(e.to);
                }
            }
        }
    }
    return dist[t] != INF;
}
//最大流量，最小费用
pair<ll,ll>min_cost_flow(int s,int t){
    ll flow = 0;
    ll cost = 0;
    while(spfa(s,t)){
        ll f = INF;
        for(int v = t;v != s;v = pre_v[v]){
            f = min(f,G[pre_v[v]][pre_e[v]].cap);
        }
        for(int v = t;v != s;v = pre_v[v]){
            Edge &e = G[pre_v[v]][pre_e[v]];
            e.cap -= f;
            G[v][e.rev].cap += f;
        }
        flow += f;
        cost += f * dist[t];
    }
    return {flow,cost};
}

int in[N];
int out[N];
int in_id[N];
int out_id[N];

int n,m;
int u,v;

bool vis[N];
void find_edges(){
    for(int u = 1;u<=n;u++){
        nxt[u] = -1;
        for(auto e : G[out[u]]){
            if (e.is_rev) continue;
            if (e.cap > 0) continue;
            if(in_id[e.to]){
                nxt[u] = in_id[e.to];
                break;
            }
        }
    }
}
void dfs(int u){
    cout<<u<<' ';
    if(nxt[u] == -1)return;
    dfs(nxt[u]);
}


int main(){

    cin>>n>>m;
    int s = 1;
    int t = 2;
    int tmp = 3;
    add_edge(s,tmp,INF,1);
    int cnt = 3;
    for(int i = 1;i<=n;i++){
        in[i] = ++cnt;
        in_id[in[i]] = i;
        out[i] = ++cnt;
        out_id[out[i]] = i;
        add_edge(tmp,in[i],1,0);
        add_edge(in[i],t,1,0);
        add_edge(s,out[i],1,0);
    }
    for(int i = 1;i<=m;i++){
        cin>>u>>v;
        add_edge(out[u],in[v],1,0);
    }
    pair<ll,ll>ans = min_cost_flow(s,t);
    vector<int>starts;
    for(auto e : G[tmp]){
        if(G[e.to][e.rev].cap != 0 && !e.is_rev){
            starts.push_back(in_id[e.to]);           
        }
    }
    find_edges();
    for(auto st : starts){
        dfs(st);
        cout<<""<<endl;
    }
    cout<<ans.second;

}

```
