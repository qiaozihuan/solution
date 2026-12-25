### 思路

首先对于两个 $\operatorname{mex}$ 相同的区间，我们可以合并起来，且 $\operatorname{mex}$ 不变，所以问题转化成给定一个 $X$ 求最多能把一个区间划分为多少个 $\operatorname{mex}=X$ 的区间。

接下来就简单了，求出所有极小 $\operatorname{mex}$ 区间，因为每一种划分方式对应一种选择若干不交极小 $\operatorname{mex}$ 区间的方案，于是倍增贪心即可。

### 代码

```cpp
#include<bits/stdc++.h>
const int V=400000;
using namespace std;
int n,m,a[600010],rt[600010],cnt,mcnt,nxt[2000010][21];struct seg{int ls,rs,mi;}t[50000010];vector<int>A[400010];vector<array<int,3>>mex[600010];array<int,3>id[2000010];
void build(int &now,int l,int r){
	now=++cnt;if(l==r) return ;
	int mid=(l+r)>>1;build(t[now].ls,l,mid);build(t[now].rs,mid+1,r);
}
void modify(int &now,int l,int r,int x,int v){
	int tmp=now;t[now=++cnt]=t[tmp];if(l==r){t[now].mi=v;return ;}
	int mid=(l+r)>>1;if(x<=mid) modify(t[now].ls,l,mid,x,v);else modify(t[now].rs,mid+1,r,x,v);t[now].mi=min(t[t[now].ls].mi,t[t[now].rs].mi);
}
int query(int now,int l,int r,int x){
	if(l==r) return l;
	int mid=(l+r)>>1;if(t[t[now].ls].mi<x) return query(t[now].ls,l,mid,x);else return query(t[now].rs,mid+1,r,x);
}
vector<int>solve(int n,vector<int>&tA,int m,vector<pair<int,int>>&Q){
	::n=n;::m=m;build(rt[0],0,V);for(int i=0;i<=V;i++) A[i].push_back(0);for(int i=1;i<=n;i++) a[i]=tA[i-1]-1,A[a[i]].push_back(i),rt[i]=rt[i-1],modify(rt[i],0,V,a[i],i);
	for(int i=0;i<=V;i++) A[i].push_back(n+1);for(int i=1;i<=n;i++) mex[!a[i]].push_back({i,i,0});
	for(int i=2;i<=V;i++){
		for(auto j:mex[i-1]){
			int L=A[i-1][lower_bound(A[i-1].begin(),A[i-1].end(),j[0])-A[i-1].begin()-1];if(L) mex[query(rt[j[1]],0,V,L)].push_back({L,j[1],0});
			int R=A[i-1][lower_bound(A[i-1].begin(),A[i-1].end(),j[1])-A[i-1].begin()];if(R<=n) mex[query(rt[R],0,V,j[0])].push_back({j[0],R,0});
		}sort(mex[i].begin(),mex[i].end(),[&](auto x,auto y){return x[0]^y[0]?x[0]>y[0]:x[1]<y[1];});vector<array<int,3>>tmp;
		int R=1e9;for(auto j:mex[i]) if(j[1]<R){tmp.push_back(j);R=j[1];}mex[i]=tmp;
	}for(int i=0;i<=V;i++) for(auto &j:mex[i]) j[2]=++mcnt,id[mcnt]=j;
	for(int i=0;i<=V;i++) if(!mex[i].empty()){
		sort(mex[i].begin(),mex[i].end(),[&](auto x,auto y){return x[0]<y[0];});
		for(auto j:mex[i]){auto it=lower_bound(mex[i].begin(),mex[i].end(),(array<int,3>){j[1]+1,0,0});if(it!=mex[i].end()) nxt[j[2]][0]=(*it)[2];}
	}for(int j=1;j<=20;j++) for(int i=1;i<=mcnt;i++) nxt[i][j]=nxt[nxt[i][j-1]][j-1];
	vector<int>ans;for(int T=1;T<=m;T++){
		int l=Q[T-1].first,r=Q[T-1].second,X=query(rt[r],0,V,l);auto it=lower_bound(mex[X].begin(),mex[X].end(),(array<int,3>){l,0,0});if(it==mex[X].end()){ans.push_back(1);continue;}
		int u=(*it)[2],res=1;for(int i=20;~i;i--) if(nxt[u][i]&&id[nxt[u][i]][1]<=r) u=nxt[u][i],res+=(1<<i);ans.push_back(res);
	}return ans;
}
```
