喵喵题。

首先，因为任意两点间最多有一条路径不经过 $1$ 号点，那么如果删去 $1$ 号点，剩下的一定是一个森林，森林中每棵树都有至少一个点与 $1$ 有连边。

考虑 $\text{dfs}$ 序的意义，即深搜时排在每个点前面的点个数，而这个值是可以拆到每个点上的贡献的，具体地，若 $P(x,y)$ 表示随机选边深搜过程中 $x$ 在 $y$ 之前的概率，则 $dfn_u=\sum_vP(u,v)$。因为深搜一定是搜到底，所以在从 $1$ 开始进入到某棵树之后，不可能没搜完就返回 $1$，也就是说真正的遍历顺序是按照所有顺序进入每棵树，然后遍历完整棵树之后返回 $1$。

这启示我们把贡献拆为同一棵树内的贡献和树之间的贡献，容易发现树之间的贡献和具体点无关，仅于进入的概率有关。我们先考虑树内的贡献：

对于一棵有 $rs$ 个与 $1$ 相连的树 $T$，我们需要处理每个与 $1$ 有边的点为根时的情况。显然 $u$ 祖先节点排在 $u$ 前的概率是 $1$，$u$ 的后代节点排在 $u$ 前的概率是 $0$，剩余的节点，考察在他们的 $\text{lca}$ 处进行决策，因为我们只关注这对节点，因此先进入另一棵子树的概率时 $\frac{1}{2}$，该点一定会造成 $\frac{1}{2}$ 的贡献。记 $s1,s2$ 分别为当前根意义下 $u$ 的祖先节点个数（包括 $u$），$u$ 的子树大小（不包括 $u$），那么树内贡献为 $s1+\frac{(|T|-s1+s2)}{2}=\frac{|T|+s1-s2}{2}$。

但这样做显然可以被卡到 $O(n^2)$，注意到我们难求的是所有 $s1,s2$，$s2$ 可以通过关键点在 $u$ 的每个子树方向上的个数来快速求，$s1$ 的实际意义即 $u$ 与每个关键点的距离和，这个可以用经典拆距离和方法。那么树内部分就做到 $O(n)$ 了。

树间部分更加简单，考虑 $T_1$ 在 $T_2$ 前的概率，显然为 $\frac{rs(T_1)}{rs(T_1)+rs(T_2)}$，其权值为 $|T_1|$，因此对每棵树 $T_i$，树间贡献可以写为 $\sum_{j\ne i}\frac{|T_j|rs(T_j)}{rs(T_i)+rs(T_j)}$。这个值对 $T_i$ 中的所有点显然都是一样的。

直接求会被菊花卡掉（但是也能过），发现难点在于分母不同，因为 $\sum rs(T_i)\le n$，因此不同种类的 $rs(T_i)$ 只有 $O(\sqrt n)$ 个，枚举种类累加一下贡献即可。

显然上面分析所有涉及到除法的分母都只有 $O(n)$ 级别，线性预处理逆元即可做到 $O(n+m)$ 复杂度。

---

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
#define mod 998244353
#define int long long
using namespace std;

int n,m,cnt,cc;
int h[500005];
int bl[500005];
int rt[500005];
int rs[500005];
int rd[500005];
int rn[500005];
int mp[500005];
int sz[500005];
int ssz[500005];
int dep[500005];
int ans[500005];
int vis[500005];
int inv[1000005];
vector <int> G;
vector <int> g[500005];

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline void init(int u,int fa){
	bl[u]=cnt;
	vis[u]=1,sz[u]=1;
	dep[u]=dep[fa]+1;
	rn[cnt]++;
	if(mp[u]) rs[cnt]++,rd[cnt]+=dep[u],ssz[u]=1;
	for(int v:g[u]) if(v^fa) init(v,u),sz[u]+=sz[v],ssz[u]+=ssz[v];
	return ;
}

inline void dfs(int u,int fa,int ss,int rt){
	ans[u]-=(rs[rt]-ssz[u])*(sz[u]-1);
	ss+=ssz[u];
	if(mp[u]) cc++,ans[u]-=rn[rt]-1;
	ans[u]+=rs[rt]*dep[u]+rd[rt]-2*ss+rs[rt]*(rn[rt]+1);
	for(int v:g[u]){
		if(v==fa) continue;
		int x=cc;
		dfs(v,u,ss,rt);
		ans[u]-=(rn[rt]-sz[v]-1)*(cc-x);
	}
	ans[u]=(ans[u]%mod+mod)%mod;
	ans[u]=1+(ans[u]*inv[rs[rt]*2])%mod;
	return ;
}

signed main(){
	in(n),in(m);
	for(int i=1;i<=m;i++){
		int u,v;
		in(u),in(v);
		if(u>v) swap(u,v);
		if(u==1) G.emplace_back(v);
		else g[u].emplace_back(v),g[v].emplace_back(u);
	}
	inv[1]=1;
	for(int i=2;i<=n+n;i++) inv[i]=(mod-mod/i)*inv[mod%i]%mod;
	for(int v:G) mp[v]=1;
	for(int v:G) if(!vis[v]) rt[++cnt]=v,init(v,0);
	memset(vis,0,sizeof(vis));
	for(int i=1;i<=cnt;i++) dfs(rt[i],0,0,i),cc=0,vis[rs[i]]+=rn[i];
	for(int i=1;i<=n;i++) ans[i]-=rs[bl[i]]*rn[bl[i]]%mod*inv[rs[bl[i]]<<1]%mod;
	cc=0;
	for(int i=1;i<=n;i++) if(vis[i]) mp[++cc]=i;
	for(int i=1;i<=cc;i++)
		for(int j=1;j<=cc;j++)
			(h[mp[i]]+=inv[mp[i]+mp[j]]*mp[j]%mod*vis[mp[j]])%=mod;
	for(int i=1;i<=n;i++) ans[i]+=h[rs[bl[i]]];
	printf("1 ");
	for(int i=2;i<=n;i++) printf("%lld ",(ans[i]%mod+mod)%mod);
	puts("");

	return 0;
}
```
