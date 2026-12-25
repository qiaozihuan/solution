# 题目大意
  给出长度都为 $n$ 的序列 $A$ 和 $B$，$A_i$ 只能和所有满足 $B_j \le A_i$ 且 $j \ne i$ 的 $B_j$ 配对，题目有保证对于每一个 $i$ 都满足 $A_i >B_i$，每次给出一个区间 $L$ 到 $R$，问其中能否两两匹配。

---
# 分析
不难想到建出二分图，每次跑完美匹配，但复杂度太劣，看回题面发现不需要具体给出匹配，故想到 Hall 定理

回顾一下 Hall 定理，一个二分图左部点个数小于等于右部点个数，那么它存在完美匹配的充要条件是：**对于任意一个左部点子集，其中所有点的邻域（即连向的右部点）构成的无重集合大小大于等于左部点子集大小**

可以尝试将数据形象化，将每一组 $A_i$ 和 $B_i$ 看作一条 $[B_i,A_i]$ 的线段，依旧在二分图上连边，默认左部点是 $A$ 序列，右部点是 $B$ 序列，暂且考虑全局，观察一下有哪些性质

首先，较为直接的一点是，如果一条线段孤零零的和别的线段都没有交，就不存在完美匹配，考虑证明：取出这个线段及其左边的所有线段，他们的左部点设有 $x$ 个，那么可以发现孤零零那条线段的 $B$ 不会出现在任何一个点的邻域中，所以最终邻域集合会小于 $x$

有了这个，可以推断出，想要有完美匹配，每条线段都必须和其他至少一条线段有交，那能否尝试将其拓展为充要性：只要每条线段和其他至少一条线段有交，就有完美匹配

考虑证明一下：随意取出一个集合，注意到邻域集合大小取决于右端点最大的那条线段的左端点能否被取到，将这条线段记作 key，讨论一下，① 当与 key 有交的线段也在集合中，那么 key 的左端点就也能被取到。② 当不在集合中，不管其右端点在 key 的哪个位置，它的左端点都能被 key 的右端点取到，为邻域贡献 $1$

证明完之后就好做了，每次给出一段区间，相当于有若干条线段，判断它们是不是至少都与一条线段有交即可

可以按编号从小到大，再从大到小分别扫一次，用权值线段树维护左边和右边第一个与当前线段有交的线段的编号，记为 $lb_i$ 和 $rb_i$。具体地，每次对一段区间赋值为当前编号，然后询问时取最大值即可

然后，对于不合法的 $L$ 和 $R$，肯定是 存在 $i$ 使得 $lb_i < L \le i \le R <rb_i$，转化为二维上的点和矩阵，扫描线即可

---
# 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef pair<int,int> pii;
const int N=5e5,Qmax=2e5;
int n,Q;
int lb[N+5],rb[N+5];
int lpos[N+5],rpos[N+5];
int c[N+5];
bool ans[Qmax+5];
vector<pii> qv[N+5],nv[N+5];
struct SGT{
	int maxx[(N<<3)+5],tag[(N<<3)+5];
	void push_up(int now){
		int lson=now<<1,rson=(now<<1)|1;
		maxx[now]=max(maxx[lson],maxx[rson]);
	}
	void push_down(int now){
		int lson=now<<1,rson=(now<<1)|1;
		int tt=tag[now];
		if(!tt)
			return ;
		maxx[lson]=maxx[rson]=tt;
		tag[lson]=tag[rson]=tt;
		tag[now]=0;
	}
	int query(int now,int L,int R,int x,int y){
		if(x<=L&&R<=y)
			return maxx[now];
		push_down(now);
		int mid=L+R>>1;
		int lson=now<<1,rson=(now<<1)|1;
		int res=0;
		if(x<=mid)
			res=max(res,query(lson,L,mid,x,y));
		if(y>mid)
			res=max(res,query(rson,mid+1,R,x,y));
		push_up(now);
		return res;
	}
	void update(int now,int L,int R,int x,int y,int val){
		if(x<=L&&R<=y){
			maxx[now]=tag[now]=val;
			return ;
		}
		push_down(now);
		int mid=L+R>>1;
		int lson=now<<1,rson=(now<<1)|1;
		if(x<=mid)
			update(lson,L,mid,x,y,val);
		if(y>mid)
			update(rson,mid+1,R,x,y,val);
		push_up(now);
	}
}tr1,tr2;
int lowbit(int x){
	return x&(-x);
}
void add(int pos,int val){
	while(pos<=n){
		c[pos]+=val;
		pos+=lowbit(pos);
	}
}
int query(int pos){
	int res=0;
	while(pos){
		res+=c[pos];
		pos-=lowbit(pos);
	}
	return res;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;++i)
		cin>>rb[i];
	for(int i=1;i<=n;++i)
		cin>>lb[i];
	for(int i=1;i<=n;++i){
		lpos[i]=tr1.query(1,1,2*n,lb[i],rb[i]);
		tr1.update(1,1,2*n,lb[i],rb[i],i);
	}
	for(int i=n;i>=1;--i){
		rpos[i]=n-tr2.query(1,1,2*n,lb[i],rb[i])+1;
		tr2.update(1,1,2*n,lb[i],rb[i],n-i+1);
	}
	for(int i=1;i<=n;++i){
		nv[lpos[i]+1].emplace_back(make_pair(i,1));
		nv[lpos[i]+1].emplace_back(make_pair(rpos[i],-1));
		nv[i+1].emplace_back(make_pair(i,-1));
		nv[i+1].emplace_back(make_pair(rpos[i],1));
	}
	cin>>Q;
	for(int i=1;i<=Q;++i){
		int x,y;
		cin>>x>>y;
		qv[x].emplace_back(make_pair(y,i));
	}
	for(int i=1;i<=n;++i){
		for(pii x:nv[i])
			add(x.first,x.second);
		for(pii x:qv[i])
			ans[x.second]=!query(x.first);
	}
	for(int i=1;i<=Q;++i){
		if(ans[i])
			cout<<"Yes\n";
		else cout<<"No\n";
	}
	return 0;
}
```
