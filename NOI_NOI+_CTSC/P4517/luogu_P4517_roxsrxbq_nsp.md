代码还是重构了一遍才过的。

---

图是仙人掌，考虑把边分为不在环上的边即**树边**和在环上的边即**环边**。对每条边分别考虑贡献以求出 $\displaystyle \sum_{S\subseteq V}|H(S)|$。

树边非常好考虑，先建立一颗 dfs 树，如果点 $u$ 到它父亲节点 $fa_u$ 的边是树边，则这条边会产生 $(2^{size_u}-1) \times (2^{n-size_u}-1)$ 的贡献，其中 $size_u$ 表示 $u$ 子树的大小。

然后是环边，可以确定环一定来自于 dfs 树上的返祖边。一条环边的贡献不好求，可以一次性把整个环的贡献都求出来。遍历图上的每一个环，在处理某个环时把这个环提到树的根节点并忽略图中其他返祖边，此时图会变成一棵基环树。将基环上每个点的点权 $w_i$ 设为这个点**子树的大小**。设环的点集合为 $L$。

基环在生成树中不可能完全连接在一起，考虑枚举基环断口的大小并求出每种分别有多少种情况。设当前枚举到的断口大小为 $len$，对于每个 $len$ 我们要做这样的操作：

在一个环上，对于一个点 $i$，其如果被选，则会产生 $2^{w_i}-1$ 的贡献，否则产生 $1$ 的贡献，对于一个选点方法，总贡献 $V$ 为所有贡献的积。一个和的选点方法需要满足任意两个相邻的被选点的最大距离为 $len$。求所有合法选点方法的 $V$ 之和，并将这个和与 $(|L|-len)$ 相乘的积添加到最终要输出的答案中。

对于固定 $len$，我们可以先固定一个断口，然后绕环一圈做一次用前缀和优化过的 dp 统计方案数量，再做点分讨考虑一下去重就行了。这样的复杂度是 $O(\sum|L|^3)$ 的，可以通过。注意我们求的是 $\displaystyle \sum_{S\subseteq V}|H(S)|$，输出时要乘以 $\frac{1}{2^{|V|}}$。

代码比较冗长，请见谅。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define N 210
#define INF 0x3f3f3f3f
#define lowbit(x) (x&-x)
#define pii pair<int,int>
#define cpx complex<double>
#define poly vector<ll>
const ll mod = 1000000007;
int n,m,fa[N],sze[N],la,sum[N];ll p[N];
int b[N],d[N],lb;
bool vis[N],ins[N];ll ans,h[N];
struct edge{int top,x;}a[N];
namespace graph{
    int head[N],nxt[N<<1],to[N<<1],cnt_edge;
    void connect(int x,int y){++cnt_edge;nxt[cnt_edge] = head[x],to[cnt_edge] = y,head[x] = cnt_edge;}
}using namespace graph;
ll qpow(ll base,ll e){
    ll res = 1;
    while(e){
        if(e&1)res = res * base % mod;
        base = base * base % mod;
        e >>= 1;
    }return res;
}
void dfs(int x){vis[x] = ins[x] = 1;sze[x] = 1;
    for(int edg = head[x];edg;edg = nxt[edg]){int v = to[edg];
        if(v == fa[x])continue;
        if(vis[v]){
            if(!ins[v])continue;
            ++la,a[la].top = v,a[la].x = x;
            ++sum[x],--sum[v];
            continue;
        }
        
        fa[v] = x;dfs(v);sze[x] += sze[v],sum[x] += sum[v];
    }
    if(!sum[x])ans = (ans + (p[sze[x]]-1)*(p[n-sze[x]]-1)%mod)%mod;
    ins[x] = 0;
}

// 主函数
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    p[0] = 1;for(int i = 1;i < N;++i)p[i] = (p[i-1]<<1)%mod;
    cin >> n >> m;for(int i = 1;i <= m;++i){int u,v;cin >> u >> v;connect(u,v),connect(v,u);}
    dfs(1);
    for(int idx = 1;idx <= la;++idx){
        lb = 1,b[1] = a[idx].x,d[1] = sze[a[idx].x];int x = a[idx].x;
        do{
            x = fa[x];
            ++lb,b[lb] = x,d[lb] = sze[x] - sze[b[lb-1]];
        }while(x != a[idx].top);
        d[lb] += n-sze[x];
        for(int len = 1;len < lb;++len){// 最长的长度
            for(int i = 1;i <= lb;++i){// 第一个 len 长的开头
                for(int i = 1;i <= lb;++i)h[i] = 0;
                int g = (i+len)%lb;if(g == 0)g = lb;
                h[g] = (p[d[g]]-1);ll bef = h[g];
                if(i <= g){
                    for(int j = g+1;j <= lb;++j){// 分三段
                        bef = (bef - h[j-len-1] + mod) % mod;
                        h[j] = bef * (p[d[j]]-1)%mod;
                        bef = (bef + h[j]) % mod;
                    }
                    for(int j = 1;j <= min(len,i);++j){
                        bef = (bef - h[lb+j-len-1] + mod) % mod;
                        h[j] = bef * (p[d[j]]-1) % mod;
                        bef = (bef + h[j]) % mod;
                    }
                    bef = (bef - h[lb] + mod) % mod;
                    for(int j = len+1;j <= i;++j){
                        bef = (bef - h[j-len] + mod) % mod;
                        h[j] = bef * (p[d[j]]-1) % mod;
                        bef = (bef + h[j]) % mod;
                    }
                }else{
                    for(int j = g+1;j <= i;++j){
                        if(j > len)bef = (bef - h[j-len] + mod) % mod;
                        h[j] = bef * (p[d[j]]-1)%mod;
                        bef = (bef + h[j]) % mod;
                    }
                }
                ans = (ans + h[i]*(lb-len)) % mod;
            }
        }
    }
    cout << ans * qpow(p[n],mod-2) % mod;
    return 0;
}
```
