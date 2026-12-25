水题一道，膜你赛想了 3 个多小时切了。

---

一个颜色排列如果合法，尝试让其最终状态的数字最小。如果最终状态所有点的颜色都为 $v$，可以发现，颜色消失的顺序必定是 $n \rightarrow (n-1) \rightarrow \cdots \rightarrow (v+1)$，$1 \rightarrow 2 \rightarrow \cdots \rightarrow (v-1)$。即如果 $x > v$，$x$ 消失前 $x+1$ 必须消失，如果 $x < v$，$x$ 消失前 $x-1$ 必须消失。

枚举最后一条被用掉的边 $(x,y)$，设删掉这条边后原图变为两棵大小分别为 $sx,sy$ 的子树，显然最终状态颜色为 $sx,sy$ 之一。如果 $sx$ 作为最终状态，则 $x$ 位置初始颜色一定不为 $sx$，否则一定有方法使得最终状态更小。$sy$ 同理。

假设树按照如上方法分开，钦定最终状态颜色为 $sx$，当前子树为 $V_x$，考虑把数字 $1 \sim sx$ 从大到小填入 $x$ 所在子树中，可以发现，向某个点填入一个数字后可以认为这个点已经被“删掉”了，且当前能填入的点只有叶子节点，最终填入方案一定和**这棵树以某个点为根的一个拓扑序**形成双射。只需要统计当前子树**以每一个点为根形成的树的拓扑序总数**即可，即对于每个点，求出其若为**该子树的根**情况下的 $\frac{sx!}{\Pi_{j \in V_x} size_j}$，并求和，换根 dp 即可求出。另外要考虑特殊情况，如果 $x$ 在原树中度为 $2$，则 $sx$ 存在被填在 $x$ 点上的情况，每一种此类情况均与一个**将 $sx$ 填在最后一个位置的以 $V_x$ 树中某一个点为根形成的树的一个拓扑序**形成双射，需要求出这些拓扑排序的数量并减去，这等价于 $V_x / \{x\}$ 树的所有点为根的拓扑序计数，求出并减去即可。$sy$ 的处理方法同理。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 4010
using namespace std;
const ll mod = 998244353;
ll fac[N],ifac[N],inv[N];
ll qpow(ll base,ll e){
	ll res = 1;
	while(e){
		if(e & 1)res = res * base % mod;
		base = base * base % mod;
		e >>= 1;
	}return res;
}
namespace graph{
	int head[N],nxt[N<<1],to[N<<1],cnt_edge;
	void connect(int x,int y){
		++cnt_edge;nxt[cnt_edge] = head[x],to[cnt_edge] = y,head[x] = cnt_edge;
	}
}using namespace graph;
int n,dag[N],dep[N],sze[N];
struct edge{int x,y;}b[N];
void init(int x,int dad){sze[x] = 1,dep[x] = dep[dad] + 1;
	for(int edg = head[x];edg;edg = nxt[edg]){
		int v = to[edg];if(v == dad)continue;
		init(v,x);sze[x] += sze[v];
	}
}
ll f[N],ifv[N],*nptr,ba,xans,yans,otherx,othery,ans;int g[N],nsze;
void make(int x,int dad){g[x] = 1,f[x] = 1,ifv[x] = 1;// 在 dad 的基础上重置 x 的大小，并运算 1/(pi sze) 
	for(int edg = head[x];edg;edg = nxt[edg]){int v = to[edg];if(v == dad)continue;
		make(v,x);g[x] += g[v],f[x] = f[x] * f[v] % mod * inv[g[v]] % mod,ifv[x] = ifv[x] * ifv[v] % mod * g[v] % mod;
	}
//	printf("x = %d dad = %d g = %d f = %lld\n",x,dad,g[x],f[x]);
//	f[x] = f[x] % mod;
}
void dfs(int x,int dad,ll up){// 求出所有点拎起来后的 top 序之和 
	ll &nans = *nptr;
	nans = nans + f[x] * up % mod * inv[nsze] % mod;nans %= mod;
//	printf("nans += %lld * %lld / %d\n",f[x],up,nsze);
//	up = up * inv[nsze - g[x] + 1] % mod;
	for(int edg = head[x];edg;edg = nxt[edg]){int v = to[edg];if(v == dad)continue;
		dfs(v,x,up * f[x] % mod * ifv[v] % mod * g[v] % mod * inv[nsze - g[v]] % mod);
		assert(nsze >= g[v]);
	}
}
bool flag;
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	fac[0] = 1;for(int i = 1;i < N;++i)fac[i] = fac[i-1] * i % mod;ifac[N-1] = qpow(fac[N-1],mod-2);
	for(int i = N-2;i >= 0;--i)ifac[i] = ifac[i+1] * (i+1) % mod,inv[i+1] = ifac[i+1] * fac[i] % mod;
	cin >> n;for(int i = 1;i < n;++i){int x,y;cin >> x >> y;connect(x,y),connect(y,x),b[i].x = x,b[i].y = y;++dag[x],++dag[y];}init(1,0);
	// 遍历所有边
	for(int now = 1;now < n;++now){int x = b[now].x,y = b[now].y,T = 2,sze_x,sze_y;
		flag = (dag[y] == 2);
//		if(dep[x] > dep[y])sze_x = sze[x],sze[y] = n - sze_x;
//		else sze_y = sze[y],sze_x = n - sze_y;
		// 钦定当前算 x 
		xans = yans = otherx = othery = 0;make(x,y),make(y,x);
		sze_x = g[x],sze_y = g[y];
		nptr = &xans,ba = 1,nsze = sze_x;dfs(x,y,1);xans = xans * fac[sze_x] % mod;
		nptr = &yans,ba = 1,nsze = sze_y;dfs(y,x,1);yans = yans * fac[sze_y] % mod;
		if(dag[x] == 2){
			nptr = &otherx,nsze = sze_x-1;
			// 寻找 x 的第二个度
			int z = 0;
			for(int edg = head[x];edg;edg = nxt[edg])if(to[edg] != y)z = to[edg]; 
			dfs(z,x,1),otherx = otherx * fac[sze_x - 1] % mod;
		}
		if(dag[y] == 2){
			nptr = &othery,nsze = sze_y-1;
			// 寻找 y 的第二个度
			int z = 0;
			for(int edg = head[y];edg;edg = nxt[edg])if(to[edg] != x)z = to[edg]; 
			dfs(z,y,1),othery = othery * fac[sze_y - 1] % mod;
		}
		// 统计答案
//		printf("x = %d y = %d (%lld %lld) (%lld %lld)\n",x,y,xans,otherx,yans,othery); 
		ans = ans + xans * (yans - othery + mod) % mod + yans * (xans - otherx + mod) % mod;ans %= mod; 
	}
	if(n == 1)ans = 1; 
	cout << ans;
	return 0;
}
```
