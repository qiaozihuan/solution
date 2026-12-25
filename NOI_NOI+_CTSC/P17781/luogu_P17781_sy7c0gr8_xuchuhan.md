学了一天，真是很厉害的 counting 啊。

本文参考官解。按照自己的理解写的详细了一点。

upd on 2026.11.19：修改了一些笔误，麻烦管理员重新审核。

首先将题意转化一下，写成代数一点的形式：

:::info[题意]{open}
设给定的有根树为 $(V,E)$，其中 $|V|=n,|E|=n-1$。设所有合法发生顺序构成的排列集合为 $\Omega$。显然 $\Omega$ 就是拓扑序集合。

对于任意合法排列 $p\in\Omega$，则紧密相连的边集为：

$$E(p)=\{(u,v)\in E \mid p_v=p_u+1\}$$

对于任意边集 $S\subseteq E$，若只保留 $S$ 中的边，树会被划分为若干连通块，定义 $V(S)$ 为这些连通块内点权异或和的乘积。

那么 $\text{ans}=\sum_{p\in\Omega} V(E(p))$。即为所求。
:::

枚举排列不好搞，考虑换为枚举边集 $S$。定义 $f(S)$ 为紧连边集恰好为 $S$ 的方案数。那么 $f(S)=\sum_{p\in\Omega}[E(p)=S]$。答案表示为 $\text{ans}=\sum_{S\subseteq E}V(S)f(S)$。

使用经典套路子集反演将「恰好」转化为「钦定」。$g(T)$ 表示钦定边集 $T$ 为紧密相连的边（即 $T$ 中的边必须紧密相连，$E\backslash T$ 中的边任意）的方案数。

由子集反演可得：

$$g(T)=\sum_{T\subseteq S\subseteq E}f(S)\\f(S)=\sum_{S\subseteq T\subseteq E}(-1)^{|T\backslash S|}g(T)$$

换一下形式设 $T=S\cup F$，则：

$$f(S)=\sum_{F\subseteq E,S\cap F=\varnothing}(-1)^{|F|}g(S\cup F)\\ \text{ans}=\sum_{S,F\subseteq E,S\cap F=\varnothing}(-1)^{|F|}V(S)g(S\cup F)$$

我们知道，反演能做的情形是，「恰好」不好做而「钦定」好做。于是我们首先考虑「钦定」怎么计算方案数。

:::info[如何计算 $g$？]{open}
引入一个经典结论，树上拓扑序计数。对于一个 $n$ 个点的有根树，其合法拓扑序的个数为 $\frac{n!}{\prod_{i=1}^n siz_i}$。

很简单的解释，每个点 $u$ 的子树中，要求 $u$ 排在拓扑序最前面，概率为 $\frac{1}{siz_u}$。所有子树相互独立，将概率与总方案相乘即可。

当我们钦定了紧密相连的所有边集 $T$，考虑树的结构。由于每个父亲最多选择一个儿子满足 $p_u+1=p_v$，所以每个点向下的边最多只有一条，这意味着合法的边集在树上必然被剖成若干条互不相交的的链。

对于单条链，其 $p$ 会被定死，只由链首决定。那么可以看作把一整条链缩成一个点。缩完所有点之后原树会变成一棵有 $n-|T|$ 个点的大树 $G$。$G$ 上的拓扑序就没有任何限制了。

则 $g(T)=\frac{(n-|T|)!}{\prod_{c\in G}siz_c}$。
:::

然后考虑如何维护整体。

我们需要钦定两个东西 $S,F$。对于所有边 $e\in E$，其有三种状态可选：

- $e\in S$：连通块内合法边，被强制钦定为紧密相连的边。同时存在于 $S,T$ 中，在计算 $V$ 时两端联通需要被异或合并，在拓扑序计数 $g$ 的时候也要被缩点。
- $e\in T\backslash S$：强制钦定的非法边。在计算 $V$ 的时候要断开，即两端相乘，但是计算拓扑序 $g$ 的时候要缩点。该边自带容斥系数 $-1$。
- $e\in E\backslash T$：未钦定边。既不属于 $S$ 也不属于 $F$。计算的时候 $V$ 和 $g$ 均不合并缩点，各自结算。

这个东西就是很容易容斥 DP 的形式了。我们不妨把通过 $p_u+1=p_v$ 缩在一起的点称为「连通块」。

一个很自然的想法是设状态 $f(u,j,x,0/1)$ 表示点 $u$，$u$ 所在的连通块当前异或和为 $x$，钦定了 $j$ 条边被缩，当前 $u$ 是否已经向下连了一条 $p_u+1=p_v$ 的边，**排除 $u$ 所在连通块，子树内剩下连通块的权值之和**。

这个转移显然是容易做的。但是你发现状态里面带的 $x$ 表示当前块的异或值，而 $x<2^{64}$，复杂度爆炸无法通过。

