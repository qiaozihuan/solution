> 给定 $n\times m$ 的矩阵 $g$，其中 $m$ 为偶数，满足 $g_{i,j}\in [0,K]$。
>
> 初始所有格子未被标记，Alice 和 Bob 轮流操作，Alice 先手，一次操作为：
>
> - 选择一个未标记的格子 $(i,j)$，选择一个整数 $x\in [0,K]$，令 $g_{i,j}\to x$，将第 $j$ 列所有格子标记。
>
> 当没有未标记格子时游戏结束，显然游戏一定进行 $m$ 次。
>
> 定义最终矩阵权值为：
> $$
> \sum_{i=1}^n\sum_{j=1}^{\frac{m}{2}}|g_{i,j}-g_{i,m-j+1}|
> $$
> Alice 希望最终权值最小，Bob 希望最终权值最大，双方均采取最优策略，求最终权值。
>
> $1\le n,m\le 2000,1\le K\le 10^9$。

发现权值只由对称列 $(j,m-j+1)$ 贡献，每一对列对之间互不影响。

很自然地，Bob 会在 Alice 操作某一列之后立即操作它的对称列，否则 Alice 可以用两次操作将其权值取到最大值。

于是形成 $\frac{m}{2}$ 轮独立游戏，Alice 现在这一列对中的某一列操作一次，Bob 随后在另一列操作一次，那么总答案就是每一对对称列的答案之和。

固定一对列，令 $L_i=g_{i,j},R_i=g_{i,m-j+1}$，原始贡献为 $S=\sum_{i=1}^n|L_i-R_i|$，记 $d_i=|L_i-R_i|$，Alice 可以选择先改左列/右列。

这两种情况完全对称，不妨假设 Alice 先改左列，选择将 $L_i$ 变成 $x\in [0,K]$：

- Bob 可以选择把 $R_i$ 改成 $y$，最终贡献为 $|x-y|$，Bob 想要它最大化，显然 $y$ 取 $0$ 或 $K$，最大贡献为 $S+\max(x,K-x)-d_i$。
- 否则选择改 $p\not=i$，贡献增量为 $\big(\max(L_p,K-L_p)-d_p\big)+|x-R_i|$，令 $c_p=\max(L_p,K-L_p)-d_p,C_i=\max_{p\not=i}c_p$，那么最大贡献为 $S+C_i+|x-R_i|-d_i$。

规范以下形式，于是我们要求 $F(val,C)=\min_{0\le x\le K}\max(\max(x,K-x),|x-val|+C)$。

如果 $C<0$，那么 $|x-val|+C<|x-val|\le \max(x,K-x)$，因此只需最小化 $\max(x,K-x)$，取 $\lceil\frac{K}{2}\rceil$。

否则 $C\ge 0$，考虑二分答案 $mid$，是否存在 $x$ 满足 $\max(x,K-x)\le mid\land |x-val|+C\le mid$，分别提供对 $x$ 的限制 $K-mid\le x\le mid\land val-(mid-C)\le x\le val+(mid-C)$，看这里两个区间是否有交集即可。

发现 $C_i$ 只可能取最大/次大值所以可以 $\mathcal{O}(n)$ 求出最大/次大值后，对每个 $i$ 进行 $\mathcal{O}(1)$ 查询。

时间复杂度 $\mathcal{O}(nm\log K)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 2e3 + 10;
const ll inf = 0x3f3f3f3f3f3f3f3f;

int n,m;
ll K,ans=0;
ll a[MAXN][MAXN],c[MAXN],d[MAXN];

bool check(ll mid,ll val,ll mx){
	return max(K-mid,val-(mid-mx))<=min(mid,val+(mid-mx));
}

int main(){
	freopen("game.in","r",stdin);
	freopen("game.out","w",stdout);
	scanf("%d%d%lld",&n,&m,&K);
	FL(i,1,n) FL(j,1,m) scanf("%lld",&a[i][j]);
	FL(j,1,m/2){
		ll res=inf,sum=0,mx1=-inf,mx2=-inf;
		FL(i,1,n) d[i]=abs(a[i][j]-a[i][m-j+1]),sum+=d[i];
		int id=0;
		FL(i,1,n){
			c[i]=max(a[i][j],K-a[i][j])-d[i];
			if(c[i]>mx1) mx2=mx1,mx1=c[i],id=i;
			else if(c[i]>mx2) mx2=c[i];
		}
		FL(i,1,n){
			ll mx=(id==i?mx2:mx1);
			if(mx<0) res=min(res,sum-d[i]+(K+1)/2);
			else{
				ll l=max((K+1)/2,mx),r=K+mx,ps=-1;
				while(l<=r){
					ll mid=(l+r)>>1;
					if(check(mid,a[i][m-j+1],mx)) ps=mid,r=mid-1;
					else l=mid+1; 
				}
				res=min(res,sum-d[i]+ps);
			}
		}
		mx1=-inf,mx2=-inf,id=0;
		FL(i,1,n){
			c[i]=max(a[i][m-j+1],K-a[i][m-j+1])-d[i];
			if(c[i]>mx1) mx2=mx1,mx1=c[i],id=i;
			else if(c[i]>mx2) mx2=c[i];
		}
		FL(i,1,n){
			ll mx=(id==i?mx2:mx1);
			if(mx<0) res=min(res,sum-d[i]+(K+1)/2);
			else{
				ll l=max((K+1)/2,mx),r=K+mx,ps=-1;
				while(l<=r){
					ll mid=(l+r)>>1;
					if(check(mid,a[i][j],mx)) ps=mid,r=mid-1;
					else l=mid+1; 
				}
				res=min(res,sum-d[i]+ps);
			}
		}
		ans+=res;
	}
	printf("%lld\n",ans);
	return 0;
}
```
