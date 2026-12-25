提供一个神秘 $O(n\log^2n+\sum k\log n)$ 的做法。

## 题目大意

给定若干个点，我们要求出一个点的排列顺序，每个点有区间 $[l_i,r_i]$ 表示这个点存在于这个区间，有 $m$ 组限制，每组限制形如给定 $k$ 个点，以及一个位置 $x$，要求这 $k$ 个点在最终排列的相对顺序不变，且存在于这个位置 $x$ 的不在这 $k$ 个点之中的点要在这 $k$ 个点之后。

$1\leq n,m\leq10^5,\sum k\leq10^6$。

## 题目分析

不难想到对于一个点，我们把限制拆成两部分，一部分是这个数在 $k$ 个点中出现过，这就要求这个限制中，第 $i$ 个点最终要在第 $i-1$ 个点之后出现，这个可以建有向边拓扑来实现。

另外一部分是这个点在某个限制中未出现，但是限制的位置被这个点的区间包含，但是这部分我们没办法暴力建边，因为未出现的点的数量非常多。

我们下述称一个限制被满足表示的是在这组限制中出现的 $k$ 个点，已经被加入到了最终答案中。

考虑线段树优化建图，一个点向它对应的区间连边，表示这个区间内所有不包含 $i$ 的限制都已经满足了，才能做当前这个点，这样做的难点在于如何处理不包含 $i$。

然后接下来的处理方法和其他题解出现了分歧。

我们考虑那 $\log n$ 个线段树上对应 $[l_i,r_i]$ 的节点，设 $fi$ 表示的是在这个区间内的限制，有多少个不包含 $i$ 节点，那么你会发现，当且仅当这个区间内满足了的限制个数恰好 $=f_i$ 的时候，这个区间对 $i$ 没有任何影响。

原因是对于包含 $i$ 的限制，我们一定没法在加入 $i$ 之前满足，而不包含 $i$ 的限制，一定形如要求限制内所有的点都在 $i$ 之前出现，所以我们只需要计算出来 $f_i$ 即可。

这个东西是平凡的，你算出来整个区间的总限制次数，再用树状数组计算区间内包含 $i$ 的限制数即可，可以离线之后对值域扫描线。

最后的问题是我们如何去判断一个数能够入队了，因为我们和常规线段树优化建图不太一样，第二种情况的图并没实际建出来，而是对线段树上每个节点挂了若干个 $f_i$ 表示满足限制带来的影响，注意到 $f_i$ 越小肯定越容易满足，所以我们把每个线段树节点上的 $f_i$ 排序之后，每次修改判断一下最小值是否合法即可。

修改是只要某个限制最后一个数被加入到了答案中，就把这个限制对应的每个线段树区间权值都增加。

一个点只有一二两种情况的度数都清空了才会入队，所以两种情况更改度数的时候都判断一下就好。

复杂度是每个点挂一个区间 $[l_i,r_i]$，共计挂了 $O(n\log n)$ 个 $f$，还需要排序，预处理需要对 $\sum k$ 个点做树状数组，所以复杂度是 $O(n\log^2 n+\sum k\log n)$。

## Code

偷懒在每个树上的 $f$ 用的优先队列排序。

