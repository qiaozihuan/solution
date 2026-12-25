:::info[几个坑点]
- 运算过程中请开 `__int128`
- 请在每次跑完 MCMF 后重新建图前清空原图
- 请看自己的增广路贡献是否推导正确
:::

### 题意简述  
给定一个图，$n$ 个点，$m$条边，每条边有权值：$t_i,l_i$，分别是通过这条边的时间和这条边一次能通过多少人，问 $c$ 个人从节点 $1$ 到节点 $n$ 的最短路程。 
### 思路  
这是一个带 $\log V$ 的解法。  
因为这个限制的时间 $t$ 和可以最多通过的人数 $c'$ 是正相关的（总不能你时间变多了人还通过得更少了吧），那就可以采用二分答案转化成判定性问题啦。


然后我们考虑一下 `check` 函数怎么写。  


这个 $l_i$ 和 $t_i$ 一眼就能看出来一个是容量限制，一个是边权，也就是费用，这就是一个网络了（而且大概率是跑 `MCMF`）。  


然后考虑一条合法的从 $1$ 到 $n$ 的路径对答案的贡献是什么。  


假设我们现在判定的时间是 $t$，这一条路径要开 $T_x$ 的时间才能行驶完，考虑我们怎样才能运走最多的人呢？  

那么肯定是每个时刻都发一辆车（题目都说了不用考虑撞车了，显然是想让我们放心贪），那么显然，我们最后一辆车到达终点的时间将会是 $t$，那么这辆车发车时间是 $t-T_x+1$，相应的，可以到达终点的的这种车的列数是 $t-T_x+1$ 的。  
因为每列车可以贡献 $flow$ 的人数（这个 $flow$ 就是该条路径的 $l_i$ 的最小值，即流量），总的贡献就是  $flow\times(t-T_x+1)$。     
看得出来，这个式子在 $flow$ 大的时候大， $T_x$ 小的时候大，那么感性一下就是最小费用最大流啦。  
那么很明显，这个“合法的路径”的处理也可以套用到增广路上，每条增广路的贡献就是 $flow\times(t-T_x+1)$ 的，对于 $T_x>t$ 的增广路，我们直接舍弃（因为你第一列车还没跑完就结束了，那还不如不跑），接下来的路只会更长，所以就可以直接 `break` 啦。     

### 代码

- 代码风格幽默，甚至有 `#define int __int128` 行为，不建议直接使用，仅做一定参考作用（手动滑稽）。
```cpp
#include <bits/stdc++.h>
#define kg putchar(' ')
#define hh putchar('\n')
#define int __int128//不建议学习
#ifdef int
#define inf 0x3f3f3f3f3f3f3f3f
#else
#define inf 0x3f3f3f3f
#endif
#define fir first
#define sec second
#define pb push_back
#define pii pair<int, int>
#define max(a, b) (a > b ? a : b)
#define min(a, b) (a < b ? a : b)
#define ulp(i, a, b) for (int i = a; i <= b; ++i)
using namespace std;
int read() {
    int num = 0;
    bool f = 0;
    char c = getchar();
    while (!isdigit(c)) {
        if (c == '-') f = 1;
        c = getchar();
    }
    while (isdigit(c)) num = (num << 3) + (num << 1) + (c ^ 48), c = getchar();
    return f ? -num : num;
}
void write(int x) {
    if (x < 0) putchar('-'), write(-x);
    else if (x < 10) putchar('0' + x);
    else write(x / 10), putchar('0' + x % 10);
}
#define N 305
#define M 1005
int n,m,c;
struct path{
    int v,c,w,rev;
};
int U[M],V[M],W[M],C[M];
vector<path> G[N];
void add(int u,int v,int c,int w){
    G[u].pb({v,c,w,(int)G[v].size()});
    G[v].pb({u,0,-w,(int)G[u].size()-1});
}
int dis[N];
bool inque[N];
pii pre[N];
bool spfa(){
    memset(dis,0x3f,sizeof dis);
    queue<int> q;
    q.push(1);
    inque[1]=true;
    dis[1]=0;
    while(!q.empty()){
        int u=q.front();
        q.pop();
        inque[u]=false;
        ulp(i,0,(int)G[u].size()-1){
            path t=G[u][i];
            if(!t.c||dis[t.v]<=dis[u]+t.w)continue;
            dis[t.v]=dis[u]+t.w;
            pre[t.v]={u,i};
            if(!inque[t.v]){
                q.push(t.v);
                inque[t.v]=true;
            }
        }
    }
    return dis[n]!=inf;
}
int EK(int lim){//最小费用最大流
    int ans=0;
    while(spfa()){
        if(dis[n]>lim)break;//对应上文的 break 判定
        int now=n;
        int Max_flow=inf;
        while(now!=1){
            path t=G[pre[now].fir][pre[now].sec];
            Max_flow=min(Max_flow,t.c);
            now=pre[now].fir;
        }
        now=n;
        while(now!=1){
            path &t=G[pre[now].fir][pre[now].sec];
            t.c-=Max_flow;
            G[t.v][t.rev].c+=Max_flow;
            now=pre[now].fir;
        }
        ans+=Max_flow*(lim-dis[n]+1);
    }
    return ans;
}
bool check(int lim){
    ulp(i,1,n)G[i].clear();
    ulp(i,1,m)add(U[i],V[i],C[i],W[i]);
    //清空并重新建图
    return EK(lim)>=c;
}
signed main() {
    n=read(),m=read(),c=read();
    ulp(i,1,m){
        U[i]=read(),V[i]=read(),C[i]=read(),W[i]=read();
    }
    int l=0,r=1e18;
    int ans=inf;
    while(l<=r){
        int mid=(l+r)>>1;
        if(check(mid))ans=mid,r=mid-1;
        else l=mid+1;
    }
    write(ans==inf?-1:ans),hh;
    return 0;
}
```   
完结撒花！
