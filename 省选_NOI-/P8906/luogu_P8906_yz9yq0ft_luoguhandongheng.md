感觉这道题和 [CSPS2022T1](https://www.luogu.com.cn/problem/P8817) 有点像。正解做法都是拆开来拼，只不过这道题允许经过重复的点，所以 $K$ 被加强到了 $8$（前者固定经过 $4$ 个不同的点。）

显然正过来删边肯定不如倒过来加边容易，故以下讨论均在加边的情况下。

先来说正解，再来说我的~~乱搞~~做法。

### 正解

首先，经过 $K$ 条边的最短路很容易让人想到矩阵乘法，可是不断加边的时候如果每次都重跑一边 $O(N^3 \log K)$ 的矩阵快速幂肯定会爆炸。

关注到，$K \le 2$ 时，最短路矩阵是好维护的。记$K=k$ 时的最短路矩阵为 $dis_k$。$K = 1$ 时，如果加入一条边 $u\to v$，边权为 $w$。直接 ${dis_1}_{u,v} \gets w$ 即可。定义广义矩阵乘法 $G=A \times B \iff G_{i,j}=\min_{k=1}^{k\le n}(A_{i,k}+B_{k,j})$，则 $dis_2 = dis_1 \times dis_1$。改变 ${dis_1}_{u,v} $ 只影响 $dis_2$ 中的第 $u$ 行和第 $v$ 列。具体地，${dis_2}_{u,k} \gets \min({dis_2}_{u,k},{dis_1}_{u,v}+{dis_1}_{v,k})$，${dis_2}_{k,v} \gets \min({dis_2}_{k,v},{dis_1}_{k,u}+{dis_1}_{u,v})$。由于 $1\le k \le n $，所以每次加边时只需要 $O(N)$ 来维护 $K\le 2$ 时的全源最短路。

接下来考虑查询对象 $1 \to N$ 经过 $K$ 条边的最短路 $L_K$。如果我们能维护 $F_{i,k}$ 表示 $1 \to i$ 经过 $k$ 条边的最短路和 $f_{i,k}$ 表示 $i\to N$ 经过 $k$ 条边的最短路。那么 $L_K = \min_{i=1}^{i\le n}(F_{i,\lfloor {K\over 2}\rfloor}+f_{i,\lceil {K\over 2}\rceil},f_{i,\lfloor {K\over 2}\rfloor}+F_{i,\lceil {K\over 2}\rceil})$。

考虑维护 $F_{i,k}$ 和 $f_{i,k}$。由于 $K\le 8$，只需维护 $k \le 4$ 的情况即可。$F_{i,k}$ 与 $f_{i,k}$ 是对称的，接下来只讨论 $F_{i,k}$。

如加入一条边 $u\to v $，边权为 $w$。

1. 对于 $F_{i,1}$ 和 $F_{i,2}$：

由于上面已经维护了 $dis$，只需要 $F_{i,1} \gets {dis_1}_{1,i},F_{i,2} \gets {dis_2}_{1,i}$ 即可。

2. 对于 $F_{i,3}$：

$F_{i,3} \gets \min(F_{u,1}+w+{dis_1}_{v,i},F_{i,3 })$

$\text{if} \ u=1 \ \text{then } F_{i,3} \gets \min(w+{dis_2}_{v,i},F_{i,3})$  

$F_{v,3} \gets \min(F_{v,3},F_{u,2}+w)$  

3. 对于 $F_{i,4}$：

$F_{i,4} \gets \min(F_{u,1} + w + {dis_2}_{v,i} , F_{u,2} + w + {dis_1}_{v,i},F_{i,4})$

$\text{if} \ u=1 \ \text{then } F_{i,4} \gets \min_{j=1}^{j\le n}(w+{dis_2}_{v,j}+{dis_1}_{j,i},F_{i,4})$

$F_{v,4} \gets \min(F_{v,4},F_{u,3}+w)$

还是挺好懂的吧。

算一下复杂度，对于 $u\ne 1$ 时，每次维护是 $O(N)$ 的，对于 $u = 1$ 时，每次维护是 $O(N^2)$ 的。

总复杂度 $N(N-1)\times O(N) + N \times O(N^2)=O(N^3)$。

贴个代码。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=305;
ll dis[3][N][N],F[5][N],f[5][N];
int w[N][N],n,k;
void chmin(ll &a,ll b){
    a=min(a,b);
}
void adde(int u,int v){
    chmin(dis[1][u][v],w[u][v]);
    for(int k=1;k<=n;++k){
        chmin(dis[2][u][k],dis[1][u][v]+dis[1][v][k]);
        chmin(dis[2][k][v],dis[1][k][u]+dis[1][u][v]);
    }
    for(int i=1;i<=n;++i){
        F[1][i]=dis[1][1][i];
        F[2][i]=dis[2][1][i];

        f[1][i]=dis[1][i][n];
        f[2][i]=dis[2][i][n];

        chmin(F[3][i],F[1][u]+w[u][v]+dis[1][v][i]);
        chmin(f[3][i],f[1][v]+w[u][v]+dis[1][i][u]);
        if(u==1){
            chmin(F[3][i],w[u][v]+dis[2][v][i]);
        }
        if(v==n){
            chmin(f[3][i],w[u][v]+dis[2][i][u]);
        }

        chmin(F[4][i],min(F[1][u]+w[u][v]+dis[2][v][i],F[2][u]+w[u][v]+dis[1][v][i]));
        chmin(f[4][i],min(f[1][v]+w[u][v]+dis[2][i][u],f[2][v]+w[u][v]+dis[1][i][u]));
        if(u==1){
            for(int j=1;j<=n;++j){
                chmin(F[4][i],w[u][v]+dis[2][v][j]+dis[1][j][i]);
            }
        }
        if(v==n){
            for(int j=1;j<=n;++j){
                chmin(f[4][i],w[u][v]+dis[2][j][u]+dis[1][i][j]);
            }
        }
    }
    chmin(f[3][u],f[2][v]+w[u][v]);
    chmin(F[3][v],F[2][u]+w[u][v]);

    chmin(F[4][v],F[3][u]+w[u][v]);
    chmin(f[4][u],f[3][v]+w[u][v]);

}
ll query(){
    ll ret=f[0][0];
    for(int i=1;i<=n;++i){
        chmin(ret,min(f[k>>1][i]+F[(k+1)>>1][i],f[(k+1)>>1][i]+F[k>>1][i]));
    }
    return ret;
}
vector<pair<int,int> > add;
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>k;
    memset(f,0x3f,sizeof(f));
    memset(F,0x3f,sizeof(F));
    memset(dis,0x3f,sizeof(dis));
    for(int i=1;i<=n;++i){
        for(int j=1;j<=n;++j){
            cin>>w[i][j];
        }
    }
    for(int i=1;i<=n*n;++i){
        int u,v;
        cin>>u>>v;
        add.push_back({u,v});
    }
    stack <ll> ans;
    for(int i=n*n-1;i>=0;--i){
		ans.push(query());
        adde(add[i].first,add[i].second);
    }
    while(!ans.empty()){
        cout<<(ans.top()==f[0][0] ? -1 : ans.top())<<'\n';
        ans.pop();
    }
    return 0;
}
```

### 另解

考虑拆点。将每个点 $u$ 拆成 $K+1$ 个点，所有点分为 $K+1$ 层。第 $i$ 层相当于经过 $i$ 条边。记第 $i$ 层的 $u$ 节点为 $u(i)$。对于一条 $u \to v$ 的边，对所有 $0 \le i <k$，$u(i)$ 都向 $v(i+1)$ 建边。那么答案就是第 $0$ 层的节点 $1$ 到第 $K$ 层的 $n$ 之间的最短路。

由于这个图只有从上一层到下一层的边，且是一个 DAG。可以考虑类似 SPFA 的方法来求最短路。每加一条边，就跑一遍最短路。每次跑的时候，只需要看加进这条边的时候上一层哪些点成功被松弛了，扩展他们在下一层的邻居即可。

每加一条边最坏时间复杂度是 $O(KN^2)$，总的最坏时间复杂度应该是 $O(KN^4)$。我感觉可以用势能分析证明出一个每次均摊 $O(KN)$，~~但我不会~~，希望能有 dalao 来卡一下这种做法或者给出时间复杂度的证明。

贴个代码。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<int,int> pii;
const int N=305,K=10;
vector <pii > e[N*K];
int n,k,w[N][N];
ll dis[N*K];
int f(int u,int k){
    return k*n+u;
}
void adde(int u,int v){
    vector <int> now,nxt;
    for(int i=0;i<k;++i){
        int uu=f(u,i),vv=f(v,i+1);
        if(dis[vv]>dis[uu]+w[u][v]){
        	dis[vv]=dis[uu]+w[u][v];
            now.push_back(vv);
        }
        while(!now.empty()){
            int x=now.back();
            now.pop_back();
            for(auto t:e[x]){
                int y=t.first,w=t.second;
                if(dis[y]>dis[x]+w){
                	dis[y]=dis[x]+w; 
                    nxt.push_back(y);
                }
            }
        }
        swap(now,nxt);
    }
    for(int i=0;i<k;++i){
        e[f(u,i)].push_back(pii{f(v,i+1),w[u][v]});
    }
}
vector <pii > add;
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>k;
    memset(dis,0x3f,sizeof(dis));
    dis[1]=0;
    for(int i=1;i<=n;++i){
        for(int j=1;j<=n;++j){
            cin>>w[i][j];
        }
    }
    for(int i=1;i<=n*n;++i){
        int u,v;
        cin>>u>>v;
        add.push_back({u,v});
    }
    stack <ll> ans;
    for(int i=n*n-1;i>=0;--i){
		ans.push(dis[f(n,k)]);
        adde(add[i].first,add[i].second);
    }
    while(!ans.empty()){
        cout<<(ans.top()==dis[0] ? -1 : ans.top())<<'\n';
        ans.pop();
    }
    return 0;
}
```

实测正解做法不加快读快写 [8.16s](https://www.luogu.com.cn/record/187407544)，另解做法不加快读快写 [1.90s](https://www.luogu.com.cn/record/187383306)，跑得飞快。
