[题](https://www.luogu.com.cn/problem/P11317)。一个神秘贪心做法，不用树剖或对顶堆，全程线性，只在对**一个**根求答案的过程会带一个 $\log$，目前[能够AC](https://www.luogu.com.cn/record/191416026)，希望被 hack 或被严谨证明是正确的。

首先任意指定一个根 $R$ 求出答案 $ans_R$，这是经典贪心问题，每次选择最大权链。对每个点预处理出 $f(u)$ 表示 $u$ 到所有叶子的链中边权和的最大值，$g(u)$ 表示这条链是从哪个儿子转移过来的。维护按 $f$ 排序的堆，初始加入根，至多 $k$ 次取出一个点沿着 $g$ 一直跳到叶子，在 $V'$ 中选上这个叶子，然后把这条链旁边的点全部加入堆中即可。

发扬人类智慧，我宣称换根后选出的 $k$ 个点中**至多有一个发生变化**。令 $S=\{x|x\in\operatorname{Path}(u,R),u\in V'\}$，一开始想的策略是
$$
ans_v=\begin{cases}ans_R+d&v\in V'\\ans_R&v\in S,v\not\in V'\\ans_R+\operatorname{dis}(v,S)&v\not\in S\end{cases}
$$
其中 $\operatorname{dis}(v,S)$ 表示 $v$ 到最近的 $x\in S$ 的距离，$d=\max_v\{\operatorname{dis}(v,S)\}$。这个一眼假的策略能通过样例。Hack（$k=2$，指定 $R=1$）：

![](https://cdn.luogu.com.cn/upload/image_hosting/ta3ay0v8.png)

$V'=\{2,5\}$，但是对于 $v=3/4$，将 $5$ 换成 $6$ 更优。考虑 $v\in S$（类似本例中 $v=3$）的情况，$v\not\in S$ 的情况类似。其本质是，$R$ 到 $v$ 的路径中 $\in E'$ 的边，会使得 $R$ 为根时的某个叶子在 $v$ 为根时不再最优，应该将这个叶子去掉改成 $d$ 对应的叶子。

我宣称，此时 $v$ 子树内**只有一个叶子** $l\in V'$。这是因为，$ans_R$ 中**只有一条经过 $v$ 的链**，如果 $V'$ 中出现了第二个在 $v$ 子树内的叶子 $r$，$r$ 到 $v$ 的决策就**不会受到换根影响**，既然 $R$ 为根时 $d$ 比 $r$ 劣，那么 $v$ 为根时 $d$ 就仍然比 $r$ 劣，并且 $R$ 的决策走到 $v$ 时会跳到 $l$ 而不是 $r$，说明 $v$ 为根时 $l$ 仍然比 $r$ 优。综上，你现在尝试把 $l$ 或 $r$ 删了换成 $d$ 必然不优。

于是调整策略，写成一般形式：
$$
ans_v=ans_R+\operatorname{dis}(v,S)+\max(0,d-f(c_v))
$$
其中 $c_v$ 表示 $S$ 中离 $v$ 最近的点，根据上面证明，求最近叶子距离直接用 $f$ 即可。本题的启发意义就在于，越一般化的式子，可能越接近正确答案。

最后是关于 $R$ 的选取。根据上面那个式子，$ans_R=\min_{v\in[1,n]}\{ans_v\}$，实质是，以上的全部讨论基于 $\forall v$，$v$ 为根时的答案包含点 $R$。怎么找到这样的 $ans_R$ 最小的 $R$ 呢？发扬人类智慧，我宣称使 $\max_{v\in[1,n]}\{\operatorname{dis}(R,v)\}$ 最小的 $R$ 即为所求。交一发，过了！

```cpp
#include <cstdio>
#include <vector>
#include <queue>
#include <cstring>
#include <algorithm>
#define ll long long

using namespace std;

const int N=114514;

struct edg{int v,w;};vector<edg> vc[N];

ll f[N],F[N]={(ll)1e18};int g[N];

struct cmp{bool operator()(const int &x,const int &y){return f[x]<f[y];}};
priority_queue<int,vector<int>,cmp> q;

int fa[N],R;

void dfs(int u,int l){
	fa[u]=l;for(auto[v,w]:vc[u]) if(v!=l) dfs(v,u),f[u]=max(f[u],f[v]+w);
}

void dsf(int u){
	if(max(F[u],f[u])<max(F[R],f[R])) R=u;
	ll m=F[u];for(auto[v,w]:vc[u]) if(v!=fa[u]) F[v]=max(F[v],m+w),m=max(m,f[v]+w);
	reverse(vc[u].begin(),vc[u].end());
	m=F[u];for(auto[v,w]:vc[u]) if(v!=fa[u]) F[v]=max(F[v],m+w),dsf(v),m=max(m,f[v]+w);
}

void fsd(int u,int l){
	fa[u]=l;for(auto[v,w]:vc[u]) if(v!=l){
		F[v]=w;fsd(v,u);if(f[v]+w>f[u]) f[u]=f[v]+w,g[u]=v;
	}
}

ll d[N],cls[N],md;bool p[N];

void sfd(int u){
	md=max(md,d[u]);for(auto[v,w]:vc[u]) if(v!=fa[u]){
		if(p[v]) d[v]=0,cls[v]=v;
		else d[v]=d[u]+w,cls[v]=cls[u];
		sfd(v);
	}
}

bool chs[N];

//#include "xzr.hpp"

int main()
{
	//wxd;Xzr;
	int n,k;scanf("%d%d",&n,&k);
	for(int i=1,x,y,w;i<n;++i) scanf("%d%d%d",&x,&y,&w),vc[x].push_back({y,w}),vc[y].push_back({x,w});
	dfs(1,0);dsf(1);memset(f,0,sizeof(f));fsd(R,0);q.push(R);
	F[R]=0;for(int u=1;u<=n;++u) f[u]+=F[u];
	ll ans=0;while(k&&!q.empty()){
		int u=q.top();q.pop();ans+=f[u];
		while(vc[u].size()>1){
			for(auto[v,w]:vc[u]) if(v!=fa[u]&&v!=g[u]) q.push(v);
			p[u]=1;u=g[u];
		}p[u]=chs[u]=1;--k;
	}
	cls[R]=R;sfd(R);
	for(int u=1;u<=n;++u) printf("%lld\n",ans+d[u]+max(0ll,md-f[cls[u]]+F[cls[u]]));
}
```
