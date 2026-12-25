虽然是单 $\log$，但是好像不是很慢，也很好写。

考虑分治求出答案。`sol(l,r)` 表示求出 $l\sim r$ 的答案。那么现在只要把 $l\sim mid,mid+1\sim r$ 拼起来就好了。

因为一个区间最多只会让最多一个数（也就是众数）贡献，所以对于 $x\in [1,k]$ 求出贡献再加起来就是对的。这样子就可以抽象为 $-1,1$ 的一个序列，区间 $>0$ 个数了。

那么分治的时候，就可以求出 $l\sim mid$ 的所有后缀和，记录在 $cnt$ 数组中，前缀和一下，那么对于右边的就可以 $\mathcal{O}(1)$ 求出答案。现在的问题是，这样子区间的总长度（对于所有 $x$ 的和）太长了。

发现对于一个 $x$，在 $l,r$ 中他可以产生贡献的区间长度小于他出现个数的两倍。这样子我们在 $mid$ 两边扩展两倍个数作为可能统计区间即可。这样子区间长度总和就是 $\mathcal{O}(n)$ 的。
  
```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;

const int N = 5e5+5;

int n,k,a[N],ct[N],vs[N],sf[N],c[N*2];
ll ans;

void upd(int l,int r,int x,int m){
	sf[m+1]=0;
	int mn=1e9,mx=-1e9;
	for (int i=m; i>=l; i--){
		sf[i]=sf[i+1];
		if (a[i]==x) sf[i]++;
		else sf[i]--;
		c[N+sf[i]]++;
		mn=min(mn,sf[i]);
		mx=max(mx,sf[i]);
	}
	for (int i=mn; i<=mx; i++){
		c[i+N]+=c[i+N-1];
	}
	int pf=0;
	for (int i=m+1; i<=r; i++){
		if (a[i]==x) pf++;
		else pf--;
		int cl=-pf+1;
		if (cl<=mx)
			ans+=c[mx+N]-c[cl-1+N];
	}
	for (int i=mn; i<=mx; i++){
		c[i+N]=0;
	}
}

void sol(int l,int r){
	if (l==r) return ans++,void();
	int mid=l+r>>1;
	sol(l,mid);
	sol(mid+1,r);
	for (int i=l; i<=r; i++){
		ct[a[i]]++;
	}
	for (int i=l; i<=r; i++){
		if (!vs[a[i]]){
			int lb=mid-ct[a[i]]*2+1;
			int rb=mid+1+ct[a[i]]*2-1;
			lb=max(lb,l),rb=min(rb,r);
			upd(lb,rb,a[i],mid);
			vs[a[i]]=1;
		}
	}
	for (int i=l; i<=r; i++){
		ct[a[i]]--,vs[a[i]]=0;
	}
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	
	cin>>n>>k;
	for (int i=1; i<=n; i++){
		cin>>a[i];
	}
	sol(1,n);
	cout<<ans<<"\n";
	return 0;
}
```
