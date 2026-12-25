### 题意

给你一个 $n$ 个节点树，根为 $1$，对于每个编号为 $i$ 的节点求有多少拓扑序的第 $i$ 位为 $i$。

$1\le n\le 5000$。

### 约定

$sz_u$ 代表 $u$ 子树的大小。

$son(u)$ 代表 $u$ 的孩子集合。

$subtree(u)$ 代表 $u$ 子树内的所有节点。

### 前置知识

首先我们要知道一棵树有多少合法拓扑序，令 $f_u$ 代表以 $u$ 为根的子树内合法拓扑序有多少。

令其所有孩子分别为 $v_1,v_2 \dots v_k$，可以考虑先让 $v_1$ 选 $sz_{v_1}$ 个，然后乘上它内部的合法拓扑序数量（先标号然后处理内部结构），然后让 $v_2$ 在剩下的里面接着选，以此类推，有转移方程：

$$f_u=C_{sz_u-1}^{sz_{v_1}}f_{v_1}C_{sz_u-1-sz_{v_1}}^{sz_{v_2}}f_{v_2}\dots C_{sz_u-1-sz_{v_1}-sz_{v_2}\dots -sz_{v_{k-1}}}^{sz_{v_k}}f_{v_k}$$

展开之后容易发现可以两两消掉。

于是转移方程是：

$$f_u=\prod_{v\in son(u)}f_v \times\frac{(sz_u-1)!}{\prod_{v\in son(u)}sz_v!}$$

注意到一个结论：

$$f_u=\frac{sz_u!}{\prod_{v\in subtree(u)}sz_v}$$

我们利用数学归纳法证明，在叶子节点显然成立，然后一步步按照 dp 方程往上走可以发现每一层都成立，于是该结论成立，读者自证不难。

考虑对于一个森林它的拓扑序有多少，其实我们可以加一个虚拟的根节点，然后因为根节点对森林的拓扑序没有影响，所以假设森林有 $n$ 个节点，有大小为 $n$ 的点集 $V$，那么其拓扑序数量为：

$$F=\frac{(n+1)!}{\prod_{u\in V} sz_u\times (n+1)}=\frac{n!}{\prod_{u\in V} sz_u}$$

这些公式十分优雅。

### 思路

首先不难想到 DP，但是如果按照正常的从下到上的 DP 来做的话很困难，一个子序列状物但是完全没道理，于是我们正难则反，考虑从上往下 DP，恰好拓扑序也是这样生成的，很自然。

于是我们定义 $dp_{u,i}$ 代表 $u$ 节点在不考虑其子树内除 $u$ 以外的节点（从上到下转移）的**相对**拓扑序中为第 $i$ 位时的方案数（因为其子树内节点肯定都在其后，所以不影响它的位置）。

初始有 $dp_{1,1}=1$。

然后考虑怎么转换到 $u$ 的孩子 $v$ 的 $dp_{v,j}$，首先对于 $dp_{u,i}$ 的每一种 $i$ 都需要统计，对于一个 $i$，其拓扑序 $i$ 后应填入 $n-sz_v-i$ 个位置（因为 $u$ 子树内的点不影响 $u$ 及前面的拓扑序，所以后面的位置是 $n-sz_v+1-i-1=n-sz_v-i$，其中的 $-1$ 是 $v$ 贡献的），这些位置 $u$ 子树内除了 $v$ 子树和 $u$ 以外的点（定义）都可以放，即产生一个 $C_{n-sz_v-i}^{sz_u-sz_v-1}$ 的标号，然后还应乘上 $u$ 子树内除了 $u$ 和 $v$ 子树以外的那些子树产生的森林的合法拓扑序数量，即有转移：

$$dp_{v,j}=\sum_{i=1}^{j-1} dp_{u,i}\times C_{n-sz_v-i}^{sz_u-sz_v-1}\times \frac{(sz_u-sz_v-1)!}{\prod_{c\in subtree(u)-subtree(v)-{u}} sz_c}$$

这个东西和 $j$ 的关系仅限于求和的那部分，于是前缀和优化即可。

考虑最后怎么输出答案，类比转移，我们可以发现其依旧是在 $u$ 后面拼一些东西，也就是说我们应该在 $u$ 后面的 $n-u$ 个位置中选出 $sz_u-1$ 个地方放其子树内除了 $u$ 以外的节点，然后再乘上这个森林的拓扑序数量，即答案为（为了方便，把森林的公式还原为了刚才等式中间那个形式）：

$$ans_u=dp_{u,u}\times C_{n-u}^{sz_u-1}\times \frac{sz_u!}{\prod_{v\in subtree(u)} sz_v}$$

这个东西可以推广到 $u$ 处于任意位置 $k$。

时间复杂度为 $O(n^2)$，可以通过。

于是我们就做完了这道题。

### Code

使用 AI 辅助卡了卡常。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 5e3+10, mod = 998244353;
int n,fa[N],sz[N],ssz[N],fct[N],ifct[N],iv[N],dp[N][N];
vector<int> g[N];
inline void add(int u,int v) { g[u].push_back(v); }
inline int qpow(int a,int b) {
    int ans=1;
    for(;b;b>>=1,a=(a*a)%mod)
        if(b&1) ans=(ans*a)%mod;
    return ans;
}
inline void init() {
    fct[0]=1;
    for(int i=1;i<=n;i++)
        fct[i]=(fct[i-1]*i)%mod;
    ifct[n]=qpow(fct[n],mod-2);
    for(int i=n;i>=1;i--)
        ifct[i-1]=(ifct[i]*i)%mod;
}
inline int C(int n,int m) {
    if(n<0 || m<0 || m>n) return 0;
    return (fct[n]*ifct[m]%mod*ifct[n-m])%mod;
}
void dfs1(int u) {
    sz[u]=ssz[u]=1;
    for(int v : g[u]) {
        if(v==fa[u]) continue;
        dfs1(v);
        sz[u]+=sz[v];
        ssz[u]=(ssz[u]*ssz[v])%mod;
    }
    ssz[u]=(ssz[u]*sz[u])%mod;
}
void dfs2(int u) {
    for(int v : g[u]) {
        if(v==fa[u]) continue;
        int d=sz[u]-sz[v]-1;
        int w=(((fct[d]*sz[u])%mod*ssz[v])%mod*iv[u])%mod;
        int sum=0;
        for(int j=1;j<=n;j++) {
            dp[v][j]=sum;
            sum=(sum+(((dp[u][j]*C(n-sz[v]-j,d))%mod)*w)%mod)%mod;
        }
        dfs2(v);
    }
}
inline int get(int u,int k) {
    return (((dp[u][k]*C(n-k,sz[u]-1))%mod*fct[sz[u]])%mod*iv[u])%mod;
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    cin>>n;
    for(int i=2;i<=n;i++) {
        cin>>fa[i];
        add(fa[i],i); add(i,fa[i]);
    }
    init();
    dp[1][1]=1;
    dfs1(1);
    for(int i=1;i<=n;i++)
        iv[i]=qpow(ssz[i],mod-2);
    dfs2(1);
    for(int i=1;i<=n;i++)
        cout<<get(i,i)<<' ';
    return 0;
}
```