```cpp
#include <iostream>
#include <algorithm>
#include <cstdio>
#include <cstring>
#include <cmath>
#include <queue>
#include <vector>
using namespace std;
int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
const int N = 1e6+5;
int n,rt,m,z;
queue<int>q;
int deg[N],sz[N];
int lsh[N],l[N],r[N],ct;
struct dd{
	int x,y;
	bool operator<(const dd&u)const{
		return y>u.y;
	}
};
struct BIT{
	int c[N];
	int lowbit(int x){
		return x&(-x);
	}
	void upd(int x,int y){
		for(int i=x;i<=z;i+=lowbit(i)){
			c[i]+=y;
		}
	}
	int qry(int x){
		int res = 0;
		for(int i=x;i;i-=lowbit(i)){
			res+=c[i];
		}
		return res;
	}
	int ask(int l,int r){
		return qry(r)-qry(l-1);
	}
}B;
int pre[N];
struct seg{
	#define ls node[u].lc
	#define rs node[u].rc
	struct aa{
		int lc,rc,ct;
		priority_queue<dd>pos;
	}node[N*2];
	int tot;
	void build(int &u,int l,int r){
		u = ++tot;
		if(l==r){
			return;
		}
		int mid = (l+r)/2;
		build(ls,l,mid);
		build(rs,mid+1,r);
	}
	void clr(int u,int op=0){
		while(!node[u].pos.empty()){
			dd x = node[u].pos.top();
			
			if(x.y<=node[u].ct){
				deg[x.x]--;
//				if(x.x==279){
//					cout<<"UX:"<<u<<" "<<node[u].ct<<"\n";
//				}
				if(!deg[x.x]&&op){
					
					q.push(x.x);
				}
				node[u].pos.pop();
			}else{
				break;
			}
		}
	}
	void ins(int u,int l,int r,int ll,int rr,int x){
		if(l==ll&&r==rr){
//			if(x==279){
//				cout<<"LR:"<<u<<" "<<l<<" "<<r<<" "<<x<<" "<<pre[r]-pre[l-1]<<" "<<B.ask(l,r)<<"\n";				
//			}

			node[u].pos.push((dd){x,pre[r]-pre[l-1]-(B.ask(l,r))});
			deg[x]++;
			clr(u);
			return;
		}
		int mid = (l+r)/2;
		if(rr<=mid){
			ins(ls,l,mid,ll,rr,x);
		}else if(ll>mid){
			ins(rs,mid+1,r,ll,rr,x);
		}else{
			ins(ls,l,mid,ll,mid,x);
			ins(rs,mid+1,r,mid+1,rr,x);
		}
	}
	void upd(int u,int l,int r,int x){
		node[u].ct++;
		clr(u,1);
		if(l==r){
			return;
		}
		int mid = (l+r)/2;
		if(x<=mid){
			upd(ls,l,mid,x);
		}else{
			upd(rs,mid+1,r,x);
		}
	}
}T;
vector<int>E[N],G[N],P[N],in[N];
struct bb{
	int x,y;
}lim[N];
bool vis[N];
int main(){
	n = read();
	for(int i=1;i<=n;i++){
		l[i] = read();r[i] = read();
		lsh[++ct] = l[i];lsh[++ct] = r[i];lsh[++ct] = l[i]-1;
	}
	m = read();
	
	for(int i=1;i<=m;i++){
		lim[i].x = read();lim[i].y = read();
		int k = lim[i].y;
		while(k--){
			int x = read();
			in[i].push_back(x);
		}
	}
	sort(lsh+1,lsh+1+ct);
	z = unique(lsh+1,lsh+1+ct)-lsh-1;
	T.build(rt,1,z);
	
	for(int i=1;i<=n;i++){
		l[i] = lower_bound(lsh+1,lsh+1+z,l[i])-lsh;
		r[i] = lower_bound(lsh+1,lsh+1+z,r[i])-lsh;
	}
	for(int i=1;i<=m;i++){
		int x,k;
		x = lim[i].x;k = lim[i].y;
//		if(i==7076||i==7077){
//			cout<<"X:"<<x<<"\n";
//		}
//		cout<<"X:"<<x<<"\n";
//		x = lower_bound(lsh+1,lsh+1+z,x)-lsh;
		if(!k){
			continue;
		}
		int L=1,R=z,res=0;
		while(L<=R){
			int mid = (L+R)/2;
//			cout<<"MID:"<<mid<<" "<<lsh[mid]<<" "<<x<<"\n";
			if(lsh[mid]>=x){
				res = mid;
				R = mid-1;
//				L = mid+1;
			}else{
				L = mid+1;
//				R = mid-1;
			}
		}
		x = res;
//		cout<<"X:"<<x<<"\n";
//		if(x>=l[279]&&x<=r[279]){
//			cout<<"X:"<<x<<" "<<i<<"\n";
//		}
//		x = lower_bound(lsh+1,lsh+1+z,x)-lsh;
//		cout<<"X:"<<x<<"\n";
		pre[x]++;
		int lst = -1;
		lim[i] = (bb){x,k};
		int tt = 0;
		while(k--){
			int y = in[i][tt];G[y].push_back(x);tt++;
//			if(x==12507){
//				cout<<"Y:"<<y<<" "<<i<<" "<<l[279]<<" "<<r[279]<<"\n";
//			}
//			sz[y]++;
			if(lst!=-1){
				deg[y]++;
				E[lst].push_back(y);
			}
			lst = y;
		}
		P[lst].push_back(x);
//		if(x==10613){
//			cout<<"LST:"<<lst<<"\n";
//		}
	}
	for(int i=1;i<=z;i++){
		pre[i]+=pre[i-1];
	}
	for(int i=1;i<=n;i++){
		for(int x:G[i]){
			B.upd(x,1);
		}
		T.ins(rt,1,z,l[i],r[i],i);
		for(int x:G[i]){
			B.upd(x,-1);
		}
	}
//	cout<<"DEG:"<<deg[8788]<<"\n";
	for(int i=1;i<=n;i++){
//		cout<<"I:"<<i<<" "<<deg[i]<<"\n";
		if(!deg[i]){
//			cout<<"I:"<<i<<"\n";
			q.push(i);
		}
	}
	
	while(!q.empty()){
		int u = q.front();
		q.pop();
		if(vis[u]){
			continue;
		}
		vis[u] = 1;
		cout<<u<<" ";
		for(int x:E[u]){
			deg[x]--;
			if(!deg[x]){
				q.push(x);
			}
		}
		for(int x:P[u]){
			T.upd(rt,1,z,x);
		}
//		cout<<"DEG:"<<deg[279]<<"\n";
	}
//	cout<<"DEG:"<<deg[279]<<"\n"; 
	return 0;
}

```
