首先你发现最优策略下一餐的费用存在仅当用餐时间区间被你在某个行星的等车时间完全覆盖。所以我们的目标是让等车时间覆盖的用餐区间适当少一点。

因为有个时间，我们考虑进行 DP。设 $dp_{i}$ 为坐完第 $i$ 趟车时的最小花费。如果设 $w[l,r]$ 为 $[l,r]$ 时间内被完全覆盖的用餐区间数量，那么容易写出 DP 式子 $dp_i=\min\limits_{Y_j=X_i,B_j\le A_i}\{dp_j+w[B_j+1,A_i-1]\}$。

如果实际地把这个式子写出来了的话应该可以从里面看出来一些东西。你发现 $w$ 满足四边形不等式！所以对于每个点上的 DP 转移，它是具有决策单调性的。

处理决策单调性 DP 的常用方法是分治和二分队列。这里分治起来限制太复杂了，考虑二分队列。大致就是因为每个位置的最优决策点这时形成一段区间，那么每个决策点能决策到的位置也是一段区间，在 DP 的时候，维护一个单调队列，里面存所有可能的决策点以及它们能作为最优决策点决策到的位置区间。单调队列从队头到队尾决策区间端点单调递增，决策点单调变劣。具体实现可看 [OIwiki](https://oiwiki.com/dp/opt/quadrangle/#%E4%BA%8C%E5%88%86%E9%98%9F%E5%88%97)。

不过这里跟一般的二分队列不太一样，因为图上每个点都有一些转移。那就把所有边按 $A_i$ 排序，然后在计算 $A_i$ 对应的边的起点 $dp_{X_i}$ 值之前，把所有新出现的满足 $B_j<A_i$ 的边在对应的 $Y_i$ 上进行入队。

计算 $w[l,r]$ 可以使用主席树单次 $O(\log n)$ 求解。总复杂度是 $O(n\log^2 n)$，瓶颈在入队那里，如果用精细实现把二分过程拍到主席树上的话应该能砍一个 $\log$。

```cpp
const ll J=1e18,N=1e5+7,K=20;
ll n,m,w,t[N],dp[N];
ll lsh[N*4],hsl,pos[N*4];
pll b[N];
vector<ll> v[N*4],vv[N*4];
struct edg { ll x,y,a,b,c; } a[N];
struct sgt {
	int rt[N],t[N*K],tl[N*K],tr[N*K],cnn;
	void pup(int p) { t[p]=t[tl[p]]+t[tr[p]]; }
	void add(int x,int z,int &p,int q,int l=1,int r=hsl) {
		p=++cnn,t[p]=t[q],tl[p]=tl[q],tr[p]=tr[q];
		if (l==r) return t[p]++,void();
		int mid=l+r>>1;
		if (x<=mid) add(x,z,tl[p],tl[q],l,mid);
		else add(x,z,tr[p],tr[q],mid+1,r);
		pup(p);
	}
	int que(int x,int y,int p,int l=1,int r=hsl) {
		if (!p) return 0;
		if (x<=l&&r<=y) return t[p];
		int mid=l+r>>1,ret=0;
		if (x<=mid) ret=que(x,y,tl[p],l,mid);
		if (y>mid) ret+=que(x,y,tr[p],mid+1,r);
		return ret;
	}
	int euq(int l,int r) { return l>r?0:que(l,r,rt[pos[r]])-que(l,r,rt[pos[l-1]]); }
} T;
ll cal(ll p,ll l,ll x,ll r) { return r<l?J:x+T.euq(l+1,r-1)*t[p]; }
struct nod { ll x,w,l,r; };
struct dyn {
	ll p;
	list<nod> v;
	void push(ll x,ll w) {
		while (v.size()&&cal(p,x,w,v.back().l)<=cal(p,v.back().x,v.back().w,v.back().l))
			v.pop_back();
		if (v.empty()) v.pb({x,w,x+1,hsl});
		else {
			if (cal(p,x,w,v.back().r)>cal(p,v.back().x,v.back().w,v.back().r))
				v.pb({x,w,v.back().r+1,hsl});
			else {
				ll l=v.back().l,r=v.back().r,mid,res=l;
				while (l<=r) {
					mid=l+r>>1;
					if (cal(p,x,w,mid)<=cal(p,v.back().x,v.back().w,mid)) res=mid,r=mid-1;
					else l=mid+1;
				}
				v.back().r=res-1;
				v.pb({x,w,res,hsl});
			}
		}
	}
	ll get(ll x) { return v.size()?cal(p,v.front().x,v.front().w,x):J; }
	void pop(ll x) { while (v.size()&&v.front().r<x) v.pop_front(); }
} D[N];
ll solve(int N,int M,int W,vector<int> TT,
vector<int> X,vector<int> Y,vector<int> A,vector<int> B,vector<int> C,
vector<int> L,vector<int> R) {
	n=N,m=M,w=W;
	for (ll i=1;i<=n;i++) t[i]=TT[i-1];
	lsh[++hsl]=0;
	for (ll i=1;i<=m;i++)
		a[i]={X[i-1]+1,Y[i-1]+1,A[i-1],B[i-1],C[i-1]},
		lsh[++hsl]=a[i].a,lsh[++hsl]=a[i].b;
	a[m+1]={n,n+1,I+1,I+2,0},lsh[++hsl]=I+1,lsh[++hsl]=I+2;
	for (ll i=1;i<=w;i++) b[i]={L[i-1],R[i-1]},lsh[++hsl]=b[i].fi,lsh[++hsl]=b[i].se;
	sort(lsh+1,lsh+hsl+1);
	for (ll i=1;i<=m+1;i++)
		a[i].a=lower_bound(lsh+1,lsh+hsl+1,a[i].a)-lsh,
		a[i].b=lower_bound(lsh+1,lsh+hsl+1,a[i].b)-lsh;
	for (ll i=1;i<=w;i++) 
		b[i].fi=lower_bound(lsh+1,lsh+hsl+1,b[i].fi)-lsh,
		b[i].se=lower_bound(lsh+1,lsh+hsl+1,b[i].se)-lsh,
		v[b[i].fi].pb(b[i].se);
	for (ll i=1,cnt=0;i<=hsl;i++) {
		for (ll j:v[i]) cnt++,T.add(j,1,T.rt[cnt],T.rt[cnt-1]);
		pos[i]=cnt;
	}
	sort(a+1,a+m+1,[](edg x,edg y){return x.a<y.a;});
	memset(dp,20,sizeof(dp));
	for (ll i=1;i<=n;i++) D[i].p=i;
	D[1].push(1,0);
	for (ll i=1;i<=m+1;i++) {
		for (ll j=a[i-1].a+1;j<=a[i].a;j++) for (ll k:vv[j])
			D[a[k].y].push(a[k].b,dp[k]);
		D[a[i].x].pop(a[i].a);
		dp[i]=min(dp[i],D[a[i].x].get(a[i].a)+a[i].c);
		vv[a[i].b].pb(i);
	}
	return dp[m+1]>=J?-1:dp[m+1];
}
```
