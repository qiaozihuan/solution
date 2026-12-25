## 题意简述

给定 $n$ 个点 $m$ 条边的 DAG，每个点有一个颜色 $a_i$。依次处理 $q$ 次操作：

- `1 x y`：将点 $x$ 的颜色改为 $y$。
- `2 x`：询问从点 $x$ 出发能到达的所有点中不同颜色的种数。

$n, q \le 1.5 \times 10^5$，$m \le 3 \times 10^5$。

## 思路

本题的核心难点在于**带修可达颜色计数**。直接对每次查询做 DAG DP 显然不可接受，需要利用分块将修改的代价均摊。

### 1. 预处理：颜色值域分块

首先注意到颜色值域为 $[1, n]$。我们将颜色值域按块长 $W = 1024$ 分块，对每个颜色块 $[L, R]$ 做一次 DAG 上的 bitset DP：

$$c_u = \bigvee_{(u,v) \in E} c_v \quad \text{（若 } L \le a_u \le R \text{，则 } c_u \text{ 的第 } a_u - L \text{ 位置 } 1\text{）}$$

其中 `c[u]` 是一个长度为 $W$ 的 bitset，表示从 $u$ 出发能到达的、落在当前颜色块内的颜色集合。每轮 DP 结束后累加 `cnt[u] += c[u].count()`。

### 2. 查询：操作序列分块

将 $q$ 次操作按块长 $B = 512$ 分块。对于每个操作块 $[l, r]$：

1. **提取本块涉及的修改**：收集所有被修改的点集 $P_d$ 和涉及的颜色集 $C_d$（包括旧颜色和新颜色）。
2. **扣除被影响的颜色贡献**：用 $C_d$ 中的颜色再做一次 DAG bitset DP，从 `cnt[u]` 中减去这些颜色的原始贡献。
3. **更新状态**：再做一次 DAG DP，同时维护两个 bitset：
   - `c[u]`：从 $u$ 出发能到达的、属于 $C_d$ 且**未被删除的点**的颜色；
   - `p[u]`：从 $u$ 出发能到达的、属于 $P_d$ 的点集。
4. **处理操作**：
   - 修改操作：直接更新 `a[x] = y`。
   - 查询操作：答案 = `cnt[x]` + `(c[x] | tmp).count()`，其中 `tmp` 通过枚举 $P_d$ 中能被 $x$ 到达的点，将其**当前实际颜色**加入 bitset 得到。
5. **还原**：用修改后的 `a` 数组重算 $C_d$ 对应颜色的 DAG DP，加回 `cnt[u]`；清空标记数组。

## 复杂度

记 $w = 64$ 。预处理需要对每个颜色块跑一遍 DAG DP，共 $\frac{n}{W}$ 轮；操作序列分块中每个块内查询需枚举 $P_d$，代价为 $O(B)$。综合为

$$O\!\left(\frac{(n+q)(n+m)}{w} + qB\right)$$

## 代码

