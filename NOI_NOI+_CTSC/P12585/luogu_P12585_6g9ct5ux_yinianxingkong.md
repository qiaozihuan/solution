[P12585 「KTSC 2019 R1」广播站](https://www.luogu.com.cn/problem/P12585)。

题意：

> 给定序列 $x_i$，对于一个构造序列 $r_i$，$x_i$ 可以一步跳到 $[x_i-r_i,x_i+r_i]$。
>
> 序列 $r_i$ 对应权值 $\sum r_i^2$。
>
> 对于一个 $h$，说 $r_i$ 合法当且仅当存在一个点可以被所有点在 $k$ 步内可达。
>
> 你需要对 $h\in [1,n-1]$ 都找到最小权值。
>
> $n\le 120,V\le 10^8$。

---

感觉权值没有什么性质，单纯是防一手贪心。

$r_i$ 的取值只有 $O(n)$ 种。

显然跳的关系是棵树。

先分析性质。考虑树最深的叶子 $u$，它肯定是连向深度比它小的最近的点 $fa$。

考虑它跨过的这些点，根据上面说法这些个点肯定也是连向 $fa$。

换句话说我们把若干连续区间缩为单点，接下来亦是如此。

这说明存在一种方案子树对应区间。

设 $f_{l,r,rt,d}$ 表示区间构成以 $rt$ 为根的深度不超过 $d$ 的子树的最小代价。

考虑 $l$ 所属子树，也即一段前缀 $p$，那么就是从 $f_{l,p,u,d-1}$ 和 $f_{p+1,r,rt,d}$ 分别转移即可。

目前朴素实现复杂度 $O(n^6)$。注意到 $u$ 部分与 $r$ 无关，设 $g_{l,p,rt,d}$ 为满足上述条件的最小 $u$ 的代价。转移 $O(n^5)$。

有病的点是注意到你把 $rt$ 放区间内部显然是有病的。

直接设 $f_{l,rt,d}$ 和 $g_{rt,r,d}$，容易说明 $rt$ 在区间内的答案就是两个之和。

转移还是需要探讨一棵完整子树，但这棵子树可以拆了啊。对每个 $l,r,d,rt$ 预处理 $u$ 的最小值即可。

注意到对于固定 $l,r,d$，$u$ 可以斜率优化。$O(n^4)$。

---

还有一种更有道理的处理方法。原先我们的想法是对每个 $l,r,d,rt$ 处理 $u$，这个状态就是 $n^4$，只能基于优秀的转移去做。

但实际上，这里我们的枚举量还有一个 $p$ 表示分界。原先是定 $p$ 求 $u$，现在考虑定 $u$ 求 $p$。

此时只需要分别对 $l,u,d$ 和 $r,u,d$ 预处理最优的 $p$，枚举量 $n^4$。其余部分直接枚举 $u$ 即可转移。

转换枚举对象还是很有用的。

---

具体的转移方程还是看代码吧：

```cpp
/*
我忘却了所有悲剧，所见皆是奇迹。
*/
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
using namespace __gnu_pbds;
/*
cirno /se /se
furina /se /se
yanami /se /se
yamada /se /se
sayaka /se /se
konata /se /se
蓝仙未未 /se /se 
*/
#define il inline
#define vd void
#define bl bool
#define ll long long
#define ull unsigned ll
#define db double
#define ldb long db
#define pii pair<int,int>
#define fi first
#define se second
#define MP make_pair
#define pb push_back
#define N 125
#define INF 0x3f3f3f3f3f3f3f3fll
#define DEBUG cerr<<"\tfurina begin:\n"
#define END cerr<<"\tyanami end.\n"
vd answer(vector<ll>);
int n,a[N];
ll L[N][N],tL[N][N],R[N][N],tR[N][N],F[N][N],G[N][N];
il ll w(int i,int j){return 1ll*(a[j]-a[i])*(a[j]-a[i]);}
vd stations(vector<int>X){
	n=X.size();for(int i=1;i<=n;i++)a[i]=X[i-1];
	for(int l=1;l<=n;l++){
		for(int r=l;r<=n;r++){
			tL[l][r]=tR[l][r]=L[l][r]=R[l][r]=INF;
			if(r-l+1==1)tL[l][r]=tR[l][r]=0;
		}
	}
	vector<ll>ans;
	for(int d=1;d<=n-1;d++){
		for(int l=1;l<=n;l++){
			for(int k=l+1;k<=n;k++)F[l][k]=INF;
		}
		for(int r=1;r<=n;r++){
			for(int k=r-1;k;k--)G[k][r]=INF;
		}
		for(int len=1;len<=n;len++){
			for(int l=1,r=len;r<=n;++l,++r){
				if(l==r)L[l][r]=R[l][r]=0;
				else{
					for(int p=l;p<r;p++)F[l][r]=min(F[l][r],L[l][p]+tR[p+1][r]);
					for(int p=r;p>l;p--)G[l][r]=min(G[l][r],R[p][r]+tL[l][p-1]);
					for(int k=l+1;k<=r;k++)L[l][r]=min(L[l][r],F[l][k]+tL[k][r]+w(l,k));
					for(int k=r-1;k>=l;k--)R[l][r]=min(R[l][r],G[k][r]+tR[l][k]+w(k,r));
				}
			}
		}
		ll mn=INF;
		for(int rt=1;rt<=n;rt++)mn=min(mn,R[1][rt]+L[rt][n]);
		ans.pb(mn);
		for(int l=1;l<=n;l++){
			for(int r=l;r<=n;r++){
				tL[l][r]=L[l][r],L[l][r]=INF;
				tR[l][r]=R[l][r],R[l][r]=INF;
			}
		}
	}
	answer(ans);
}
/*
y^2=ax^3+bx+c 椭圆曲线保佑
TL: 2.0s
ML: 1GB
*/
/*
从小到大枚举 d： 
L[l][r] 表示 [l,r] 以 l 为根的最小代价。tL 是上一层的。 
L[l][r]=\min_{l<=p<k<=r}L[l][p]+tR[p+1][k]+tL[k][r]+w(l,k)
L[l][r]=\min_{l<=p<k<=r}L[l][p]+tR[p+1][k]+tL[k][r]+w(l,k)
记 f[l][r]=\min_{l<=p<r}L[l][p]+tR[p+1][r] 即可。右边类似。 
*/
```
