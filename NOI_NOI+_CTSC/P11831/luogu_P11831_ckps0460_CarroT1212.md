脑子里不带 $\omega$ 被区分掉了，祭之。

---

题意：给定 DAG，每个点上有 $a_i,b_i$，各为排列。$q$ 次操作：交换 $a$ 两项；交换 $b$ 两项；询问一个点 $x$ 的后继中 $l\le a_y \le r$ 的 $y$ 的 $\max b_y$。$n\le 10^5$，$q\le 2\times 10^5$。

首先开局必须意识到的事情：DAG 后继信息如果要做到低于 $O(n^2)$，是很难存在 $\text{polylog}$ 的维护方式的。所以直接开始考虑暴力数据结构。

对于求 DAG 一个点有什么后继，直接选择 bitset。于是每个点的后继集合 $nxt_i$ 可以预处理 $O(\frac{nm}{\omega})$ 地得出。考虑每次询问知道 $nxt_x$ 之后要怎么办。

考虑能不能再把 $l \le a_y \le r$ 这个限制加到集合上，把集合进一步简化。也就是我们需要知道整张图上 $a_i\in [l,r]$ 的 $i$ 集合，设其为 $S_{l,r}$，相当于是一个 mask，把 $S_{l,r}$ 和 $nxt_x$ 与一下就知道最终可能被计入答案的点集了，设这个点集为 $nxt'_x$。

求 $S_{l,r}$ 还是非常可做的。在值域上维护。

+ 直接值域上线段树维护区间 bitset 的话空间是几倍的 $\frac{n^2}{\omega}$，不太行，可以经典地搞一个底层分块，把长度 $\le B$ 的区间暴力求，上面线段树维护，这样空间复杂度好多了。此处空间 $O(\frac{n^2}{\omega B})$，修改 $O(\log \frac{n}{B})$，查询 $O(B+\frac{n}{\omega}\log\frac{n}{B})$。$B$ 取几千左右较优。
+ 也可以分块。把 $[l,r]$ 拆成 $[1,l-1]$ 和 $[1,r]$ 异或起来，现在考虑前缀查询。设块长 $B$。维护整块 $\frac{n}{B}$ 个前缀的 bitset。空间 $O(\frac{n^2}{B\omega})$，修改 $O(\frac{n}{B})$，查询 $O(B)$。取 $B=\sqrt{n}$ 即可。

得到了 $nxt'_x$ 之后，现在问题就是，求 $nxt'_x$ 内的 $b_i$ 最大值。

可以用类似的结构。尝试每次求图上 $b_i\ge z$ 的 $i$ 集合 $T_z$：如果 $z$ 可能成为答案，那么 $T_z$ 和 $nxt'_x$ 的交集非空。一个很二分的形式。

+ 线段树：对 $b_i$ 也建一个和之前类似的底层分块上线段树。修改一样，查询就在这个线段树上二分即可。复杂度和 $a_i$ 部分一样。
+ 分块：这里比较自然的想法是维护整块后缀 bitset 然后二分找到最靠右的合法整块，之后暴力散块。修改 $O(\frac{n}{B})$，查询复杂度 $O(\frac{n}{\omega}\log \frac{n}{B}+B)$。$B$ 取几千左右较优。
  + 可以在现在的第一篇题解看到如何把 $\log$ 去了。

于是做完了。复杂度就是预处理加上 $q$ 乘上面几个东西加起来。不必算了。

这里是分块代码。$a_i$ 部分为了和后面统一所以维护的是后缀值。实现难度较低，大样例 5s，不用卡常。写得还是比较丑的，要是 $S,T$ 相似处理放到一起可以轻松做到 <2K。

