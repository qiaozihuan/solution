### 题目大意

长度为 $n$ 的序列，$q$ 个询问问区间 $\tt LIS$ 的长度。

误差 $\le 1.5$ 倍即可。

### 猫树分治（二区间分治）做法

普通的区间 LIS 可以通过分块来写，复杂度为 $\mathcal O(n\sqrt{n} \log n)$。这个复杂度对于 $n\le 2\times 10^5$ 似乎太大了。那么我们考虑如何利用 $1.5$ 倍误差。因为 $\sqrt{2}\le 1.5$，所以考虑区间两半（也就是二区间分治）分别求 LIS，然后合并（设答案为 $a,b$）。

目前我们的误差范围是 $\max(a,b)\le ans\le a+b$，也就是只有一个能贡献答案以及全部都是上升的。

然后我们转化，也就有 $a+b\le 2\max(a,b)$，因此猜测 $\lfloor \sqrt{2}\max(a,b) \rfloor$ 是满足这个猜测的。

具体如何维护这个东西呢？因为是二区间的，所以考虑猫树分治。我们维护前缀 LIS 和后缀 LIS，以及前缀最大值和后缀最小值来特判（直接算的话有些时候会 $>1.5$）即可。

```cpp
// #define File
#include<bits/stdc++.h>
#define ll long long
#define ld long double
#define fi first
#define se second
using namespace std;
const ll inf=1e12, P=998244353;
const int N=2e5+10;
ll qp(ll a,ll b){
	ll res=1;
	for(;b;b>>=1,a=(a*a)%P) if(b&1) res=(res*a)%P;
	return res;
}
int n,q; ll a[N];
namespace Cat_Tree { // 猫猫猫猫猫树
	const int M=32+3; // 分治层数上线
	ll pre[N][M], suf[N][M]; // 前缀 LIS 和后缀 LIS
	ll smn[N][M], pmx[N][M]; // 前缀 Max 和后缀 Min
	int updated_point[N], cnt;
	namespace Fenwick{
		ll t[N];
		void update(int p,ll v){ for(;p<=n;p+=(p&-p)) t[p]=max(t[p],v); }
		void clean(int p){ for(;p<=n;p+=(p&-p)) t[p]=0; }
		ll query(int p){ ll mx=0; for(;p;p-=(p&-p)) mx=max(mx,t[p]); return mx; }
	}
	using namespace Fenwick;
	void pushup_prefix(int dep,int l,int r){ // 维护区间信息（前缀）
		while(cnt){ clean(updated_point[cnt--]); } // 清空维护点（降低复杂度）
		pmx[l][dep]=a[l];
		for(int i=l;i<=r;i++){
			pre[i][dep]=query(a[i])+1; // <a[i] 的最大值可以接
			update(a[i],pre[i][dep]);  // 用树状数组维护最大值
			updated_point[++cnt]=a[i];
			if(i>l) 
				pre[i][dep]=max(pre[i][dep],pre[i-1][dep]),  // 维护最大值
				pmx[i][dep]=max(pmx[i-1][dep],a[i]);
		}
	}
	void pushup_suffix(int dep,int l,int r){ // 维护区间信息（后缀）
		while(cnt){ clean(updated_point[cnt--]); }
		smn[r][dep]=a[r];
		for(int i=r;i>=l;i--){
			suf[i][dep]=query(n-a[i]+1)+1; // 注意转后缀为前缀
			update(n-a[i]+1,suf[i][dep]);
			updated_point[++cnt]=n-a[i]+1;
			if(i<r)
				suf[i][dep]=max(suf[i][dep],suf[i+1][dep]),
				smn[i][dep]=min(smn[i+1][dep],a[i]);
		}
	}
	void build(int dep,int l,int r){
		pushup_prefix(dep,l,r);
		pushup_suffix(dep,l,r);
		if(l==r) return;
		int mid=(l+r)>>1;
		build(dep+1,l,mid);
		build(dep+1,mid+1,r);
	}
	ll query(int dep,int l,int r,int ql,int qr){
		int mid=(l+r)>>1; // 分治中心
		if(ql<=mid&&qr>mid){ // 询问过分治中心（也就是线段树的左右均涉及）
			if(max(suf[ql][dep+1],pre[qr][dep+1])==1&&
				pmx[qr][dep+1]>smn[ql][dep+1]) return 2; // 特判一下，因为 2/1=2
			return (ll)((ld)1.5*max(suf[ql][dep+1],pre[qr][dep+1]));
		}
		if(ql<=mid) return query(dep+1,l,mid,ql,qr);  // 只有左区间
		if(qr>mid) return query(dep+1,mid+1,r,ql,qr); // 只有右区间
		return 0.000; // 不可能出现的情况？
	}
}
using namespace Cat_Tree;
void solve(){
	cin>>n>>q;
	for(int i=1;i<=n;i++)
		cin>>a[i];
	for(int i=1;i<=n;i++){ // 清空
		for(int j=0;j<35;j++){
			pre[i][j]=suf[i][j]=0;
			smn[i][j]=inf, pmx[i][j]=0;
		}
	}
	build(0,1,n);
	while(q--){
		int l,r; cin>>l>>r;
		if(l==r) cout<<"1\n";
		else cout<<(ll)query(0,1,n,l,r)<<"\n";
	}
	return;
}
int main(){
	#ifdef File
		freopen("readfile.in","r",stdin);
		freopen("readfile.out","w",stdout);
	#endif
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int T=1; cin>>T;
	while(T--) solve();
	return 0;
}
```
