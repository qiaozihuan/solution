## Step 0 题意
> 给定一个长为 $n$ 的序列 $a_n$，静态查询区间 $[l,r]$ 内满足颜色种类数为奇数的子区间个数。
## Step 1 分析
扫描线是显然的，把区间挂在右端点上处理。
每次将右端点向右推，在已知 $1\sim i$ 的情况下就可以直接查询 $[l,i]$ 的信息，子区间的信息等价于查询历史版本和。

接下来思考怎么处理。

记 $a_i$ 前一次出现的位置为 $pre_i$，若不存在则 $pre_i=0$。新加入一个数 $a_i$ 时，序列中多出了 $i$ 个以 $i$ 为右端点的区间，$a_i$ 对这些区间产生贡献当且仅当这些区间的左端点 $>pre_i$。

答案的贡献与种类数的奇偶性相关，令线段树维护一个辅助数组 $b$，$b$ 中的数均为 $0/1$。

当前扫到 $i$ 时，将 $[pre_i+1,i]$ 内的 $0/1$ 翻转。$b_j$ 为 $1$ 表示区间 $[j,i]$ 符合要求，统计区间 $[l,i]$ 内 $1$ 的个数即可知道所有以 $i$ 为右端点的满足要求区间个数。

## Step 2 维护
按照历史和的惯例，我们维护一个有关信息的交换半群 $(\mathcal{D},+)$ 和 有关标记的半群 $(\mathcal{M},*)$，满足 $\mathcal{D}\times\mathcal{M}\rightarrow\mathcal{D}$，$\times$ 对 $(\mathcal{D},+)$ 具有分配率。这里 $\mathcal{D}=(ans,sum,len)$，表示区间历史和，区间和，区间长度。$\mathcal{M}=(tag,upd_0,upd_1)$，表示区间是否被翻转，区间未翻转的状态数，区间翻转的状态数。

对于 $\mathcal{D}+\mathcal{D}\rightarrow\mathcal{D}$，有 $(\mathcal{D1}_{ans}+\mathcal{D2}_{ans},\mathcal{D1}_{s}+\mathcal{D2}_s,\mathcal{D1}_{len}+\mathcal{D2}_{len})\rightarrow\mathcal{D}$

对于 $\mathcal{M}*\mathcal{M}\rightarrow\mathcal{M}$，有 $(\mathcal{M1}_{tag}\otimes\mathcal{M2}_{tag},\mathcal{M1}_{upd_0}+\mathcal{M2}_{upd_{\mathcal{M1}_{tag}}},\mathcal{M1}_{upd_1}+\mathcal{M2}_{upd_{\mathcal{M1}_{tag}\otimes 1}})\rightarrow\mathcal{M}$

其中 $\otimes$ 表示异或。

对于$\mathcal{D}\times\mathcal{M}\rightarrow\mathcal{D}$，有 $(\mathcal{D}_{ans}+\mathcal{D}_s*\mathcal{M}_{upd_0}+(\mathcal{D}_{len}-\mathcal{D}_s)*\mathcal{M}_{upd_1},\mathcal{D}_s*(\mathcal{M}_{tag}\otimes1)+(len-\mathcal{D}_s)*\mathcal{M}_{tag},len)\rightarrow\mathcal{D}$

似乎没有写成矩阵的必要？推起来还是很方便的，且矩阵中有许多无用转移，在 [	
P9990 [Ynoi Easy Round 2023] TEST_90](https://www.luogu.com.cn/problem/P9990) 会被卡常。

## Step 3 Code
```cpp
#include<bits/stdc++.h>
#define ll long long
inline ll read(){
	ll tmp=1,f=0;
	char a;
	while(!isdigit(a=getchar()))tmp=a=='-'?-1:tmp;
	do{f=(f<<3)+(f<<1)+(a^48);}while(isdigit(a=getchar()));
	return tmp*f;
}
inline void write(ll x){
	if(x<0)x=-x,putchar('-');
	if(x>9)write(x/10);
	putchar(x%10+'0');
}
namespace solve{
	const int N=1e6+5;
	int n,m,a[N],pre[N],pos[N];
	ll ans[N];
	struct SegmentTree{
		struct Tag{
			ll tag,upd[2];
			inline Tag operator*(const Tag &x)const{return {tag^x.tag,upd[0]+x.upd[tag],upd[1]+x.upd[tag^1]};}
		}M[N<<2];
		struct node{
			ll ans,s,len;
			inline node operator+(const node &x)const{return {ans+x.ans,s+x.s,len+x.len};}
			inline node operator*(const Tag &x)const{return {ans+s*x.upd[0]+(len-s)*x.upd[1],x.tag?len-s:s,len};}
		}D[N<<2];
		#define ls(p) p<<1
		#define rs(p) p<<1|1
		inline void pushup(int p){D[p]=D[ls(p)]+D[rs(p)];}
		inline void pushdown(int p){
			D[ls(p)]=D[ls(p)]*M[p],D[rs(p)]=D[rs(p)]*M[p];
			M[ls(p)]=M[ls(p)]*M[p],M[rs(p)]=M[rs(p)]*M[p];
			M[p]={0,0,0};
		}
		inline void build(int p,int l,int r){
			if(l==r)return D[p]={0,0,1},M[p]={0,0,0},void();
			int mid=l+r>>1;
			build(ls(p),l,mid),build(rs(p),mid+1,r);
			pushup(p);
		}
		inline void modify(int p,int l,int r,int L,int R){
			pushdown(p);
			if(L<=l and r<=R)return D[p]=D[p]*SegmentTree::Tag({1,0,0}),M[p]=M[p]*SegmentTree::Tag({1,0,0}),void();
			int mid=l+r>>1;
			pushdown(p);
			if(L<=mid)modify(ls(p),l,mid,L,R);
			if(R>mid)modify(rs(p),mid+1,r,L,R);
			pushup(p);
		}
		inline ll query(int p,int l,int r,int L,int R){
			pushdown(p);
			if(L<=l and r<=R)return D[p].ans;
			int mid=l+r>>1;
			pushdown(p);
			return R<=mid?query(ls(p),l,mid,L,R):L>mid?query(rs(p),mid+1,r,L,R):query(ls(p),l,mid,L,R)+query(rs(p),mid+1,r,L,R);
		}
	}T;
	std::vector<std::pair<int,int> >G[N];
	void main(){
		n=read();
		for(int i=1;i<=n;i++)pre[i]=pos[a[i]=read()],pos[a[i]]=i;
		m=read();
		for(int i=1;i<=m;i++){
			int l=read(),r=read();
			G[r].push_back({l,i});
		}
		T.build(1,1,n);
		for(int i=1;i<=n;i++){
			T.modify(1,1,n,pre[i]+1,i);
			T.D[1]=T.D[1]*SegmentTree::Tag({0,1,0}),T.M[1]=T.M[1]*SegmentTree::Tag({0,1,0});
			for(int j=0;j<G[i].size();j++)ans[G[i][j].second]=T.query(1,1,n,G[i][j].first,i);
		}
		for(int i=1;i<=m;i++)write(ans[i]),putchar('\n');
		return;
	}
};
int main(){
	solve::main();
	return 0;
}
```
