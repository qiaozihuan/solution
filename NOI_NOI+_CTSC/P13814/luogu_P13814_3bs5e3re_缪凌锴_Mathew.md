大力树套树。

记 $s_i=\sum\limits_{j=1}^i a_j$。

设答案为 $k$，则要求 $\forall i\in[l,r],s_i-s_{l-1}\ge (i-l+1)k$。

移项，$s_i-ik\ge (1-l)k+s_{l-1}$，二分 $k$，李超树维护 $s_i-ik$。

区间查询就外层套一个线段树。

时间复杂度 $O(n\log n\log V+m\log n\log^2 V)$，常数挺大，过不了。

考虑省去二分答案，在李超树上二分。

李超树的性质保证当前节点上的函数在 $mid$ 处是整个子树内最小的，所以可以快速判断 $k\ge mid$。

可以 $O(1)$ 计算当前函数限制的 $k$ 的上界和判断 $k\ge mid$，于是就可以李超树上二分了。

注意因为只能判断 $k\ge mid$ 而不是 $k>mid$，所以李超树区间划分为 $[l,mid-1],[mid,r]$。

时间复杂度 $O((n+m)\log n\log V)$。空间复杂度 $O(n\log n)$。

```cpp
#include<map>
#include<set>
#include<cmath>
#include<ctime>
#include<queue>
#include<stack>
#include<cstdio>
#include<vector>
#include<string>
#include<bitset>
#include<numeric>
#include<cstring>
#include<cstdlib>
#include<iostream>
#include<algorithm>
using namespace std;
const int MAXN=2e5+10;
const int N=2e5;
const int INF=0x3f3f3f3f;
const long long LINF=0x3f3f3f3f3f3f3f3f;
int n,m;
int a[MAXN];
long long s[MAXN];
inline long long cal(int x,int y){
	return s[x]-1ll*x*y;
}
int ext;
const int V=1e9;
struct LCT{
	int rt=0,idx=0;
	int*ls,*rs,*f;
	inline void bld(int siz){
		ls=new int[siz+1];
		rs=new int[siz+1];
		f=new int[siz+1];
	}
	void ins(int l,int r,int k,int&x){
		if(!x){
			idx++;
			x=idx;
			ls[x]=0;
			rs[x]=0;
			f[x]=k;
			return ;
		}
		int mid=(l+r+1)>>1;
		if(cal(f[x],mid)>cal(k,mid)){
			swap(f[x],k);
		}
		if(l==r){
			return ;
		}
		if(cal(f[x],l)>cal(k,l)){
			ins(l,mid-1,k,ls[x]);
		}
		if(cal(f[x],r)>cal(k,r)){
			ins(mid,r,k,rs[x]);
		}
	}
	inline void ins(int k){
		ins(-V,V,k,rt);
	}
	int qry(int l,int r,long long lim,int x){
		if(!x){
			return r;
		}
		if(l==r){
			return l;
		}
		int mid=(l+r+1)>>1;
		int p=f[x];
		if(s[p]-lim<0){
			return -1;
		}
		int cur=min((s[p]-lim)/(p+ext),(long long)r);
		if(cur>=mid){
			return min(cur,qry(mid,r,lim,rs[x]));
		}
		else{
			return min(cur,qry(l,mid-1,lim,ls[x]));
		}
	}
	inline int qry(long long lim){
		return qry(-V,V,lim,rt);
	}
};
namespace segtree{
	int L[MAXN<<2],R[MAXN<<2];
	LCT tr[MAXN<<2];
	#define ls(x) (x<<1)
	#define rs(x) (x<<1|1)
	void bld(int l,int r,int x){
		L[x]=l;
		R[x]=r;
		tr[x].bld(r-l+1);
		for(int i=l;i<=r;i++)
		{
			tr[x].ins(i);
		}
		if(l==r){
			return ;
		}
		int mid=(l+r)>>1;
		bld(l,mid,ls(x));
		bld(mid+1,r,rs(x));
	}
	inline void bld(){
		bld(1,n,1);
	}
	int qry(int ql,int qr,long long lim,int x){
		int l=L[x],r=R[x];
		if(qr<l||r<ql){
			return INF;
		}
		if(ql<=l&&r<=qr){
			return tr[x].qry(lim);
		}
		return min(qry(ql,qr,lim,ls(x)),qry(ql,qr,lim,rs(x)));
	}
	inline int qry(int ql,int qr,long long lim){
		return qry(ql,qr,lim,1);
	}
}
inline void solve(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)
	{
		scanf("%d",&a[i]);
		s[i]=s[i-1]+a[i];
	}
	segtree::bld();
	while(m--)
	{
		int l,r;
		scanf("%d%d",&l,&r);
		r+=l-1;
		ext=1-l;
		int res=segtree::qry(l,r,s[l-1]);
		if(res<0){
			puts("stay with parents");
		}
		else{
			printf("%d\n",res);
		}
	}
}
signed main(){
	#ifdef LOCAL
	freopen("data.in","r",stdin);
	freopen("data.out","w",stdout);
	atexit([](){fprintf(stderr,"%.3lfs\n",(double)clock()/CLOCKS_PER_SEC);});
	#endif
	solve();
	return 0;
}
```
