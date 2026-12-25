提供一种常数较大的 $O(n\log d)$ 数据结构解法。

对于一个固定的烤饼花费时间 $d$，答案是好求的，可以贪心。令 $f_i$ 表示第 $i$ 个顾客拿到烧饼的时间，有转移方程 $f_i=\max\{a_i,f_{i-1}+d\}$，此时答案为 $\sum_{i=1}^n (f_i-t_i)=\sum_{i=1}^nf_i-\sum_{i=1}^n t_i$。

注意到转移方程形式比较简洁，考虑一次性求出若干的 $d$ 的答案。令 $f_{i,d}$ 表示当烤饼花费时间为 $d$ 时，第 $i$ 个顾客拿到烤饼的时间，转移方程同上，即 $f_{i,d}=\max\{a_i,f_{i-1,d}+d\}$。不难发现一次 $f_{i-1,d}$ 到 $f_{i,d}$ 的转移形如，全局斜率 $+1$，全局取 $\max$。求  $\sum_{i=1}^n f_{i,d}$ 相当于在所有修改操作结束后查询单点历史和。利用一些线段树科技或许能做？这里推荐一种比较好懂~~好写~~的做法。

首先 $f_{i,d}$ 在 $i$ 固定时，随着 $d$ 增大而增大，所以全局取 $\max$ 操作可以通过线段树上二分转化为区间推平操作。进一步的，根据经典颜色段均摊理论，每次区间推平操作只会增加 $O(1)$ 个颜色段，减少 $O(n)$ 个颜色段，所以区间推平操作可以转化为区间加操作。

令 $f_{i,d}=k_d\times d+b_d$，则上述操作可以进一步细化为：对 $k$ 区间加，对 $b$ 区间加，查询第一个 $j$ 使得 $k_j\times j+b_j> v$，普通线段树容易实现。单点历史和则可以通过求出 $k_d$ 与 $b_d$ 的历史和得到。具体的，在 $k,b$ 上的区间加可以认为是在 $k,b$ 的历史和上的区间加，区别在于加的值要额外乘上 $(n-i+1)$，其中 $i$ 表示当前正在从 $f_{i-1,d}$ 转移到 $f_{i,d}$，可以认为是一个扫描线状物。

时间复杂度 $O(n\log d)$。

