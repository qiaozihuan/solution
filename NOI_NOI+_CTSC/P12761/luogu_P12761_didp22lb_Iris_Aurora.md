> 给定 $n$ 个区间 $[a_i,b_i)$。
>
> 要求在整点 $1\sim m-1$ 中选尽量少的点，使得每个区间都至少包含一个点。
>
> 问最小点数和在点数最小前提下的方案数，对 $10^9+7$ 取模。
>
> $1\le T\le 100,\sum n\le 5\times 10^5$。

我们考虑删除所有包含别的区间的大区间后剩下的区间，记为 $I_i=[L_i,R_i)$，

有 $L_1<L_2<\cdots<L_n,R_1<R_2<\cdots<R_n$。

令 $f_i$ 表示覆盖前 $i$ 个区间所需的最少点数，$g_i$ 表示使用恰好 $f_i$ 个点覆盖前 $i$ 个区间的方案数，初始有 $f_0=0,g_0=1$。

首先令 $l=\max\{R_j\le L_i\}$，那么区间 $1\sim l$ 的 $R$ 都 $\le L_i$，肯定无法被位于 $[L_i,R_i)$ 中的点覆盖，于是 $f_{i}-f_l+1$。

考虑计算 $g$，首先 $g_i=g_l(R_i-L_i)$ 肯定是不对的，考虑设最右边的点为 $x$，最优方案里一定有 $x\in [L_i,R_i)$，令 $k=\max\{j|R_j\le x\}$，那么 $R_k\le x<R_{k+1}$，显然此时 $x$ 恰好不能覆盖区间 $1\sim k$，但可以覆盖区间 $k+1\sim i$。

于是对应分界点为 $k$ 时，先用 $f_k$ 个点覆盖前 $k$ 个区间，再增加点 $x$，总次数为 $f_k+1$，那么只有 $f_k=f_l$ 的 $k$ 可以贡献，记 $r=\max\{k<i|f_{k}=f_l\}$。

于是 $g_i=g_l(R_{l+1}-L_i)+\sum_{k=l+1}^{r}g_k(R_{k+1}-R_k)$。

然后对 $g_{k}(R_{k+1}-R_k)$ 累前缀和可以 $\mathcal{O}(1)$ 求出。

时间复杂度 $\mathcal{O}(n\log n)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define PII pair<int,int>
using namespace std;
const int MAXN = 5e5 + 10;
const int mod = 1e9 + 7;

int n,m;
PII a[MAXN];
int f[MAXN],g[MAXN],s[MAXN];

bool cmp(PII p,PII q){
	if(p.second!=q.second) return p.second<q.second;
	return p.first>q.first;
}

int main(){
	freopen("conductor.in","r",stdin);
	freopen("conductor.out","w",stdout);
	int Num;
	scanf("%d",&Num);
	while(Num--){
		scanf("%d%d",&m,&n);
		FL(i,1,n) scanf("%d%d",&a[i].first,&a[i].second);
		sort(a+1,a+n+1,cmp);
		int cnt=0,mx=0;
		FL(i,1,n)
			if(a[i].first>mx) mx=a[i].first,a[++cnt]=a[i];
		n=cnt;
		f[0]=0,g[0]=1;
		FL(i,1,n){
			int l=lower_bound(a+1,a+n+1,(PII){m+1,a[i].first+1},cmp)-a-1;
			int r=lower_bound(f+1,f+i,f[l]+1)-f-1;
			f[i]=f[l]+1;
			g[i]=((s[r]-s[l]+mod)%mod+1ll*g[l]*(a[l+1].second-a[i].first)%mod)%mod;
			s[i]=(s[i-1]+1ll*g[i]*(a[i+1].second-a[i].second)%mod)%mod;
		}
		printf("%d %d\n",f[n],g[n]);
	}
}
