首先 $N,M\le 1000$，所以可以在 $O(NM\log N)$ 的复杂度之内预处理出第 $j$ 辆车到第 $i$ 个关键点的时间 $t_{i,j}$。具体地，每次将它们按照抵达上一个关键点的时间排序，然后求一个前缀最大值即可。

然后考虑第 $N+1$ 辆车（称其为 $P$） 从 $Y$ 时刻出发的移动过程。如果它全称没有受到其他车辆的影响，那么答案就是 $Y+LX$；

否则，如果它在 $(S_{i-1},S_{i})$ 内被另一辆车 $x$ 拖慢，那么它到达关键点 $i$ 的时间一定为 $t_{i,x}$。可以令 $f_{i,j}$ 代表从 $(S_{i},t_{i,j})$ 的位置出发，到达终点的时间，这样只要找到了第一个 $(i,x)$，就可以直接求出结果。

计算 $f_{i,j}$ 时，需要考虑所有比 $j$ 先出发的车辆 $k$，只要在任意一个关键点 $l$ 的时候 $k$ 跑到了 $P$ 前面那么 $P$ 就会在不晚于 $S_l$ 的时刻第一次被拖慢。

同时，我们可以不考虑这些 $k$ 之间的影响——因为如果慢车拖慢了快车，那么快车就不需要考虑了。

所以可以用李超线段树维护，每次二分第一次被影响的位置。

询问时也可以类似地进行二分，时间复杂度 $O((NM+Q)\log N\log M)$。

如果在询问时预处理出前 $i$ 辆车在第 $j$ 个位置的最大值，可以优化到 $O(NM\log N\log M+Q\log M)$，常数足够小，轻松通过。

```cpp
#include"overtaking.h"
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define lson (u<<1)
#define rson (u<<1|1)
const ll N=1007;
ll n,m,k,v[N],t[N][N],id[N],pos[N],f[N][N],p[N],val[N<<2];
pair<ll,ll> mx[N][N];
void modify(int u,int l,int r,ll x){
	int mid=l+r>>1;
	if (v[x]*pos[mid]+p[x]>v[val[u]]*pos[mid]+p[val[u]]) swap(val[u],x);
	if (l==r) return;
	if (v[x]<v[val[u]]) modify(lson,l,mid,x);
	if (v[x]>v[val[u]]) modify(rson,mid+1,r,x);
}
pair<ll,ll> query(int u,int l,int r,int x){
	if (l==r) return make_pair(v[val[u]]*pos[x]+p[val[u]],val[u]);
	int mid=l+r>>1;
	if (x<=mid) return max(make_pair(v[val[u]]*pos[x]+p[val[u]],val[u]),query(lson,l,mid,x));
	return max(make_pair(v[val[u]]*pos[x]+p[val[u]],val[u]),query(rson,mid+1,r,x));
}
void init(int L,int N,vector<ll> T,vector<int> W,int X,int M,vector<int> S){
	n=N;m=M-1;k=X;
	for (int i=1;i<=n;++i){
		t[0][i]=T[i-1];
		v[i]=W[i-1];
		id[i]=i;
	}
	for (int i=1;i<=m;++i) pos[i]=S[i];
	for (int i=1;i<=m;++i){
		sort(id+1,id+1+n,[&](const ll& x,const ll& y){return t[i-1][x]==t[i-1][y]?v[x]<v[y]:t[i-1][x]<t[i-1][y];});
		for (int j=1;j<=n;++j){
			int x=id[j];
			t[i][x]=max(t[i][id[j-1]],t[i-1][x]+v[x]*(pos[i]-pos[i-1]));
		}
	}
	for (int i=1;i<=n;++i) f[m][i]=t[m][i];
	for (int i=m-1;i;--i){
		for (int j=1;j<=n;++j) p[j]=t[i][j]-pos[i]*v[j];
		sort(id+1,id+1+n,[&](const ll& x,const ll& y){return t[i][x]==t[i][y]?v[x]<v[y]:t[i][x]<t[i][y];});
		memset(val,0,sizeof(val));
		for (int j=1;j<=n;++j){
			int x=id[j];
			if (j==1||t[i][x]!=t[i][id[j-1]]){
				int l=i+1,r=m,p=m+1;
				while(l<=r){
					int mid=l+r>>1;
					if (query(1,i+1,m,mid).first>=t[i][x]+k*(pos[mid]-pos[i])) p=mid,r=mid-1;
					else l=mid+1;
				}
				if (p<=m) f[i][x]=f[p][query(1,i+1,m,p).second];
				else f[i][x]=t[i][x]+k*(pos[m]-pos[i]);
			}
			else f[i][x]=f[i][id[j-1]];
			modify(1,i+1,m,x);
		}
	}
	for (int i=1;i<=n;++i) p[i]=t[0][i];
	sort(id+1,id+1+n,[&](const ll& x,const ll& y){return t[0][x]==t[0][y]?v[x]<v[y]:t[0][x]<t[0][y];});
//	for (int i=1;i<=n;++i) cout<<id[i]<<' ';cout<<endl;
	memset(val,0,sizeof(val));
	for (int i=1;i<=n;++i){
		modify(1,1,m,id[i]);
		for (int j=1;j<=m;++j) mx[i][j]=query(1,1,m,j);
	}
    return;
}
ll arrival_time(ll Y){
	int l=1,r=n,x=0;
	while(l<=r){
		int mid=l+r>>1;
		if (t[0][id[mid]]<Y) x=mid,l=mid+1;
		else r=mid-1;
	}
	if (x==0) return Y+pos[m]*k;
	l=1;r=m;int p=m+1;
	while(l<=r){
		int mid=l+r>>1;
		if (mx[x][mid].first>=Y+pos[mid]*k) p=mid,r=mid-1;
		else l=mid+1;
	}
//	cout<<x<<' '<<p<<' '<<mx[x][p].second<<endl;
	if (p==m+1) return Y+pos[m]*k;
	return f[p][mx[x][p].second];
}
```
