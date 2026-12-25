### [【MX-X31-T4】「FAOI-R14」单人游戏](https://www.luogu.com.cn/problem/P17408)

#### solution

神秘推式子题。

首先若特殊点 $u$ 为叶子则无解，考虑 $u$ 不是叶子的情况。

考虑删去特殊点 $u$ 后形成的若干个连通块，那么随机选出的路径经过 $u$ 当且仅当两个端点在不同的连通块内，那么答案只与这些连通块的大小有关，并且同一连通块内节点期望相同。

令分成了 $d$ 个连通块，第 $i$ 个连通块大小为 $s_i$，其中每个节点期望均为 $E_i$，令 $T=\sum\limits_{i=1}^{d}s_i\times E_i$，即所有点的期望之和。

对于一个连通块 $x$，可以得到：

$$
E_x=1+\frac{1}{n-1}\times (s_x\times E_x + (1-p) \times (T- s_x\times E_x))
$$

意义为有 $\frac{s_x}{n-1}$ 的概率选到同一个连通块内，此时期望为 $E_x$，否则有 $p$ 的概率结束游戏，$1-p$ 的概率在其他连通块内随机选择一个节点继续游戏。

那么化简一下这个式子，可以得到：

$$
E_x = \frac{n-1+(1-p)\times T}{n-1-p\times s_x}
$$

所以我们只需要求出 $T$ 即可。

$$
T=\sum_{i=1}^{d} s_i\times E_i
$$

$$
T=(n-1+(1-p)\times T)\times \sum_{i=1}^{d} \frac{s_i}{n-1-p\times s_i}
$$

令 $S=\sum\limits_{i=1}^{d} \frac{s_i}{n-1-p\times s_i}$，化简可得：

$$
T=\frac{(n-1)\times S}{1-(1-p)\times S}
$$

对于每个节点预处理出对应的 $T$，然后倍增得到 $x$ 所在连通块大小，即可求出 $E_x$。

时间复杂度 $O((n+q)\log n)$。

:::info[code]

```cpp
#include<cstdio>
#include<algorithm>
#include<vector>
using namespace std;
#define ll long long
#define qwq Ff472130
#define f(i,l,r) for (int i=l;i<=r;i++)
#define F(i,l,r) for (int i=l;i>=r;i--)
constexpr int N=2e5+10;
constexpr int inf=1e9+10;

inline void read(int &x) {
	x=0;
	char ch=getchar();
	while (ch<48) ch=getchar(); 
	while (ch>=48) x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
}

constexpr int mod=998244353;
inline int ad(int x,int y) {return ((x+y>=mod)?(x+y-mod):(x+y));}
inline void add(int &x,int y) {x=ad(x,y);}

inline ll qpow(ll a,int b) {
	ll res=1;
	while (b) {
		if (b&1) res=res*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return res;
}

int n,p,m,idx;
int f[N][20],dfn[N],siz[N],T[N],dep[N];
vector<int> e[N];

inline ll calc(int sz) {return qpow(((n-1-1ll*p*sz)%mod+mod)%mod,mod-2)*sz%mod;}
inline void dfs(int now,int fa) {
	dep[now]=dep[fa]+1;
	f[now][0]=fa;
	f(i,1,18) f[now][i]=f[f[now][i-1]][i-1];
	dfn[now]=++idx;
	siz[now]=1;
	ll sum=0;
	for (int v:e[now]) if (v^fa) {
		dfs(v,now);
		sum+=calc(siz[v]);
		siz[now]+=siz[v];
	}
	if (fa) sum+=calc(n-siz[now]);
	sum%=mod;
	T[now]=(n-1)*sum%mod*qpow(((1-(1-p)*sum)%mod+mod)%mod,mod-2)%mod;
}

inline int get_s(int x,int y) {
	int L=dfn[y],R=dfn[y]+siz[y]-1;
	if (!(L<=dfn[x]&&dfn[x]<=R)) return n-siz[y];
	F(i,18,0) if (dep[f[x][i]]>dep[y]) x=f[x][i];
	return siz[x];
}

inline int solve(int x,int u) {
	if (e[u].size()==1) return -1;
	ll X=(((n-1)+1ll*(1-p)*T[u])%mod+mod)%mod;
	ll Y=((n-1-1ll*p*get_s(x,u))%mod+mod)%mod;
	return X*qpow(Y,mod-2)%mod;
}

int main() {
	read(n);read(p);read(m);p=1ll*p*qpow(100,mod-2)%mod;
	f(i,2,n) {
		int u,v;read(u);read(v);
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs(1,0);
	while (m--) {
		int u,v;read(u);read(v);
		printf("%d\n",solve(u,v));
	}
	return 0;
}
```

:::
