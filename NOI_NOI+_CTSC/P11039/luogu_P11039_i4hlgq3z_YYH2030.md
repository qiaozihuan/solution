>题意：给定一棵有根树和它的一个点集，问有多少种有根树满足对于点集内任意两个点在原树和新树上的 LCA 编号相同。

看到要求点集与 LCA，很容易想到和虚树有关，于是原题转化为给定点集在原树和新树上形成的虚树相同。

那么先把原树上的虚树建出来，令它的点集为 $V$，大小 $k=|V|$。

考虑把剩下的点往树上插，先考虑在虚树的边上插了 $i$ 个点，那么就有 $\binom{n-k}{i}$ 的方案数，接着考虑如何插，由于每插入一个点树边就多一条，于是方案数也就是 $\prod_{j=0}^{i-1} (k-1+j)=\frac{(k+i-1)!}{(k-1)!}$，于是总方案数即为 $\binom{n-k}{i}\cdot \frac{(k+i-1)!}{(k-1)!}$。

接着考虑剩下的 $n-k-i$ 个点。这些点不能插入到虚树的边上（否则会改变 LCA 关系），只能以子树的形式挂在已有的 $k+i$ 个点下方。

由 Prufer 序列的性质，将 $n-k-i$ 个有标号的点挂在 $k+i$ 个已有点下方形成有根森林的方案数为 $(k+i)\cdot(k+i+n-k-i)^{n-k-i-1}=(k+i)\cdot n^{n-k-i-1}$。

因此，枚举 $i$ 后总方案数为：

$$Ans=\sum_{i=0}^{n-k}\binom{n-k}{i}\cdot\frac{(k+i-1)!}{(k-1)!}\cdot(k+i)\cdot n^{n-k-i-1}$$

其中当 $i=n-k$ 时，$n^{n-k-i-1}=n^{-1}$ 应替换为 $\frac{1}{k+i}$，即该项方案数为 $\binom{n-k}{n-k}\cdot\frac{(n-1)!}{(k-1)!}\cdot 1=\frac{(n-1)!}{(k-1)!}$。

设虚树上点 $v$ 的度数为 $d_v$（对于虚树的根，定义 $d_{root}=d_{root}^{虚树}+1$，即算上根上方的虚拟边），则最终答案可化简为：

$$Ans=k\cdot\frac{(n-1)!}{(k-1)!}\cdot n^{n-k-1}\cdot\prod_{v\in V}\frac{1}{(d_v-1)!}$$

复杂度 $\mathcal{O}(n\log n)$，瓶颈在于建立虚树。

:::info[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'
namespace yyh{
	const int MOD=998244353;
	int n,m;
	struct node{
		int to,next;
	}e[2000005];
	int cnt,head[1000005];
	void add(int u,int v){
		e[++cnt].to=v;
		e[cnt].next=head[u];
		head[u]=cnt;
	}
	bool v[1000005];
	int c[1000005],inv[1000005];
	int ksm(int p,int m){
		if(m<0)return ksm(ksm(p,-m),MOD-2);
		int h=1;
		while(m){
			if(m&1)h=h*p%MOD;
			p=p*p%MOD;
			m>>=1;
		}
		return h;
	}
	int fa[1000005][21],dep[1000005],dfn[1000005],h;
	void dfs(int x){
		v[x]=1;
		dfn[x]=++h;
		for(int i=head[x];i;i=e[i].next){
			int j=e[i].to;
			if(!v[j]){
				fa[j][0]=x;
				dep[j]=dep[x]+1;
				dfs(j);
			}
		}
	}
	int lca(int x,int y){
		if(x==y)return x;
		if(dep[x]<dep[y])swap(x,y);
		for(int i=20;i>=0&&dep[x]!=dep[y];i--)
			if(dep[fa[x][i]]>=dep[y])x=fa[x][i];
		if(x==y)return x;
		for(int i=20;i>=0&&fa[x][0]!=fa[y][0];i--)
			if(fa[x][i]!=fa[y][i]){
				x=fa[x][i];
				y=fa[y][i];
			}
		return fa[x][0];
	}
	bool cmp(int x,int y){
		return dfn[x]<dfn[y];
	}
	int a[2000005];
	signed main(){
		cin>>n>>m;
		c[0]=1;
		for(int i=1;i<=n;i++)c[i]=c[i-1]*i%MOD;
		inv[n]=ksm(c[n],MOD-2);
		for(int i=n-1;i>=0;i--)inv[i]=inv[i+1]*(i+1)%MOD;
		for(int i=2;i<=n;i++){
			int u;
			cin>>u;
			add(u,i);
			add(i,u);
		}
		dep[1]=1;
		dfs(1);
		for(int i=1;i<=20;i++)
			for(int j=1;j<=n;j++)
				fa[j][i]=fa[fa[j][i-1]][i-1];
		for(int i=1;i<=m;i++)cin>>a[i];
		sort(a+1,a+m+1,cmp);
		int t=m;
		for(int i=1;i<t;i++)a[++m]=lca(a[i],a[i+1]);
		sort(a+1,a+m+1,cmp);
		m=unique(a+1,a+m+1)-a-1;
		int k=m;
		if(k==n){
			cout<<1<<endl;
			return 0;
		}
		int q=n-k;
		int ans=0;
		int in=ksm(n,MOD-2);
		int h=ksm(n,q-1);
		for(int i=0;i<=q;i++){
			int tmp=c[q]*inv[i]%MOD*inv[q-i]%MOD;
			tmp=tmp*c[k+i]%MOD*inv[k-1]%MOD*h%MOD;
			ans=(ans+tmp)%MOD;
			h=h*in%MOD;
		}
		cout<<ans<<endl;
		return 0;
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	yyh::main();
	return 0;
}
```

:::