```cpp
#include <bits/stdc++.h>
#define pb push_back
#define fi first
#define se second
using namespace std; bool MEM;
using ll=long long; using ld=long double;
using pii=pair<int,int>; using pll=pair<ll,ll>;
const int I=1e9,N=1e5+7,M=2e5+7,A=360,B=2000;
const ll J=1e18;
int type,n,q,m,a[N],b[N],aa[N],bb[N];
vector<int> e[N];
bitset<N> nxt[N],txn;
namespace S {
	const int K=A,L=N/K+7;
	int cl[L],cr[L],sz,bel[N];
	bitset<N> t[L];
	void ini() {
		sz=0;
		while (t[sz+1].reset(),sz*K+1<=n) {
			sz++,cl[sz]=(sz-1)*K+1,cr[sz]=min(sz*K,n);
			for (int i=cl[sz];i<=cr[sz];i++) bel[i]=sz;
		}
		for (int i=1;i<=n;i++) t[bel[a[i]]].set(i);
		for (int i=sz-1;i;i--) t[i]|=t[i+1];
	}
	void chn(int x,int y,int z) {
		for (int i=1;i<=bel[y];i++) t[i].reset(x);
		for (int i=1;i<=bel[z];i++) t[i].set(x);
	}
	void que(int x) {
		if (x>n) return;
		txn^=t[bel[x]+1]; for (int i=cr[bel[x]];i>=x;i--) txn.flip(aa[i]);
	}
}
namespace T {
	const int K=B,L=N/K+7;
	int cl[L],cr[L],sz,bel[N];
	bitset<N> t[L];
	void ini() {
		sz=0;
		while (t[sz+1].reset(),sz*K+1<=n) {
			sz++,cl[sz]=(sz-1)*K+1,cr[sz]=min(sz*K,n);
			for (int i=cl[sz];i<=cr[sz];i++) bel[i]=sz;
		}
		for (int i=1;i<=n;i++) t[bel[b[i]]].set(i);
		for (int i=sz-1;i;i--) t[i]|=t[i+1];
	}
	void chn(int x,int y,int z) {
		for (int i=1;i<=bel[y];i++) t[i].reset(x);
		for (int i=1;i<=bel[z];i++) t[i].set(x);
	}
	int que(bitset<N> &x) {
		int l=1,r=sz,mid,res=sz+1;
		while (l<=r) {
			mid=l+r>>1;
			if ((t[mid]&x).any()) res=mid,l=mid+1;
			else r=mid-1;
		}
		if (res==sz+1) return 0;
		else for (int i=cr[res];i>=cl[res];i--) if (x[bb[i]]) return i;
		return -1;
	}
}
void mian() {
	scanf("%d%d%d",&n,&m,&q);
	for (int i=1;i<=n;i++) e[i].clear(),nxt[i].reset();
	for (int i=1,x,y;i<=m;i++) scanf("%d%d",&x,&y),e[x].pb(y);
	for (int i=n;i;i--) { nxt[i][i]=1; for (int j:e[i]) nxt[i]|=nxt[j]; }
	for (int i=1;i<=n;i++) scanf("%d",&a[i]),aa[a[i]]=i;
	for (int i=1;i<=n;i++) scanf("%d",&b[i]),bb[b[i]]=i;
	S::ini(),T::ini();
	for (int opt,x,y,l,r;q--;) {
		scanf("%d%d",&opt,&x);
		if (opt<=2) {
			scanf("%d",&y);
			if (opt==1) S::chn(x,a[x],a[y]),S::chn(y,a[y],a[x]),swap(aa[a[x]],aa[a[y]]),swap(a[x],a[y]);
			else T::chn(x,b[x],b[y]),T::chn(y,b[y],b[x]),swap(bb[b[x]],bb[b[y]]),swap(b[x],b[y]);
		}
		else {
			scanf("%d%d",&l,&r);
			txn.reset(),S::que(l),S::que(r+1);
			txn&=nxt[x];
			cout<<T::que(txn)<<"\n";
		}
	}
}
bool ORY; int main() {
	// while (1)
	int t; for (scanf("%d%d",&type,&t);t--;)
	mian();
	cerr<<"\n"<<abs(&MEM-&ORY)/1048576<<"MB";
	return 0;
}
```

比较可惜，现场只能对着十几档带着各种性质的部分分干瞪眼最后拿暴力跑路，并没有真正发现如果丢到 bitset 上做的话后续优化其实非常自然。还是去 T3 搞了个森林才让 Day1 分数看起来也许还算合理。

感觉确实没在省选题里面见过带 $\omega$ 的正解复杂度。对 DS 题的认知还是跟时代脱节了。加训。
