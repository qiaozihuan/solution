挺简单的，场上 30min 做出来了。

首先看这个题就大概能猜到和单调栈和笛卡尔树有关系。所以先考虑把 $l_i,r_i$ 转化成更好一点的限制。

考虑得到 $l_i$ 可以用单调栈处理，$l_i$ 本质上就是有多少元素在加进 $i$ 时出栈了。于是枚举 $i=n\to 1$，可以根据 $l_j=i$ 的个数还原出单调栈。

据此，我们又可以得到若干个形如 $a_i>a_j$ 的限制，具体地，若一个 $i$ 在 $j$ 加入时出栈，则 $a_i<a_j$。若 $j$ 的出栈进行完后，栈中还有元素，设栈顶为 $x$，则 $a_x<a_j$。

这样根据 $l_i,r_i$ 可以得到若干限制，连边则变成了拓扑序计数问题。但是 DAG 的拓扑序计数是经典 NP 问题。于是再进一步挖掘性质。

仔细想想，会发现其实是不可能有两个 $deg=0$ 且互相有影响的点入队的，这是因为如果有这样的两个点，又不存在 $a_i$ 相同，于是一定会有其中一个小于另一个。也就输说要不其中一个在另一个的子树内，要不两个点会被一个更小的 $a_i$ 隔开。

所以这个 DAG 本质上是一棵树，其实也就是笛卡尔树。剩下的就是树的拓扑序计数，简单 dp 计数即可。

code：

```cpp
bool Mbe;
int n,m,top,deg[N],a[N],b[N],st[N],frm[N],q[N];
int cur,dp[N],siz[N],dfn[N],rk[N];
bool vis[N];
int fac[N],ifac[N];
vector<int> E[N];
int tot,head[N];
struct node{
	int to,nxt;
}e[N<<2];
il void add(int u,int v){
	deg[v]++;
	e[++tot]={v,head[u]},head[u]=tot;
}
il int Mod(int x,int y){
	return x+y>=mod?x+y-mod:x+y;
}
il int binom(int x,int y){
	if(x<0||y<0||x<y){
		return 0;
	}
	return 1ll*fac[x]*ifac[y]%mod*ifac[x-y]%mod;
}
il int qpow(int x,int y){
	int ret=1;
	while(y){
		if(y&1){
			ret=1ll*ret*x%mod;
		}
		x=1ll*x*x%mod,y>>=1;
	}
	return ret;
}
void initFac(int n){
	fac[0]=1;
	rep(i,1,n){
		fac[i]=1ll*fac[i-1]*i%mod;
	}
	ifac[n]=qpow(fac[n],mod-2);
	drep(i,n-1,0){
		ifac[i]=1ll*ifac[i+1]*(i+1)%mod;
	}
}
void dfs(int u){
	dp[u]=1,vis[u]=1;
	for(int v:E[u]){
		if(vis[v]){
			continue;
		}
		dfs(v),siz[u]+=siz[v];
		dp[u]=1ll*dp[u]*dp[v]%mod*binom(siz[u],siz[v])%mod;
	}
	siz[u]++;
}
void Yorushika(){
	read(n);
	rep(i,1,n){
		int x;read(x);
		a[x]++;
	}
	drep(i,n,1){
		rep(j,1,a[i]){
			add(i,st[top--]);
		}
		if(top){
			add(st[top],i);
		}
		st[++top]=i;
	}
	rep(i,1,n){
		int x;read(x);
		b[x]++;
	}
	top=0;
	rep(i,1,n){
		rep(j,1,b[i]){
			add(i,st[top--]);
		}
		if(top){
			add(st[top],i);
		}
		st[++top]=i;
	}
	int rt=0;
	int l=1,r=0;
	rep(i,1,n){
		if(!deg[i]){
			q[++r]=i,rt=i;
		}
	}
	while(l<=r){
		int u=q[l++];
		dp[u]=1,rk[dfn[u]=++cur]=u;
		go(i,u){
			int v=e[i].to;
			frm[v]=u;
			if(!--deg[v]){
				q[++r]=v;
			}
		}
	}
	initFac(n);
	drep(i,n,1){
		int u=rk[i],v=frm[u];
		siz[u]++,siz[v]+=siz[u];
		dp[v]=1ll*dp[v]*dp[u]%mod*binom(siz[v],siz[u])%mod;
	}
	printf("%d\n",dp[rt]);
}
bool Med;
signed main(){
	int t=1;
	//read(t);
	while(t--){
		Yorushika();
	}
}
```