解决方案是使用经典技巧**拆位**。可以看[本题无需容斥的弱化版](https://www.luogu.com.cn/problem/P9745)。当只需要 $x$ 的权值贡献而不需要 $x$ 的整体信息时考虑拆位，将贡献与整个数解耦。设 $f(u,j,k,0/1,0/1)$，状态分别表示点 $u$，子树内缩了 $j$ 条边，$u$ 所在连通块二进制下第 $k$ 位的值为 $0/1$，是否已经连出紧密相连的边。

转移的时候 $V(S)$ 是好算贡献的，$g(T)$ 的话考虑把 $\frac{1}{\prod siz}$ 分散成系数融进每个点的计算里，$(n-|T|)!$ 最后统计答案的时候再计入。转移如下：

- 初始状态：设 $b_k$ 为 $a_u$ 第 $k$ 位的值，则 $f(u,0,k,b_k,0)=1$。
- 转移由常规的树形 DP 形式，将儿子 $v$ 并入当前节点 $u$ 中。首先可以预处理一个贡献，就是当 $(u,v)$ 断开时包含 $v$ 的连通块在 $v$ 处封顶，预处理出其整棵子树的权值。$S(v,j)=\sum_{k=0}^{63}2^k(f(v,j,k,1,0)+f(v,j,k,1,1))$，$j$ 这个状态还是要保留的因为和系数 $\frac{1}{siz}$ 相关。
- 三种转移：
  - 选为钦定的合法边。$u,v$ 处于同一连通块，共享二进制位 $k$，有 $f(u,j_u+j_v+1,k,p_u\oplus p_v,1)\leftarrow f(u,j_u,k,p_u,0)\times (f(v,j_v,k,p_v,0)+f(v,j_v,k,p_v,1))$。
  - 选为钦定的非法边。**要缩点但在计算价值时视为连通块断开**，同时附加容斥系数 $-1$。**不用**计算 $g$ 的拓扑序系数 $\frac{1}{siz}$。$f(u,j_u+j_v+1,k,p,1)\leftarrow f(u,j_u,k,p,0)\times S(v,j_v)\times (-1)$。
  - 选为未钦定边。结算 $v$ 的全部贡献。$f(u,j_u+j_v,k,p,c)\leftarrow f(u,j_u,k,p,c)\times S(v,j_v)\times \frac{1}{siz_v-j_v}$，其中 $siz_v-j_v$ 为 $v$ 在缩点后的子树大小。
- 答案统计：$\text{ans}=\sum_{j=0}^{n-1}S(1,j)\times \frac{1}{n-j}\times (n-j)!$。将 $1$ 所在的连通块封顶并最后附加 $g$ 的贡献 $(n-|T|)!$。

那么本题就做完了。复杂度 $\mathcal{O(n^2\log V)}$。

:::warning[关于卡常]
空间方面，你发现这个五维状态无法建立静态数组会爆空间。可以使用 `vector` 动态维护每个节点的 DP 数组，在合并完儿子 $v$ 后 $v$ 的信息就无用了，将其内存释放掉。那么时刻存活的状态总数是 $\mathcal{O(n)}$ 的。

时间方面，上面的转移稍微复杂所以取模次数会很多。使用自己的方式尽量减少取模次数，比如提前提出一些系数预处理而不是在循环内反复调用取模。

具体可以看代码。
:::

```cpp
#include<bits/stdc++.h>
#define int unsigned long long
#define pb push_back
using namespace std;
const int N=1e3+5,mod=998244353,B=64;
struct node{int w[B][2][2];}ts[N];
int n,a[N],fac[N],inv[N],siz[N],st[N];
vector<int>v[N];
vector<node>f[N];
int fpow(int a,int b){
	int ans=1;
	while(b){
		if(b&1)ans=ans*a%mod;
		a=a*a%mod,b>>=1;
	}
	return ans;
}
int calc(int x,int j){
	int res=0;
	for(int k=0;k<B;k++){
		int tmp=(f[x][j].w[k][1][0]+f[x][j].w[k][1][1])%mod;
		res=(res+(1ull<<k)%mod*tmp%mod)%mod;
	}
	return res;
}
void add(int &x,int y){x+=y;if(x>=mod)x-=mod;}
void sub(int &x,int y){x+=mod-y;if(x>=mod)x-=mod;}
void dfs(int x,int fa){
	siz[x]=1,f[x].resize(1);
	for(int k=0;k<B;k++)f[x][0].w[k][(a[x]>>k)&1][0]=1;
	for(auto to:v[x]){
		if(to==fa)continue;
		dfs(to,x);
		for(int j=0;j<siz[to];j++)st[j]=calc(to,j);
		for(int i=0;i<siz[x];i++){
			for(int j=0;j<siz[to];j++){
				int w=st[j]*inv[siz[to]-j]%mod;
				for(int k=0;k<B;k++){
					int g0=(f[to][j].w[k][0][0]+f[to][j].w[k][0][1]+mod-st[j])%mod;
					int g1=(f[to][j].w[k][1][0]+f[to][j].w[k][1][1])%mod;
					for(int p=0;p<=1;p++){
						int fx0=f[x][i].w[k][p][0],fx1=f[x][i].w[k][p][1];
						if(fx0){
							add(ts[i+j].w[k][p][0],fx0*w%mod);
							add(ts[i+j+1].w[k][p][1],fx0*g0%mod);
							add(ts[i+j+1].w[k][p^1][1],fx0*g1%mod);
						}
						if(fx1)add(ts[i+j].w[k][p][1],fx1*w%mod);
					}
				}
			}
		}
		siz[x]+=siz[to],f[x].resize(siz[x]);
		for(int i=0;i<siz[x];i++)f[x][i]=ts[i],memset(ts[i].w,0,sizeof(ts[i].w));
		vector<node>().swap(f[to]);
	}
	return;
}
signed main(){
	cin>>n,fac[0]=1;
	for(int i=1;i<=n;i++)cin>>a[i],fac[i]=fac[i-1]*i%mod;
	for(int i=0;i<=n;i++)inv[i]=fpow(i,mod-2);
	for(int i=1,x,y;i<n;i++)cin>>x>>y,v[x].pb(y),v[y].pb(x);
	dfs(1,0);
	int ans=0;
	for(int i=0;i<n;i++){
		int val=calc(1,i)*fpow(n-i,mod-2)%mod*fac[n-i]%mod;
		ans=(ans+val)%mod;
	}
	cout<<ans;
	return 0;
}
```
