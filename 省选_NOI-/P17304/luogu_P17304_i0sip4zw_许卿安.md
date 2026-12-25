考虑对于每个 $x$，计算有多少无序点对 $(u,v)$（$u\neq v$）满足 $\operatorname{lca}_{u\oplus v}(u,v)=x$，记为 $c_x$。当然我们不必算出精确值，只需知道其奇偶性。

我们考虑当 $y=u\oplus v$ 满足什么条件的时候有 $\operatorname{lca}_y(u,v)=x$。

下文中 $n$ 表示总节点数，“贡献为 $a$”表示该部分对 $c_x$ 贡献与 $a$ 模 $2$ 同余。

---

$u=x$ 或 $v=x$ 时，不妨设 $u=x,v\neq x$。则 $\operatorname{lca}_y(x,v)=x$，即以 $y$ 为根时 $x$ 为 $v$ 的祖先。那么以 $x$ 为割点将树分割成若干个连通块，$y$ 和 $v$ 需要在两个不同的连通块中。

若 $x=0$，有 $y=0\oplus v=v$，则 $\operatorname{lca}_v(x,v)=x$，这显然不成立，贡献为 $0$。

若 $x\neq0$：
- $v\neq0$ 时，由于 $y\oplus v=x$，$(y,v)$ 成对出现。由异或的性质，这些不会对奇偶性产生贡献。
- $v=0$ 时，$y=x$，贡献为 $1$。

因此这部分贡献为 $[x\neq0]$。

---

下面考虑 $u,v\neq x$ 的情况。

以 $x$ 为割点将树分割成若干个连通块，显然 $u$ 和 $v$ 在两个不同的连通块中，否则容易证明其 $\operatorname{lca}$ 不为 $x$。

进一步可以发现 $y$ 不能与 $u$ 或 $v$ 在同一个连通块中。

$u,v$ 在不同连通块中时，共有 $\sum\limits_{i<j} s_is_j$ 个点对，其中 $s_i$ 表示第 $i$ 个连通块大小。我们考虑其中有多少点对**不**满足该条件。当然我们同样不必算出精确值，只需知道其奇偶性。

$u,v\neq0$ 时，如果 $y,u$ 在同一个连通块中，那么 $(u,v)$ 和 $(y,v)$ 均不满足条件；如果 $y,v$ 在同一个连通块中，那么 $(u,v)$ 和 $(y,u)$ 均不满足条件。即不满足条件的点对是成对出现的，由异或的性质，它们对奇偶性没有贡献。

$u=0$ 或 $v=0$ 时，不妨设 $u=0,v\neq0$。此时 $v=y$，即 $v$ 与 $y$ 一定同块，不满足条件。即有 $n-s-[x\neq0]$ 个点对不合条件（其中 $s$ 表示 $u=0$ 所在连通块大小，减 $[x\neq0]$ 是因为 $v\neq x$ 但要防止重复减）。

因此这部分贡献为 $\sum\limits_{i<j} s_is_j-(n-s-[x\neq0])$。

---

于是 $c_x\equiv [x\neq0]+\sum\limits_{i<j} s_is_j-(n-s-[x\neq0])\equiv \sum\limits_{i<j} s_is_j+s\pmod 2$。

我们从 $0$ 开始 dfs，设当前点为 $u$，则有 $s=n-\operatorname{sz}_u$，$s_i=\operatorname{sz}_{v_i}$，$s_0=n-\operatorname{sz}_u$。

因此：

$$c_u\equiv\sum\limits_{i<j} s_is_j+s=\sum\limits_{v_1,v_2\in \operatorname{son}(u),v_1<v_2} \operatorname{sz}_{v_1}\operatorname{sz}_{v_2}+(n-\operatorname{sz}_u)\times (\operatorname{sz}_u-1)+(n-\operatorname{sz}_u)=\sum\limits_{v_1,v_2\in \operatorname{son}(u),v_1<v_2} \operatorname{sz}_{v_1}\operatorname{sz}_{v_2}+\operatorname{sz}_u(n-\operatorname{sz}_u) \pmod2$$

若 $c_u$ 为奇数，则将答案异或上 $u$ 即可。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=(1<<21)+2;
vector<int> g[N];
int sz[N];
int ans,n;

void dfs(int u,int fa){
	sz[u]=1;int cnt=0;
	for(int v : g[u]){
		if(v==fa) continue;
		dfs(v,u);
		cnt+=(sz[u]-1)*sz[v];
		sz[u]+=sz[v];
	}
	cnt+=(n-sz[u])*sz[u];
	if(cnt&1) ans^=u;
}

signed main(){
	ios::sync_with_stdio(false);cin.tie(0);
	int t;cin>>t;
	while(t--){
		cin>>n;n=(1<<n),ans=0;
		for(int i=0; i<n; i++) g[i].clear(),sz[i]=0;
		for(int i=1; i<n; i++){
			int u,v;cin>>u>>v;
			g[u].push_back(v);
			g[v].push_back(u);
		}
		dfs(0,-1);
		cout<<ans<<"\n";
	}
	return 0;
}

```
