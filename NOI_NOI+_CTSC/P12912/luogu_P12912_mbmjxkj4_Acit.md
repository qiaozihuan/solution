**思路**

正着不好做，那就倒着考虑。

$w_i$ 能被移出背包当且仅当此时 $\sum_{j=i+1}^{k} w_j < w_i$（$w$ 为此时剩余的数组）。这就启发我们维护后缀和数组。

记 $s_i=\sum_{j=i+1}^{n}w_j$，$d_i=s_i-w_i$，我们每次应选出最大的满足 $w_i>s_i$ （即 $d_i<0$）的 $w_i$ 并将其移出数组（贪心的正确性不难证明）。

取出 $w_i$ 后我们应对 $d_1$ 到 $d_{i-1}$ 做区间减，如果某个 $d_j<0$，则将对应的 $w_j$ 加入备选答案。

由于每个 $d_i$ 只会在某一次操作后小于 $0$，所以总时间复杂度为 $O(n\log n)$。

**Code**


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define forr(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
const int N=5e5+10,INF=LLONG_MAX/2,T=1e9+1;
int n;
int a[N],sum[N],ans[N];
#define ls k<<1
#define rs k<<1|1
#define mid ((l+r)>>1)
int tag[N<<2],mn[N<<2],mx[N<<2];
void mt(int k){
	mn[k]=min(mn[ls],mn[rs]);
	mx[k]=max(mx[ls],mx[rs]);
}
void build(int k,int l,int r){
	if(l==r){
		if(a[l]>sum[l]){
			mx[k]=a[l];
			mn[k]=INF;
		}else{
			mn[k]=sum[l]-a[l];
		}
		return ;
	}
	build(ls,l,mid);build(rs,mid+1,r);
	mt(k);
}
void pd(int k){
	if(tag[k]>0){
		tag[ls]+=tag[k];tag[rs]+=tag[k];
		mn[ls]-=tag[k];mn[rs]-=tag[k];
		tag[k]=0;
	}
}
void update(int k,int l,int r,int x,int y,int d){
	if(l>y||r<x)return ;
	if(x<=l&&r<=y){
		if(mn[k]>=d){
			tag[k]+=d;
			mn[k]-=d;
			return ;
		}
		if(l==r){
			mn[k]=INF;
			mx[k]=a[l];
			return ;
		}
	}
	pd(k);
	update(ls,l,mid,x,y,d);
	update(rs,mid+1,r,x,y,d);
	mt(k);
}
pair<int,int> getans(int k,int l,int r){
	if(l==r)return {a[l],l};
	if(mx[ls]>mx[rs])return getans(ls,l,mid);
	return getans(rs,mid+1,r);
}
void cl(int k,int l,int r,int x){
	if(l>x||r<x)return ;
	if(l==r){
		mn[k]=INF;mx[k]=0;return ;
	}
	pd(k);
	cl(ls,l,mid,x);cl(rs,mid+1,r,x);
	mt(k);
}
signed main() {
	ios::sync_with_stdio(0);
//	freopen("trr.in","r",stdin);
//	freopen("trr.out","w",stdout);
	cin>>n;
	forr(i,1,n)cin>>a[i],ans[n]+=a[i];
	roff(i,n-1,1)sum[i]=sum[i+1]+a[i+1];
	build(1,1,n);
	roff(i,n-1,1){
		pair<int,int> dd=getans(1,1,n);
		ans[i]=ans[i+1]-dd.first;
		update(1,1,n,1,dd.second-1,dd.first);
		cl(1,1,n,dd.second);
	}
	forr(i,1,n){
		cout<<ans[i]<<' ';
	}
	return 0;
}
/*

*/
```
