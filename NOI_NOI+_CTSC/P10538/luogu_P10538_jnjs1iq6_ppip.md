巨大烂 $O(n\log^2 n)$ 做法。

首先将每个点按照相关的时间拆成一些点。指向它的边取到达时间，从它出发的点取离开时间，将所有不同的时间拿出来建虚点。然后将这些点按照时间排序后相邻的从较小的时间点向较大的连边。原图上的边则根据起止时间连对应点的该时间的虚点。记和某个点相关的时间为该点的时间戳。

可以认为这样建图后原图的点都不在了。注意到每条边都从时间戳小的点指向时间戳大的，所以该图是个 DAG，并且到每个点的时间可以认为是确定的（就是该点的时间戳，新加入的边视为等待），所以可以按照时间顺序求出每个点到达时的最小花费。

考虑如何转移。我们独立的考虑每个点拆出来的一系列虚点，注意到我们要做的是按时间顺序求出每个点的代价，每个点可以沿新边或旧边到达，并且对于每顿饭，只有这些时间完全在新边上度过时才需要支付代价。

旧边的贡献是容易计算的，而新边只需要考虑饭的代价。对于两个点 $i,j$ 满足 $t_i<t_j$（$t_i$ 为点 $i$ 的时间戳），其贡献为 $C(i,j)=T_u\times \left(\sum_{k=1}^W [t_i<L_k \wedge R_k<t_j]\right)$，其中 $u$ 为当前点属于的原图上的点。

可以用扫描线维护该贡献。具体地，按照时间从左到右扫描，每次统计扫描到点的答案，并新增它对之后点的贡献。设扫描到的时间为 $x$，维护两棵线段树，一棵对于位置 $y$ 维护 $\sum_{k=1}^W [x<L_k\wedge R_k<y]$，一棵维护每个位置的答案，即 $\max_{z\le x} f_z+C(z,y)$，其中 $f_z$ 为走旧边到达 $z$ 的最小代价。

每次扫描更新时，先更新第一棵线段树的值，然后对第二棵线段树打一个全局 tag，表示当前扫描时间 $x$ 走新边（即等待）到每个时刻的贡献。因为 $x$ 之前的时刻不会再被查询所以无需管它们。

第二棵线段树在两棵线段树结构相同的情况下标记可以直接用第一棵线段树的对应结点和两个常数 $T_u,f_z$ 表示。

这样有两个问题。

一是扫描过程中线段树会变化，对应的标记会出现问题，这可以通过持久化第一棵线段树解决。

第二是标记不支持合并，但是注意到两个标记的序列是单调的，因为维护的是走新边到这个点要吃几顿饭，同理两个标记的差也是单调的，所以两个标记只有一个交点，可以用李超线段树的方式维护。“只有一个交点”这件事本质上也是**决策单调性**。

然后不能对每个原图上的点分别跑扫描线，可以全局跑一个扫描线维护第一个线段树。为保证结构相同，每个结点上的第二棵线段树也需要开成全局的值域。

复杂度离散化后就是 $O(n\log^2 n)$，瓶颈在查询第二棵线段树，需要对每个标记进行一次 $O(\log n)$ 的查询。

