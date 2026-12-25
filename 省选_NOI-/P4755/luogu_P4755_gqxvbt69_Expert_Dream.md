给一个题解区没有的常数较大做法，但是感觉比较套路，容易想到。

分治 + 离线二维数点。$O(n \log^2 n)$。

首先考虑这种序列上求 $(i,j)$ 数量的不妨先想到分治。因为这类问题的 $(i,j)$ 肯定会对应分治时的一个 $\operatorname{mid}$ 中心。

考虑当前分治到 $[L,R]$，那么就要统计 $i \in [L,\operatorname{mid}],j \in (\operatorname{mid},R]$ 的 $(i,j)$。

考虑利用好这个 $\operatorname{mid}$，考虑到是乘积大于等于区间最大值，那么区间最大值就可以转化为左边的最大值和右边的最大值的最大值。也就是设 $b_i$ 为 $i$ 到 $\operatorname{mid}$ 的最大值，具体地，左边 $i \le \operatorname{mid}$ 的是 $b_i = \max\limits_{j=i}^{\operatorname{mid}} a_j$，右边的 $i > \operatorname{mid}$ 的是 $b_i = \max\limits_{j=\operatorname{mid}+1}^{i} a_j$。

那么对于一对合法的 $(i,j)$ 需要满足 $a_i \times a_j \le \max(b_i,b_j)$。

可以把 $\max$ 拆开：

- 当 $ b_j<b_i$ 时 $a_i \times a_j \le b_i$，也就是 $a_j \le \dfrac{b_i}{a_i }$。

- 当 $ b_j\ge b_i$ 时 $a_i \times a_j \le b_j$，也就是 $a_i \le \dfrac{b_j}{a_j}$。

这样就变成了两个**独立**的二维数点问题，可以离线下来使用树状数组。但是清空步骤会有点复杂，每一次重新离线的时候需要做一遍离散化。需要用到类似回滚的思想，做完一边回去的时候再在树状数组上减去贡献，事实上也可以离散化完直接清空。

code：

```cpp
int n,a[N];
int b[N];
int tr[N];
int ans=0;
vector<pii> Vec[N];
void modify(int x,int val){
	x++;
	for(;x<=n;x+=(x&(-x))) tr[x]+=val;
	return ;
}int query(int x){
	x++;
	int res=0;
	for(;x;x-=(x&(-x))) res+=tr[x];
	return res;
}void sol(int l,int r){
	if(l == r) {return (ans+=(a[l]==1)),void();}
	int mid=(l+r)>>1;
	b[mid]=a[mid];
	For_(i,mid-1,l) b[i]=max(b[i+1],a[i]);
	b[mid+1]=a[mid+1];
	For(i,mid+2,r) b[i]=max(b[i-1],a[i]);
	vector<int> v,v2;
	For(j,mid+1,r){
		v.pb(a[j]);
	}For(j,l,mid){
		v.pb(b[j]/a[j]);
	}sort(all(v)),v.erase(unique(all(v)),v.end());
	For(i,0,sz(v)) Vec[i].clear();	
	For(j,mid+1,r){
		auto it=lower_bound(all(v),a[j])-v.begin();
		Vec[it].pb({b[j],0});
		v2.pb(b[j]);
	}For(j,l,mid){
		auto it=lower_bound(all(v),b[j]/a[j])-v.begin();
		Vec[it].pb({b[j]-1,1});
		v2.pb(b[j]-1);
	}
	sort(all(v2)),v2.erase(unique(all(v2)),v2.end());
	For(i,0,sz(v)-1){
		for(auto p:Vec[i]) {
			auto it = lower_bound(all(v2),p.fs)-v2.begin();
			if(!p.sc) modify(it,1);
			else ans+=query(it);
		}
	}For(i,0,sz(v)-1){
		for(auto p:Vec[i]) {
			auto it = lower_bound(all(v2),p.fs)-v2.begin();
			if(!p.sc) modify(it,-1);
		}
	}v.clear();v2.clear();
	For(j,l,mid){
		v.pb(a[j]);
	}For(j,mid+1,r){
		v.pb(b[j]/a[j]);
	}sort(all(v)),v.erase(unique(all(v)),v.end());
	For(it,0,sz(v)) Vec[it].clear();	
	For(j,l,mid){
		auto it=lower_bound(all(v),a[j])-v.begin();
		Vec[it].pb({b[j],0});
		v2.pb(b[j]);
	}For(j,mid+1,r){
		auto it=lower_bound(all(v),b[j]/a[j])-v.begin();
		Vec[it].pb({b[j],1});
		v2.pb(b[j]);
	}sort(all(v2)),v2.erase(unique(all(v2)),v2.end());
	For(i,0,sz(v)-1){
		for(auto p:Vec[i]) {
			auto it = lower_bound(all(v2),p.fs)-v2.begin();
			if(!p.sc) modify(it,1);
			else ans+=query(it);
		}
	}For(i,0,sz(v)-1){
		for(auto p:Vec[i]) {
			auto it = lower_bound(all(v2),p.fs)-v2.begin();
			if(!p.sc) modify(it,-1);
		}
	}
	sol(l,mid),sol(mid+1,r);
}void solve(){
	cin >> n;
	For(i,1,n) cin >> a[i];	
	sol(1,n);
	cout << ans << endl;
}
```
