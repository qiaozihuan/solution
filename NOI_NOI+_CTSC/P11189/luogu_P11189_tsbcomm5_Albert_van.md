[题](https://www.luogu.com.cn/problem/P11189)。高妙转化题，但还是被物竞女队大佬（前？）一眼了，具备榜前实力。

首先两个操作无前置条件且互不影响，不妨把操作一（子树加）放到全部操作二（链减）之后。容易发现，仅通过操作一能够将点权清零的充要条件：$a_1\le 0$，且 $\forall u\ne 1,a_u\le a_{\operatorname{fa}(u)}$（以下称后者为性质 $2$）。若点权序列 $a$ 不满足性质 $2$，那么无论如何进行操作二，性质 $2$ 都得不到满足（$a_{\operatorname{fa}(u)}-a_u$ 不会增大）。因此，对初始状态判错后，问题转化为：在维持性质 $2$ 的前提下，是否可以通过操作二把 $a_1$ 扣到 $0$ 或更小。

记 $d_u=a_{\operatorname{fa}(u)}-a_u$。直观感受到，任意 $u$ 子树（在操作二以 $u$ 为根时）存在一个操作次数上限，超过它会使得性质 $2$ 被破坏。考虑 DP，记 $f_u$ 表示这个上限，注意可能取到 $+\infty$。既然是上限，就可以二分求 $f_u$，尝试判定 $f_u=k$ 是否合法。每次操作为，**选中** $u$ 的一个儿子 $v$，保持 $d_v$ 不动，令剩下所有儿子 $w$ 的 $d_w$ 减去 $1$，$f_u$ 即为保持所有 $d_v\ge 0$ 的最多操作次数。为了保证所有 $v$ 子树内的操作仍然合法，我们规定 $v$ 被**选中**的次数 $\le f_v$，显然充分。

判定合法性不难，可以把“$k$ 轮，每一轮选中一个 $v$”转化为“全体减去 $k$，然后 $k$ 次选中某个 $d_v$ 加上 $1$”，注意每个 $v$ 选中次数上限 $f_v$。那么令 $\Delta_v=|d_v-k|[d_v-k<0]$，要求即为 $\Delta_v\le f_v$ 且 $\sum \Delta_v\le k$。最终只需看是否有 $f_1\ge a_1$ 。复杂度 $\mathcal O(n\log a_i)$，注意 $+\infty$ 的处理、以及 $k$ 的上界为 $\sum f_v$ 即可。

```cpp
#include <cstdio>
#include <vector>
#define ll __int128

template<class tp>void re(tp &x){
	x=0;int c=getchar();bool f=0;
	while(c<'0'||c>'9') f|=c=='-',c=getchar();
	while(c>='0'&&c<='9') x=(x<<3)+(x<<1)+(c^48),c=getchar();
	if(f) x=-x;
}

const int N=114514;const ll inf=(ll)1e18;

std::vector<int> vc[N];

ll a[N]={inf},f[N];

void dfs(int u){
	if(vc[u].empty()) return f[u]=inf,void();
	ll l=0,r=0;for(int v:vc[u]){dfs(v);if((r+=f[v])>inf) r=inf;};
	while(l<=r){
		ll k=l+r>>1,s=0;bool flg=0;
		for(int v:vc[u]){
			ll d=-a[u]+a[v]+k;if(d>f[v]){flg=1;break;}
			if(d>0) s+=d;
		}
		flg||s>k?r=k-1:(f[u]=k,l=k+1);
	}
}

int fa[N];

int main()
{
	int akcsp,T;re(akcsp);re(T);while(T--){
		int n;re(n);for(int i=2;i<=n;++i) re(fa[i]),vc[fa[i]].push_back(i);
		bool flg=0;for(int i=1;i<=n;++i) re(a[i]),flg|=a[i]>a[fa[i]];
		if(flg) puts("Shuiniao");
		else dfs(1),puts(f[1]>=a[1]?"Huoyu":"Shuiniao");
		for(int i=1;i<=n;++i) vc[i].clear();
	}
}
```
