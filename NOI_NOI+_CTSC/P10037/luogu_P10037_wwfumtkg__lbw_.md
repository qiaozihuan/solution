我们考虑在 $v$ 确定后如何得到答案.

为了方便,将题目中的 $v$ 取相反数,$M_i$ 表示 $v$ 的前缀和前 $i$ 项最小值.

容易发现,若我们选取了一定的节点,则我们想要尽可能把热量传递到这些点.

如果点 $u$ 满足 $M_{dep_u}\leq0$ 则这个点是有可能被传到的,否则热量还没传到这个点已经冷死了.

另一个限制是 $k$ 的热量的分配,每个点必须被分配到 $M_t$ 热量.

于是写出如下暴力:

```cpp
IV calc(){
	F(i,1,t)M[i]=M[i-1]+v[i];
	F(i,1,t)M[i]=max(M[i],M[i-1]);i64 cnt=1;
	F(i,2,n)if(M[min(dep[i]-1,t)]==0)cnt++;
	i64 v;if(!M[t])v=n;else v=min(k/M[t],n);ans+=min(cnt,v);
}
IV dfs(i64 u){
	if(u==t+1)return calc();
	F(i,-m,m)v[u]=i,dfs(u+1);
}
```

现在考虑如何优化,记 $\sum\limits_{dep_i-1\leq k}1$ 为 $\textsf{sum}_k$.

我们关心两个数的值: $M_t$ 和 $M$ 首次大于 $0$ 的位置.

根据经验,前缀和的最小值如果倒着 dp 会很好做,每次让 $M\to\max(M+v,0)$ 即可,但这跟 $M$ 首次大于 $0$ 的限制冲突.

于是设 $f_{i,j}$ 表示在 $i$ 时刻前缀和第一次大于 $0$,前缀和等于 $j$ 的方案数$(j\leq m)$,$g_{i,j}$ 表示倒着做 $i$ 次,$M=j$ 的方案数.

$f,g$ 可以用前缀和优化 dp 在 $\mathcal{O}(mt^2)$ 内计算.

特判掉 $M_t=0$ 的情况,答案即为:

$$\sum\limits_{p=0}^{t-1}\sum\limits_{x=1}^{m}\sum\limits_{i=0}^{mt}\min(\dfrac{k}{i+x},\textsf{sum}_p)f_{p,x}g_{n-p-1,i}$$

这时,枚举 $p$,对后两维做卷积,可以做到 $\mathcal{O}(mt^2\log m)$ 的复杂度.

但我们可以注意到 $k$ 这个**几乎**没用的数较小,于是对 $\dfrac{k}{i+x}$ 整除分块.

枚举前两维,整除分块后对 $i$ 的限制转为了上下界限制,前缀和优化即可.

时间复杂度 $\mathcal{O}(mt(\sqrt{k}+t))$.

```cpp
#include "assert.h"
mt19937_64 rnd(her1);
using i64 = long long;
IV cadd(i64&x,i64 val){x=(x+val)%cht;}
const int maxn = 3e5+5;vector<i64>G[maxn];
i64 n,m,t,k,dep[maxn],v[maxn],mn[maxn],ans,sum[maxn];
IV dfs(i64 u,i64 F){
	for(i64 v:G[u])if(v^F)dep[v]=dep[u]+1,dfs(v,u);
	dep[u]=max(dep[u]-1,0ll);sum[min(dep[u],t)]++;
}
const i64 MAX = 500*50;
i64 f[505][MAX+5],g[505][MAX+5],s2[MAX+5],coef[505][505],pre[505][MAX+5];
IV init(){
	f[0][MAX]=1;
	F(i,1,t){
		s2[0]=f[i-1][0];
		F(j,1,MAX)s2[j]=f[i-1][j],cadd(s2[j],s2[j-1]);
		F(j,0,MAX){
			i64 l=max(j-m,0ll),r=min(j+m,MAX);
			f[i][j]=(s2[r]-(l?s2[l-1]:0)+cht)%cht;
		}
		F(ed,1,m)F(j,MAX-ed+1,MAX)cadd(coef[i-1][ed+j-MAX],f[i-1][j]);
	}
	g[0][0]=1;
	F(i,1,t){
		F(j,0,MAX)if(g[i-1][j]){
			i64 l=j-m,r=j+m;
			if(l<=0)cadd(g[i][0],g[i-1][j]*(1-l));
			l=max(l,1ll);cadd(g[i][r],g[i-1][j]),cadd(g[i][l-1],-g[i-1][j]);
		}
		D(j,MAX,1)cadd(g[i][j-1],g[i][j]);
	}
	F(i,0,t){
		pre[i][0]=g[i][0];
		F(j,1,MAX)pre[i][j]=(pre[i][j-1]+g[i][j])%cht;
	}
}
i64 L[maxn],R[maxn],V[maxn];
int main(){
	// freopen("1.in","r",stdin);
	// freopen("1.out","w",stdout);
	n=read();m=read();t=read();k=read();
	F(i,1,n-1){
		i64 u=read(),v=read();
		G[u].push_back(v);G[v].push_back(u);
	}
	
	dfs(1,0);F(i,1,t)sum[i]+=sum[i-1];init();
	i64 ans=0,tot=0;F(i,0,MAX)cadd(ans,f[t][i]*n);
	for(int l=1,r;l<=k;l=r+1)r=k/(k/l),L[++tot]=l,R[tot]=r,V[tot]=k/l;
	F(p,0,t-1)F(x,1,m)F(i,1,tot){
		i64 nl=L[i]-x,nr=R[i]-x;nl=max(nl,0ll);nr=min(nr,MAX);
		if(nl<=nr)cadd(ans,coef[p][x]*(pre[t-p-1][nr]-(nl?pre[t-p-1][nl-1]:0))%cht*min(sum[p],V[i]));
	}
	return cout<<(ans+cht)%cht,0;
}
```
