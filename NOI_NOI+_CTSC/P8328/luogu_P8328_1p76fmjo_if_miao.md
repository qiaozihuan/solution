### 题意

两条河，分别有 $n_1$ 和 $n_2$ 个点，标号 $[1,n_1]$ 和 $[1,n_2]$。对于河 $i$，$\forall j\in[1,n_i)$，存在有向边 $j\to j+1$。

有 $m$ 条待定向边，第 $i$ 条边连接第一条河的第 $x_i$ 个点和第二条河的第 $y_i$ 个点。

你需要找到一个定向方式，使得强连通分量个数最少。输出这个个数以及一个合法的定向方式。

$1\le n_1,n_2,m\le 2\times10^5$。

### 题解

由于存在边 $i\to i+1$，则对于任意一个强连通分量，任何一条河处于这个强连通分量的点为一段区间，且任意两个强连通分量所对应的两个区间 $[l_1,r_1],[L_1,R_1]$ 和 $[l_2,r_2],[L_2,R_2]$ 不交。

所以每个强连通分量只会形如 $a_1\to b_1\to c_2\to a_1$，$a_1\to b_2\to c_2\to a_1$，$a_1\to b_1\to c_2\to d_2\to a_1$ 这三种情况。（下标指的是河的编号，有点懒不想画图，可以自行画图辅助理解）

共同点是最后回到 $a_1$ 的那条边起点永远是第二条河该强连通分量中编号最大的点。

所以我们得出结论，第一条河的每个点只有连向对面编号最大的点可能从 $2$ 连到 $1$，对面的点一定是该强连通分量编号最大的点。

所以维护当前最大的编号是多少做就好了。

```cpp
#include <bits/stdc++.h>
#define lint __int128
#define int long long
#define Il inline
#define fi first
#define se second
#define vec vector
#define pb push_back
#define IT ::iterator
#define p_q priority_queue

using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair<int,int> pii;
typedef double db;
const int N=4e5,mod=1e9+7;
const db eps=1e-9,pi=acos(-1.0);

// bool P1;

int nx,ny,m,scc=0,st[N+5],df[N+5],lw[N+5],id=0,tp=0;
pii mx[N+5];
bool op[N+5],is[N+5];
vec<int>v[N+5];
vec<pii>tv[N+5];

Il void taj(int p){
    st[++tp]=p,df[p]=lw[p]=++id,is[p]=1;
    for(int i:v[p]){
        if(!df[i]){
            taj(i),lw[p]=min(lw[p],lw[i]);
        }else if(is[i]){
            lw[p]=min(lw[p],df[i]);
        }
    }
    if(lw[p]^df[p])return;
    scc++;
    for(;st[tp+1]^p;tp--){
        is[st[tp]]=0;
    }
    return;
}

// bool P2;

signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>nx>>ny>>m;
    for(int i=1,x,y;i<=m;i++){
        cin>>x>>y,mx[x]=max(mx[x],{y,i}),tv[x].pb({y,i});
    }
    for(int i=1,mr=0;i<=nx;i++){
        if(mx[i].fi>mr){
            mr=mx[i].fi,op[mx[i].se]=1;
        }
    }
    for(int i=1;i<=nx;i++){
        if(i<nx){
            v[i].pb(i+1);
        }
        for(pii j:tv[i]){
            if(op[j.se]){
                v[j.fi+nx].pb(i);
            }else{
                v[i].pb(j.fi+nx);
            }
        }
    }
    for(int i=1;i<ny;i++){
        v[i+nx].pb(i+1+nx);
    }
    for(int i=1;i<=nx+ny;i++){
        if(!df[i]){
            taj(i);
        }
    }
    cout<<scc<<'\n';
    for(int i=1;i<=m;i++){
        cout<<op[i]<<' ';
    }
    return 0;
}
```
