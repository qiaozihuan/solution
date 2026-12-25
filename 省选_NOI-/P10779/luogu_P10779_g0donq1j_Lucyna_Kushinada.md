# P10779 BZOJ4316 小 C 的独立集

引流：[已完成今日广义串并联图大学习。](https://www.cnblogs.com/Lucyna-Kushinada/p/19054179)

## 题意

给定简单无向图 $G = (V, E)$，保证每条边属于且仅属于一个简单环，求 $G$ 的最大独立集大小。

$1\leq n\leq 5\times 10^4$，$1\leq m\leq 6\times 10^4$。

## 题解

知识点：广义串并联图。

启发：

- 对点和边分别设计贡献互不重叠的状态从而方便转移。

注意到 $G$ 是一个仙人掌，而仙人掌是广义串并联图，所以直接上广义串并联图方法，不断压缩图，最终变为一个单点，大概步骤如下：

- 删 $1$ 度点。对于一个 $deg(u)=1$ 的点 $u$，删去点 $u$ 以及 $u$ 唯一的连边 $(u,v)$。

- 缩 $2$ 度点。对于一个 $deg(u)=2$ 的点 $u$，记与其相邻的两个点 $x,y$，删除点 $u$ 以及边 $(u,x),(u,y)$，建立新边 $(x,y)$，比较像之前讲到的平滑操作。

- 叠合重边。选择两条重边，用一条边替换他们。

利用压缩的过程中，每一条边都对应原图的一个子图的性质，套路地让每条边维护信息 $f_{u,v,0/1,0/1}$ 表示这条边所代表的子图中，$u,v$ 在或不在最大独立集中的情况下，最大独立集是多少。

然后你会发现删 $1$ 度点时，不太好转移贡献，而且这题也不能像 [P6790 [SNOI2020] 生成树](https://www.luogu.com.cn/problem/P6790) 那样直接把此时的贡献累计到答案里，考虑重新设计维护的信息。

具体地，还是设 $f_{u,v,0/1,0/1}$，不过此时它的含义是这条边所代表的子图中，$u,v$ 在或不在最大独立集中，且**不考虑** $u,v$ **自身的贡献**的情况下，最大独立集是多少。

同时，设 $a_{u,0/1}$ 表示选或不选 $u$ 计入最大独立集的情况下，$u$ 所代表的子图的最大独立集是多少。

这样的状态设计既保证了 $a$ 和 $f$ 的贡献互不重叠，同时也方便了转移。

接下来按照广义串并联图方法，分三种情况转移即可，这里不过多赘述。

需要注意的细节是，正向边的 $f_{0,1}$ 对应反向边的 $f_{1,0}$，$f_{1,0}$ 对应 $f_{0,1}$，加边的时候需要特殊处理，其他与反向边相同。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define rep(i,l,r) for(int i=(l);i<=(r);++i)
#define per(i,l,r) for(int i=(r);i>=(l);--i)
#define pr pair<int,int>
#define fi first
#define se second
#define pb push_back
#define all(x) (x).begin(),(x).end()
#define sz(x) (int)(x).size()
#define bg(x) (x).begin()
#define ed(x) (x).end()

#define N 102508
#define int long long

int n,m,a[N][2],rt=1;

struct node{
    int f00,f01,f10,f11;
};

map<int,node>e[N];

inline void add(int u,int v,int f00,int f01,int f10,int f11){
    if(e[u].count(v)){
        node &re=e[u][v];

        re.f00+=f00;
        re.f01+=f01;
        re.f10+=f10;
        re.f11+=f11;

        e[v][u]=re;
        swap(e[v][u].f01,e[v][u].f10);

        return;
    }

    e[u][v]={f00,f01,f10,f11};
    e[v][u]={f00,f10,f01,f11};
}

signed main(){
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);

    cin>>n>>m;

    rep(i,1,n){
        a[i][0]=0;
        a[i][1]=1;
    }

    rep(i,1,m){
        int u,v;
        cin>>u>>v;

        add(u,v,0,0,0,-1e5);
    }

    queue<int>q;

    rep(i,1,n){
        if(sz(e[i])<3){
            q.push(i);
        }
    }

    while(!q.empty()){
        int u=q.front();
        q.pop();

        if(sz(e[u])==1){
            auto tmp=*e[u].begin();
            int v=tmp.fi;
            node re=tmp.se;

            a[v][1]+=max(a[u][0]+re.f01,a[u][1]+re.f11);
            a[v][0]+=max(a[u][0]+re.f00,a[u][1]+re.f10);

            rt=v;
        }

        if(sz(e[u])==2){
            auto tx=*e[u].begin(),ty=*next(e[u].begin());
            int x=tx.fi,y=ty.fi;
            node rx=tx.se,ry=ty.se;

            int f00=0,f01=0,f10=0,f11=0;

            f00=max(rx.f10+a[u][1]+ry.f10,rx.f00+a[u][0]+ry.f00);
            f01=max(rx.f10+a[u][1]+ry.f11,rx.f00+a[u][0]+ry.f01);
            f10=max(rx.f11+a[u][1]+ry.f10,rx.f01+a[u][0]+ry.f00);
            f11=max(rx.f11+a[u][1]+ry.f11,rx.f01+a[u][0]+ry.f01);

            add(x,y,f00,f01,f10,f11);
        }

        for(auto v:e[u]){
            int x=v.fi;
            e[x].erase(u);

            if(sz(e[x])<3){
                q.push(x);
            }
        }

        e[u].clear();
    }

    cout<<max(a[rt][0],a[rt][1]);

    return 0;
}
```