```cpp
#include <bits/stdc++.h>
using namespace std;
using LL=long long;
constexpr int N(1e5),M(2e5),V(1e9);
vector<int> tms[N+5];
vector<pair<int,int>> e[M+5];
int tim[M+5],bl[M+5],ll[N+5];
int d[M+5];
LL f[M+5];
struct node1 {
	int l,r,md,tg;
} t[N*60];
int tot;
int modify(int p,int l,int r,int L=0,int R=V+1) {
	int q{++tot};
	t[q]=t[p];
	if (l<=L&&R<=r) {
		++t[q].tg;
		++t[q].md;
		return q;
	}
	int mid{L+R>>1};
	if (l<=mid) t[q].l=modify(t[p].l,l,r,L,mid),++t[q].md;
	if (r>mid) t[q].r=modify(t[p].r,l,r,mid+1,R);
	return q;
}
int query(int p,int k,int L=0,int R=V+1) {
	if (L==R||!p) return t[p].md;
	int mid{L+R>>1};
	return (k<=mid?query(t[p].l,k,L,mid):query(t[p].r,k,mid+1,R))+t[p].tg;
}
LL TL;
struct info {
	LL tg,f=1e18;
	int z;
	LL operator()() {
		return (t[z].md+tg)*TL+f;
	}
	void ml() {
		tg+=t[z].tg;
		z=t[z].l;
	}
	void mr() {
		tg+=t[z].tg;
		z=t[z].r;
	}
};
int rt[N+5];
struct node2 {
	int l,r;
	info d;
} tt[N*60];
int tot2;
void update(int &p,info d,int L=0,int R=V+1) {
	if (!p) {
		p=++tot2;
		tt[p].d=d;
		return;
	}
	int mid{L+R>>1};
	if (d()<=tt[p].d()) {
		swap(tt[p].d,d);
		if (L<R) {
			d.ml();
			update(tt[p].l,d,L,mid);
		}
	} else if (L<R) {
		d.mr();
		update(tt[p].r,d,mid+1,R);
	}
}
LL test(int p,int k,int L=0,int R=V+1) {
	if (L==R||!p) return tt[p].d();
	int mid{L+R>>1};
	LL ans{(query(tt[p].d.z,k,L,R)+tt[p].d.tg)*TL+tt[p].d.f};
	if (k<=mid) ans=min(ans,test(tt[p].l,k,L,mid));
	else ans=min(ans,test(tt[p].r,k,mid+1,R));
	return ans;
}
int RT[N+5],c[N+5];
long long solve(int n, int m, int w, vector<int> T,
				vector<int> X, vector<int> Y,
				vector<int> A, vector<int> B, vector<int> C,
				vector<int> L, vector<int> R) {
	T.insert(T.begin(),0);
	L.insert(L.begin(),0);
	R.insert(R.begin(),0);
	for (int i{0};i<m;++i) {
		++X[i];++Y[i];
		tms[X[i]].push_back(A[i]);
		tms[Y[i]].push_back(B[i]);
	}
	tms[1].push_back(0);
	tms[n].push_back(V+1);
	int cnt{1};
	for (int i{1};i<=n;++i) {
		sort(tms[i].begin(),tms[i].end());
		tms[i].erase(unique(tms[i].begin(),tms[i].end()),tms[i].end());
		ll[i]=cnt;
		for (auto v:tms[i]) {
			tim[cnt]=v;
			bl[cnt]=i;
			++cnt;
		}
	}
	auto get{[&](int x,int t){
		return lower_bound(tms[x].begin(),tms[x].end(),t)-tms[x].begin()+ll[x];
	}};
	for (int i{0};i<m;++i)
		e[get(X[i],A[i])].emplace_back(get(Y[i],B[i]),C[i]);
	iota(d+1,d+cnt,1);
	sort(d+1,d+cnt,[](int x,int y){return tim[x]<tim[y];});
	memset(f,0x3f,sizeof f);
	f[1]=0;
	iota(c+1,c+1+w,1);
	sort(c+1,c+1+w,[&](int x,int y){return L[x]<L[y];});
	for (int i{w};i>=1;--i)
		RT[i]=modify(RT[i+1],R[c[i]]+1,V+1);
	int CNT{1};
	for (int i{1};i<cnt;++i) {
		int u{d[i]};
		TL=T[bl[u]];
		while (CNT<=w&&tim[u]>=L[c[CNT]]) ++CNT;
		update(rt[bl[u]],info{0,f[u],RT[CNT]});
		f[u]=min(f[u],test(rt[bl[u]],tim[u]));
		for (auto [v,w]:e[u]) f[v]=min(f[v],f[u]+w);
	}
	return f[cnt-1]>1e16?-1:f[cnt-1];
}
```
