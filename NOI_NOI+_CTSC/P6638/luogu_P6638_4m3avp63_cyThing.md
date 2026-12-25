注意：**特别地，第一个询问没有被加密。**

发现答案是可差分的，故只需考虑 $[1,x]$ 的情况。每次询问 $ans=\sum\limits^{n}_{i=1,a_i \le x}{\left\lfloor\dfrac{x-a_i}{k}\right\rfloor}=\sum\limits^{n}_{i=1,a_i \le x}{\left\lfloor\dfrac{k \left\lfloor\dfrac{x}{k}\right\rfloor + x \bmod k - k \left\lfloor\dfrac{a_i}{k}\right\rfloor - a_i \bmod k}{k}\right\rfloor}=\sum\limits^{n}_{i=1,a_i \le x}{\left\lfloor\dfrac{x}{k}\right\rfloor} - \left\lfloor\dfrac{a_i}{k}\right\rfloor + \left\lfloor\dfrac{x \bmod k - a_i \bmod k}{k}\right\rfloor$。其中 $\left\lfloor\dfrac{x \bmod k - a_i \bmod k}{k}\right\rfloor = -[x \bmod k < a_i \bmod k]$。可先对 $a$ 数组排序，预处理 $\left\lfloor\dfrac{a_i}{k}\right\rfloor$ 的前缀和，用主席树维护 $a_i \bmod k$ 的值域，要离散化。二分得到 $a_i \le x$ 的位置。实现简单，注意 $type$ 分类并开 `long long`，时间复杂度 $O(n\log n)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5,M=4e6+5;
int T,n,m,k,a[N],ys[N],len,rt[N],lc[M],rc[M],tr[M],tot,mod;
long long sum[N],lst;
void add(int &p,int v,int s,int t,int x){
	if(!p) p=++tot;
	if(s==t){
		tr[p]=tr[v]+1;
		return;
	}
	int mid=(s+t)>>1;
	if(x<=mid) add(lc[p],lc[v],s,mid,x),rc[p]=rc[v];
	else add(rc[p],rc[v],mid+1,t,x),lc[p]=lc[v];
	tr[p]=tr[lc[p]]+tr[rc[p]];
}
int query(int p,int s,int t,int l,int r){
	if(l<=s&&t<=r) return tr[p];
	int mid=(s+t)>>1,ans=0;
	if(l<=mid) ans+=query(lc[p],s,mid,l,r);
	if(r>mid) ans+=query(rc[p],mid+1,t,l,r);
	return ans;
}
inline long long solve(int x){
	int u=lower_bound(a+1,a+n+1,x)-a-1;
	if(!u) return 0;
	long long ans=1ll*x/k*u-sum[u];
	int v=upper_bound(ys+1,ys+len+1,x%k)-ys;
	if(v==len+1) return ans;
	return ans-query(rt[u],1,len,v,len);
}
int main(){
	ios::sync_with_stdio(0); cin.tie(0);
	cin>>T>>n>>m>>k;
	if(T==1) cin>>mod;
	for(int i=1;i<=n;i++) cin>>a[i];
	sort(a+1,a+n+1);
	for(int i=1;i<=n;i++) sum[i]=sum[i-1]+a[i]/k,ys[i]=a[i]%k;
	sort(ys+1,ys+n+1);
	len=unique(ys+1,ys+n+1)-ys-1;
	for(int i=1;i<=n;i++) add(rt[i],rt[i-1],1,len,lower_bound(ys+1,ys+len+1,a[i]%k)-ys);
	for(int t=1;t<=m;t++){
		int l,r;
		cin>>l>>r;
		if(T==1&&t>1){
			int ll=(l+lst-1)%mod+1,rr=(r+lst-1)%mod+1;
			l=min(ll,rr),r=max(ll,rr);
		}
		lst=solve(r)-solve(l-1);
		cout<<lst<<'\n';
	}
	return 0;
}
```
