思考如何刻画**任何两个城市之间的路径至多只有一条不经过首都**。

结论：**以首都为根的任意一棵 DFS 树外的边均为首都到其他一节点的边**。

证明：

考虑反证，即假设存在一条边连接 $u,v$ 且 $u,v$ 均不为首都。

这条边有两种情况。

* 若 $u,v$ 的 LCA 为根，不难发现 DFS 时一定会经过这条边，矛盾。
* 若 $u,v$ 的 LCA 不为根，不难发现这条边与 $u$ 到 LCA，$v$ 到 LCA 两条链组成一个环，环上任意两点均有两条不经过首都的路径，矛盾。

故所有边均为根到其他一节点。

------

考虑对每一个根的独立子树分别计算答案。

称子树内与根有边的点为**植入点**。

不难发现只要进入了这棵子树就一定会遍历完再出去。

考虑对于植入点 $u$ 和目标点 $v$，目标点 $v$ 期望经过几个点后到达。不难发现 $u$ 到 $v$ 路径上的所有点一定经过，以 $u$ 为根 $v$ 所在子树一定不经过。其他点均有**一半概率**经过。

证明：

不难发现到某个以 $u$ 为根，只要经过点 $w$，就一定会经过整个 $w$ 所在子树后才会离开。

对于 $u$ 到 $v$ 路径上的每个点，不难发现先经过 $v$ 所在子树和先经过任意一个其他子树的概率一样，故有一半概率会经过其他所有子树。

------

此时我们已经可以 $O(n^2)$ 计算了一个首都的子树的内部贡献。

考虑如何快速计算，即维护对于所有 $u$，$u$ 到 $v$ 距离和与 $v$ 所在子树大小和。可以使用简单树形 dp 计算，复杂度优化至 $O(n)$。


------

考虑计算首都的不同子树对每个点的贡献。对于两个植入点数量为 $a,b$ 的子树，计算先经过植入点数量为 $a$ 的子树，$\dfrac{\binom{a+b-1}{a-1}}{\binom{a+b}{a}}=\frac{a}{a+b}$。直接对于梅两个子树计算是 $O(n)$ 的。然而我们会发现**不同的子树植入点数量**是 $O(\sqrt{n})$ 级别的。于是我们可以先处理一遍将所有子树植入点数量为 $i$ 的所有子树大小和，于是就可以 $O(n\sqrt{n})$ 计算外部贡献。

------

总复杂度 $O(n\sqrt{n})$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
const int mod=998244353,inv2=(mod+1)/2;
int qp(int a,int b){
	if(b<0){
		return qp(qp(a,mod-2),-b);
	}
	int ans=1;
	while(b){
		if(b&1) (ans*=a)%=mod;
		(a*=a)%=mod;
		b>>=1;
	}
	return ans;
}
vector<int> vc[1000005];
int vis[1000005],ans[1000005],siz[1000005],dep[1000005],nr[1000005],sdep[1000005],udep[1000005],tag[1000005],padd,totc,tots;
vector<int> tr[1000005];
void dfs(int now){
	vis[now]=1;
	siz[now]=1;
	sdep[now]=nr[now]*dep[now];
	for(auto v:vc[now]){
		if(!vis[v]){
			tr[now].push_back(v);
			dep[v]=dep[now]+1;
			dfs(v);
			siz[now]+=siz[v];
			nr[now]+=nr[v];
			sdep[now]+=sdep[v];
		}
	} 
}
void dfs2(int now){
//	cout<<now<<" ";
	ans[now]=padd;
	for(auto v:tr[now]) (ans[now]+=nr[v]*qp(totc,-1)%mod*siz[v]%mod*inv2+(sdep[v]%mod+mod-dep[now]*nr[v]%mod)*qp(totc,-1)%mod*inv2)%=mod;
	for(auto v:tr[now]){
		udep[v]=(udep[now]+(sdep[now]%mod+mod-sdep[v]%mod)+mod-(nr[now]+mod-nr[v])*dep[now]%mod+totc+mod-nr[v])%mod;
		dfs2(v);
	}
	(ans[now]+=(totc-nr[now])*qp(totc,-1)%mod*(tots-siz[now])%mod*inv2%mod+udep[now]*qp(totc,-1)%mod*inv2)%=mod;
}
vector<int> avlen;
int tot[1000005],inv[2000005];
signed main(){
	int n,m; cin>>n>>m;
	for(int i=1;i<=2*n;i++) inv[i]=qp(i,mod-2);
	for(int i=1;i<=m;i++){
		int u,v; cin>>u>>v;
		vc[u].push_back(v);
		vc[v].push_back(u); 
		if(u==1||v==1){
			nr[u+v-1]=1;
		}
	}
	vis[1]=ans[1]=1;
	for(auto v:vc[1]){
		if(!vis[v]){
			dfs(v);
			tag[v]=1;
			if(!tot[nr[v]]) avlen.push_back(nr[v]);
			tot[nr[v]]+=siz[v];
		}
	}
	for(auto v:vc[1]){
		if(tag[v]){
			padd=2;
			for(auto u:avlen){
				(padd+=u*inv[u+nr[v]]%mod*tot[u])%=mod;
			}
//			cout<<padd<<" ";
			(padd+=mod-siz[v]*inv2%mod)%=mod;
//			cout<<padd<<"\n";
			totc=nr[v];
			tots=siz[v];
//			cout<<totc<<" "<<tots<<" "<<sdep[v]<<"\n";
			dfs2(v);
		}
	}
	for(int i=1;i<=n;i++) cout<<ans[i]<<" ";
	return 0;
}

```