```cpp
#pragma GCC optimize("Ofast,no-stack-protector,unroll-loops,fast-math")
#pragma GCC target("sse,sse2,sse3,sse4,popcnt,abm,mmx,avx,avx2")
#include<bits/stdc++.h>
#define ll long long
#define endl '\n'
#define pr(x) pair<x,x>
#define up(i,j,k,l) for(int i=j;i<=k;i+=l)
#define down(i,j,k,l) for(int i=j;i>=k;i-=l)
using namespace std;
const int CNZZC=0;
const int N=1.5e5+10,M=3e5+10,SZ=1024,KC=512;
int n,m;
int a[N];
bitset<SZ> c[N],p[N],tmp;//维护颜色、点的可达性，临时维护删掉的点的可被达颜色
vector<int> g[N],rg[N];
int rin[N];
void addg_edge(int u,int v)
{
    g[u].push_back(v);
    rg[v].push_back(u);
    rin[u]++;
    return;
}
int xw;
struct Qr{
    int opt,x,y;
};
Qr qr[N];
queue<int> q;
int rtp[N],cr;
void tp()
{
    up(i,1,n,1){
        if(rin[i]==0){
            q.push(i);
        }
    }
    int u;
    while(!q.empty()){
        u=q.front();
        q.pop();
        rtp[++cr]=u;
        for(auto v:rg[u]){
            rin[v]--;
            if(rin[v]==0){
                q.push(v);
            }
        }
    }
    return;
}
int cnt[N];
bool delc[N],delu[N];
int cid[N],cidx,uid[N],uidx;
void solve()
{
    cin>>n>>m;
    up(i,1,n,1){
        cin>>a[i];
    }
    int u,v;
    up(i,1,m,1){
        cin>>u>>v;
        addg_edge(u,v);
    }
    tp();
    int r;
    up(l,1,n,2*KC){
        r=min(l+2*KC-1,n);
        for(auto u:rtp){
            c[u].reset();
            if(l<=a[u] && a[u]<=r){
                c[u].set(a[u]-l);
            }
            for(auto v:g[u]){
                c[u]|=c[v];
            }
        }
        up(i,1,n,1){
            cnt[i]+=c[i].count();
        }
    }
    cin>>xw;
    up(i,1,xw,1){
        cin>>qr[i].opt>>qr[i].x;
        if(qr[i].opt==1){
            cin<<qr[i].y;
        }
    }
    up(l,1,xw,KC){
        r=min(l+KC-1,xw);
        vector<int> cd,pd;
        up(i,l,r,1){
            if(qr[i].opt==1){
                delc[a[qr[i].x]]=true;
                delc[qr[i].y]=true;
                cd.push_back(a[qr[i].x]);
                cd.push_back(qr[i].y);
                delu[qr[i].x]=true;
                pd.push_back(qr[i].x);
            }
        }
        sort(cd.begin(),cd.end());
        cd.erase(unique(cd.begin(),cd.end()),cd.end());
        sort(pd.begin(),pd.end());
        pd.erase(unique(pd.begin(),pd.end()),pd.end());
        cidx=0;
        for(auto bl:cd){
            cid[bl]=cidx++;
        }
        uidx=0;
        for(auto bl:pd){
            uid[bl]=uidx++;
        }
        up(i,1,cr,1){
            u=rtp[i];
            c[u].reset();
            if(delc[a[u]]){
                c[u].set(cid[a[u]]);
            }
            for(auto v:g[u]){
                c[u]|=c[v];
            }
        }
        up(i,1,n,1){
            cnt[i]-=c[i].count();
        }
        for(auto u:rtp){
            c[u].reset();
            p[u].reset();
            if(delc[a[u]] && delu[u]==false){
                c[u].set(cid[a[u]]);
            }
            if(delu[u]){
                p[u].set(uid[u]);
            }
            for(auto v:g[u]){
                c[u]|=c[v];
                p[u]|=p[v];
            }
        }
        up(i,l,r,1){
            if(qr[i].opt==1){
                a[qr[i].x]=qr[i].y;
            }
            else{
                tmp.reset();
                for(auto v:pd){
                    if(p[qr[i].x][uid[v]]){
                        tmp.set(cid[a[v]]);
                    }
                }
                cout<<cnt[qr[i].x]+(c[qr[i].x]|tmp).count()<<endl;
            }
        }
        up(i,1,cr,1){
            u=rtp[i];
            c[u].reset();
            if(delc[a[u]]){
                c[u].set(cid[a[u]]);
            }
            for(auto v:g[u]){
                c[u]|=c[v];
            }
        }
        up(i,1,n,1){
            cnt[i]+=c[i].count();
        }
        for(auto bl:cd){
            delc[bl]=false;
        }
        for(auto bl:pd){
            delu[bl]=false;
        }
    }
    return;
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    int _=1;
    //cin>>_;
    up(i,1,_,1){
        solve();
    }
    return CNZZC;
}
```

**说明**：本代码未能通过洛谷的时间限制，QOJ 上耗时 $5885\text{ms}$。申请开大时限。
