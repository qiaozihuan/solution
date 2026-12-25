首先这是点向区间连边的二分图匹配，无特殊性质的二分图匹配没办法高效模拟费用流。

考虑使用 Hall 定理，从大到小贪心加点并检查能否匹配。

要维护 $\max S-N(S)$，其中 $S$ 为连边区间，$N(S)$ 为区间并。

首先如果 $N(S)$ 不连续，可以对每个连通块分别考虑，因此可以将 $S-N(S)$ 放缩为 $f(S)=|S|-\max_{(l,r)\in S} r+\min_{(l,r)\in S} l$，并进一步放缩得到 $g(L,R)=|\{[l,r]|L\leq l\leq r\leq R\}|-(R-L+1)$。

拆到矩形上做，$(l,r)$ 的值表示 $g(l,r)$，由于我们只会进行 $n$ 次修改，修改一次可以 $O(n\log n)$，插入线段时，修改是矩形加，使用 $n$ 个线段树维护。

判断时不能进行修改，判据是矩形内有没有 $0$，考虑对每列预处理出最后的 $0$ 的位置 $pos$，然后再用一个线段树维护 $pos$，可以做到 $O(n^2\log n)$。

略微卡常。

```cpp
#include<bits/stdc++.h>
#pragma GCC target("sse3","sse2","sse")
#pragma GCC target("avx","sse4","sse4.1","sse4.2","ssse3")
using namespace std;
#define ll long long
int a[2005][2005];
vector<int> D[2005];
struct Sgt{
	struct node{
		int mx,tag;
	}t[8005];
	void pushup(int p){
		t[p].mx=max(t[p*2].mx,t[p*2+1].mx);
	}
	void fadd(int p,int v){
		t[p].mx+=v;
		t[p].tag+=v;
	}
	void pushdown(int p){
		if(t[p].tag){
			fadd(p*2,t[p].tag);
			fadd(p*2+1,t[p].tag);
			t[p].tag=0;
		}
	}
	void build(int p,int l,int r,int L){
		t[p].mx=-(l-L+1);
		if(l==r){
			return;
		}
		int mid=(l+r)/2;
		build(p*2,l,mid,L);
		build(p*2+1,mid+1,r,L);
	}
	int bound(int p,int l,int r){//最靠后0的位置
		if(t[p].mx<0) return 0;
		if(l==r){
			if(t[p].mx>=0) return l;
			else return 0; 
		}
		pushdown(p);
		int mid=(l+r)/2;
		if(t[p*2+1].mx>=0) return bound(p*2+1,mid+1,r);
		else return bound(p*2,l,mid);
		pushup(p);
	}
	void modify(int p,int l,int r,int ql,int qr,int v){
		if(ql<=l&&r<=qr){
			fadd(p,v);
			return;
		}
		pushdown(p);
		int mid=(l+r)/2;
		if(mid>=ql) modify(p*2,l,mid,ql,qr,v);
		if(mid<qr) modify(p*2+1,mid+1,r,ql,qr,v);
		pushup(p);
	}
	int query(int p,int l,int r,int ql,int qr,int R){
		if(t[p].mx<R) return 0;
		if(ql<=l&&r<=qr){
			return t[p].mx;
		}
		pushdown(p);
		int mid=(l+r)/2,res=0;
		if(mid>=ql) res=max(res,query(p*2,l,mid,ql,qr,R));
		if(mid<qr) res=max(res,query(p*2+1,mid+1,r,ql,qr,R));
		return res;
	}
	void modify(int p,int l,int r,int pos,int v){
		if(l==r){
			t[p].mx=v;
			return;
		}
		pushdown(p);
		int mid=(l+r)/2;
		if(mid>=pos) modify(p*2,l,mid,pos,v);
		else modify(p*2+1,mid+1,r,pos,v);
		pushup(p);
	}
}sgt[2005],pos;
int cnt[4000005];
vector<pair<int,int>> X[4000005];
void solve(int n, vector<vector<int>> A, ll& answer, vector<int>& solution){
	for(int i=0;i<n;i++){
		for(int j=0;j<=i;j++){
			a[i+1][j+1]=A[i][j];
			cnt[A[i][j]]++;
		}
	}
	for(int i=0;i<=n*(n+1)/2;i++){
		if(cnt[i]) X[i].reserve(cnt[i]); 
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=i;j++){
			X[a[i][j]].push_back({i,j});
		}
		sgt[i].build(1,i,n,i);
	}
	answer=0;
	int cnt=0;
	for(int v=n*(n+1)/2;v>=0;v--){
		if(!X[v].size()) continue;
		for(auto t:X[v]){
			int l=t.second,r=t.first;
			if(pos.query(1,1,n,1,l,r)<r){
				for(int i=1;i<=l;i++){
					sgt[i].modify(1,i,n,r,n,1);
					pos.modify(1,1,n,i,sgt[i].bound(1,i,n));
				}
				answer+=v,D[l].push_back(r),cnt++;
			}
			if(cnt==n) break;
		}
		if(cnt==n) break;
	}
	priority_queue<pair<int,int>> Q;
	for(int i=1;i<=n;i++){
		for(auto j:D[i]) Q.push({-j,i});
		auto t=Q.top();
		Q.pop();
		solution.push_back({a[-t.first][t.second]});
	}
}
```
