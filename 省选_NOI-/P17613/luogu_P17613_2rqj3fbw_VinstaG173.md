根据熟知的事实：（整体或两两，两者等价）互质的勾股数组一定能够写成 $(a^2-b^2,2ab,a^2+b^2)$，其中唯一的偶数一定是 $2ab$。

并且我们又知道 $1$ 不属于任何正的勾股数组，因此一个勾股数组中的 $2^x$ 只可能等于 $2ab\times 2^y$。

又假设 $a>b$，可知 $a=2^{x-y-1},b=1$。从而勾股数组中的另一个数只可能为 $(a^2-b^2)\times2^y=2^{2x-y-2}-2^y$ 或 $(a^2+b^2)\times2^y=2^{2x-y-2}+2^y$。称这样的数为**合法数**。

因此我们在 $U=2\times10^{18}$ 的范围内这样的数最多只有 $O(\log^2 U)$ 个。预处理出 $2$ 的幂即可在每组询问中求出所有不超过 $N+M$，且满足 $x\le K$ 的合法数。称满足以上条件的数为**好数**，我们可以得到一个好数集。

对于这些好数，记录下它们对应的 $x$。由于唯一分解定理，其含 $2$ 的幂次 $y$ 固定后，$2x-y-2$ 随之确定，从而每个好数只能对应唯一的 $x$。

将这些好数排序，对于每个满足题目条件的 $A$，我们知道 $[A-M,A+M]$ 中包含至少对应两个不同的 $x$ 的好数，从而一定包含两个在排序后相邻的，且对应不同 $x$ 的好数。

因此我们只要找到每对相邻且对应不同 $x$ 的好数对 $l,r$，那么能够使得 $[A-M,A+M]$ 同时包含 $l,r$ 的 $A$ 所构成的区间便是 $[r-M,l+M]$。求所有这些区间的并，再与 $[1,N]$ 取交即可。

单次询问时间复杂度为 $O(\log^2 U\log\log U)$，空间复杂度 $O(\log^2 U)$，可以轻松通过。

一万年没写过代码了，写得很丑。代码里有一些错误想法的遗留痕迹，反正复杂度应该没假，能跑。

Code:
```cpp
int K;
ll N=2e18;
ll pw[70];
inline void init(){
	pw[0]=1;
	for(K=0;pw[K]<=N;++K)
		pw[K+1]=pw[K]*2;
}

ll n,m,k;
int cnt,pl,pr;
ll ans;
ll l,r,R;

struct num{
	ll vl;int od;
}a[3000007];
inline bool cmp(num x,num y){
	return x.vl<y.vl;
}

inline void solve(){
	cin>>n>>m>>k;cnt=0;ans=0;
	for(int i=2;i<=K;++i)
		for(int j=2;j<=i&&j<=k*2-2;j+=2){
			if(pw[i]-pw[i-j]<=n+m&&j/2+i-j+1<=k){
				a[++cnt].vl=pw[i]-pw[i-j];
				a[cnt].od=j/2+i-j+1;
			}if(pw[i]+pw[i-j]<=n+m&&j/2+i-j+1<=k){
				a[++cnt].vl=pw[i]+pw[i-j];
				a[cnt].od=j/2+i-j+1;
			}
		}
	
	sort(a+1,a+cnt+1,cmp);
	pl=pr=1;
	while(pr<=cnt&&a[pr].od==a[pl].od)++pr;
	if(pr<=cnt){
		l=a[pr].vl-m;
		r=a[pr-1].vl+m;
		R=min(r,n);
		ans+=max(R-max(l,1ll)+1,0ll);
	}for(pl=pr;pr<=cnt;pl=pr){
		while(pr<=cnt&&a[pr].od==a[pl].od)++pr;
		if(pr<=cnt){
			l=a[pr].vl-m;
			r=a[pr-1].vl+m;
			ans+=max(min(r,n)-max(l,R+1)+1,0ll);
			R=min(r,n);
		}
	}cout<<ans<<"\n";
}
```