```cpp
#include <bits/stdc++.h>
#define fin(str) freopen(str,"r",stdin)
#define fout(str) freopen(str,"w",stdout)
#define ll long long
#define lc(rt) ((rt)<<1)
#define rc(rt) ((rt)<<1|1)
#define pii pair<int,int>
#define fir first
#define sec second
#define P(x,y) make_pair(x,y)
using namespace std;
bool MEM_BG;

const int maxn=1e6+5;
const int rng=1e6;

int n,m,tim;
ll t[maxn];

struct node{
	int l,r,type;
	ll val;
}lin[maxn<<2];
int ltot;

namespace SGT{
	const int maxc=(maxn<<2);
	ll max_k[maxc],max_b[maxc];
	ll add_k[maxc],add_b[maxc];
	
	set <pii> st_k,st_b;
	
	inline void build(int rt,int l,int r){
		if (rt==1){
			st_k.clear();
			st_b.clear();
			st_k.insert(P(1,rng));
			st_b.insert(P(1,rng));
		}
		max_k[rt]=max_b[rt]=add_k[rt]=add_b[rt]=0;
		if (l==r) return ;
		int mid=(l+r)>>1;
		build(lc(rt),l,mid);
		build(rc(rt),mid+1,r);
	}
	
	inline void ref(int rt,ll tag_add_k,ll tag_add_b){
		if (tag_add_k){
			max_k[rt]+=tag_add_k;
			add_k[rt]+=tag_add_k;
		}
		if (tag_add_b){
			max_b[rt]+=tag_add_b;
			add_b[rt]+=tag_add_b;
		}
	}
	
	inline void pushdown(int rt){
		ref(lc(rt),add_k[rt],add_b[rt]);
		ref(rc(rt),add_k[rt],add_b[rt]);
		add_k[rt]=add_b[rt]=0;
	}
	inline void pushup(int rt){
		max_k[rt]=max_k[rc(rt)];
		max_b[rt]=max_b[rc(rt)];	
	}
	
	inline void update_k(int rt,int l,int r,int ql,int qr,ll val){
		if (rt==1){
			lin[++ltot]=(node){ql,qr,0,1ll*(n-tim+1)*val};
		}
		if (l>=ql && r<=qr){
			ref(rt,val,0);
			return ;
		}
		pushdown(rt);
		int mid=(l+r)>>1;
		if (ql<=mid) update_k(lc(rt),l,mid,ql,qr,val);
		if (qr>mid) update_k(rc(rt),mid+1,r,ql,qr,val);
		pushup(rt);
	}
	inline void update_b(int rt,int l,int r,int ql,int qr,ll val){
		if (rt==1){
			lin[++ltot]=(node){ql,qr,1,1ll*(n-tim+1)*val};
		}
		if (l>=ql && r<=qr){
			ref(rt,0,val);
			return ;
		}
		pushdown(rt);
		int mid=(l+r)>>1;
		if (ql<=mid) update_b(lc(rt),l,mid,ql,qr,val);
		if (qr>mid) update_b(rc(rt),mid+1,r,ql,qr,val);
		pushup(rt);
	}
	inline ll query_k(int rt,int l,int r,int pos){
		if (l==r) return max_k[rt];
		pushdown(rt);
		int mid=(l+r)>>1;
		if (pos<=mid) return query_k(lc(rt),l,mid,pos);
		else return query_k(rc(rt),mid+1,r,pos);
	}
	inline ll query_b(int rt,int l,int r,int pos){
		if (l==r) return max_b[rt];
		pushdown(rt);
		int mid=(l+r)>>1;
		if (pos<=mid) return query_b(lc(rt),l,mid,pos);
		else return query_b(rc(rt),mid+1,r,pos);
	}
	inline ll query(int rt,int l,int r,int pos){
		if (l==r) return max_k[rt]*l+max_b[rt];
		pushdown(rt);
		int mid=(l+r)>>1;
		if (pos<=mid) return query(lc(rt),l,mid,pos);
		else return query(rc(rt),mid+1,r,pos);
	}
	inline void cover_k(int ql,int qr,ll val){
		auto it=st_k.upper_bound(P(ql,0));
		if (it!=st_k.begin()) it--;
		while (it!=st_k.end()){
			int L=it->fir,R=it->sec; it++;
			if (L>qr) break;
			if (L>=ql && R<=qr){
				ll org=query_k(1,1,rng,L);
				update_k(1,1,rng,L,R,val-org);
				st_k.erase(P(L,R));
			}else if (L>=ql && R>qr){
				ll org=query_k(1,1,rng,L);
				update_k(1,1,rng,L,qr,val-org);
				st_k.erase(P(L,R));
				if (R>qr) st_k.insert(P(qr+1,R));
			}else if (L<ql && R<=qr){
				ll org=query_k(1,1,rng,L);
				update_k(1,1,rng,ql,R,val-org);
				st_k.erase(P(L,R));
				if (L<ql) st_k.insert(P(L,ql-1));
			}else if (L<ql && R>qr){
				ll org=query_k(1,1,rng,L);
				update_k(1,1,rng,ql,qr,val-org);
				st_k.erase(P(L,R));
				if (L<ql) st_k.insert(P(L,ql-1));
				if (R>qr) st_k.insert(P(qr+1,R));
			}
		}
		st_k.insert(P(ql,qr));
	}
	inline void cover_b(int ql,int qr,ll val){
		auto it=st_b.upper_bound(P(ql,0));
		if (it!=st_b.begin()) it--;
		while (it!=st_b.end()){
			int L=it->fir,R=it->sec; it++;
			if (L>qr) break;
			if (L>=ql && R<=qr){
				ll org=query_b(1,1,rng,L);
				update_b(1,1,rng,L,R,val-org);
				st_b.erase(P(L,R));
			}else if (L>=ql && R>qr){
				ll org=query_b(1,1,rng,L);
				update_b(1,1,rng,L,qr,val-org);
				st_b.erase(P(L,R));
				if (R>qr) st_b.insert(P(qr+1,R));
			}else if (L<ql && R<=qr){
				ll org=query_b(1,1,rng,L);
				update_b(1,1,rng,ql,R,val-org);
				st_b.erase(P(L,R));
				if (L<ql) st_b.insert(P(L,ql-1));
			}else if (L<ql && R>qr){
				ll org=query_b(1,1,rng,L);
				update_b(1,1,rng,ql,qr,val-org);
				st_b.erase(P(L,R));
				if (L<ql) st_b.insert(P(L,ql-1));
				if (R>qr) st_b.insert(P(qr+1,R));
			}
		}
		st_b.insert(P(ql,qr));
	}
	inline int search(int rt,int l,int r,ll val){// note : fir > val
		if (l==r){
			if (max_k[rt]*l+max_b[rt]>val) return l;
			else return -1;
		}
		pushdown(rt);
		int mid=(l+r)>>1;
		if (max_k[lc(rt)]*mid+max_b[lc(rt)]>val) return search(lc(rt),l,mid,val);
		else return search(rc(rt),mid+1,r,val);
	}
};

ll sum,ans[maxn];

bool MEM_ED;
int main(){
	scanf("%d%d",&n,&m);
	for (int i=1;i<=n;i++) scanf("%lld",&t[i]),sum+=t[i];
	
	SGT::build(1,1,rng);
	for (int i=1;i<=n;i++){
		tim++;
		SGT::update_k(1,1,rng,1,rng,1);
		int pos=SGT::search(1,1,rng,t[i]);
		
		if (pos==-1){
			SGT::cover_k(1,rng,0);
			SGT::cover_b(1,rng,t[i]);
		}else{
			if (pos-1>=1){
				SGT::cover_k(1,pos-1,0);
				SGT::cover_b(1,pos-1,t[i]);
			}
		}
	}
	
	SGT::build(1,1,rng);
	int mem=ltot;
	for (int i=1;i<=mem;i++){
		if (!lin[i].type) SGT::update_k(1,1,rng,lin[i].l,lin[i].r,lin[i].val);
		else SGT::update_b(1,1,rng,lin[i].l,lin[i].r,lin[i].val);
	}
	
	for (int i=1,x;i<=m;i++){
		scanf("%d",&x);
		printf("%lld\n",SGT::query(1,1,rng,x)-sum);
	}
	
	cerr<<"Memory : "<<1.0*abs(&MEM_ED-&MEM_BG)/1048576<<" MB\n";
	return 0;
}
```
