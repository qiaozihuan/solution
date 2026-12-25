# [P14322](https://www.luogu.com.cn/problem/P14322)

思路：好题，但卡空间一点也不好玩。先把 $b_{i}$ 都减去 $x$，题意就是让求 $\sum_{y=l}^{r}[\max_{l\le i \le y} a_i \mid b_y ]$。首先题面直接告诉你让你离线，这种取 $\max$ 一般考虑每个数所能控制的区间有多大，考虑求出这个区间，单调栈维护即可。求出这个区间后，发现我们有贡献的 $a_{i}$ 只有区间前缀最大值，也就是说题意就是让求 $\sum_{i=l}^{r} [L_{i}\le l] \sum_{y=i}^{\min(R_i,r)}[a_i\mid b_y]$。这个 $\min$ 有点烦，但我们发现，取不到 $r$ 只有一个点，考虑直接求出这个点用差分求出他的贡献即可，线段树上二分求这个点。去除这种情况后，我们就只剩下求 $c_i=\sum_{y=i}^{R_i}[a_i\mid b_y]$，这个也好求，考虑直接差分拆成 $c_i=\sum_{y=1}^{R_i}[a_i\mid b_y]-\sum_{y=1}^{i-1}[a_i\mid b_y]$。枚举 $y$ 和 $b_y$ 的因子，对 $R$ 扫描线，就能求出来。把答案容斥一下 $\sum_{i=1}^{n}c_i[L_{i}\le l \le i \le r]=\sum_{i=1}^{n}c_i[ l \le i \le r]-\sum_{i=1}^{n}c_i[ l \le L_i-1 \wedge i \le r]$。这是两个二维偏序，扫描线加树状数组扫一遍即可。注意有一些细节，$L_{i}$ 是能扩展的最远区间，而 $R_i$ 是能扩展的最近区间，一个为了防止容斥少算，一个为了防止算重。不能 $O(n\log n)$ 求因子，空间会炸，用 $O(nd(V))$ 的方法，扫描线的数组不能乱开，空间会炸。时间复杂度 $\mathcal{O}((m+n)(\log n +d(V))+V)$，喜提最优解倒数 rk1，我真没招了。

### code

```cpp
int L[N],R[N];
int c[N];
int n,m;
int a[N],b[N];
struct Fenwick{
	int t[N];
	inline void init(){
		for(int i=1;i<=n;++i) t[i]=0;
	}
	inline void add(int x,int v){
		for(;x<=n;x+=lowbit(x)) t[x]+=v;
	}
	inline int query(int x){
		int res=0;
		for(;x;x-=lowbit(x)) res+=t[x];
		return res;
	}
}BIT1;
struct segtree{
	pii maxx[N<<2];
	#define ls (p<<1)
	#define rs (p<<1|1)
	inline void pushup(int p){
		maxx[p]=max(maxx[ls],maxx[rs]);
	}
	void build(int p,int l,int r){
		if(l==r) {maxx[p]=mp(R[l],l);return;}
		int mid=l+r>>1;
		build(ls,l,mid),build(rs,mid+1,r);
		pushup(p);
	}
	int query(int p,int l,int r,int L,int R,int val){
		if(maxx[p].fi<=val) return inf;
		if(r<L||R<l) return inf;
		if(l==r) return maxx[p].se;
		int mid=l+r>>1;
		int res=inf;
		if(maxx[ls].fi>val) res=query(ls,l,mid,L,R,val);
		if(res==inf) return query(rs,mid+1,r,L,R,val);
		else return res;
	}
}BIT;

vector<pii> v1[N],v2[N];
bool is_prime[N];
int minn_prime[N];
int prime[N];
inline void Eular(){
	for(int i=2;i<=V;++i){
		if(!is_prime[i]) prime[++prime[0]]=i,minn_prime[i]=i;
		for(int j=1;i*prime[j]<=V&&j<=prime[0];++j){
			is_prime[i*prime[j]]=1;
			minn_prime[i*prime[j]]=prime[j];
			if(i%prime[j]==0) break;
		}
	}
}
int sz[N];
int X,top;
int l[N],r[N];
int ans[N];
vector<int> d;
inline void get(int x){
	vector<int> ().swap(d);
	if(!x) return;
	d.pb(1);
	while(minn_prime[x]){
		int cnt=0;
		int t=minn_prime[x];
		while(t==minn_prime[x]) x/=t,++cnt;
		int len=d.size();
		int u=1;
		for(int i=1;i<=cnt;++i){
			u*=t;
			for(int j=0;j<len;++j){
				d.pb(u*d[j]);
			}
		}
	}
}
inline void solve(){
	read(n,m,X);
	Eular();
	for(int i=0;i<=n;++i) prime[i]=0;
	for(int i=1;i<=n;++i){
		read(a[i]);
	}
	for(int i=1;i<=n;++i){
		read(b[i]);
		b[i]=abs(b[i]-X);
		prime[i]=prime[i-1]+(!b[i]);
	}
	for(int i=1;i<=n;++i){
		while(top&&a[sz[top]]<=a[i]) --top;
		if(!top) L[i]=1;
		else L[i]=sz[top]+1;
		sz[++top]=i;
		if(i==1) continue;
		v1[i-1].pb(i,0);
	}
	top=0;
	for(int i=n;i>=1;--i){
		while(top&&a[sz[top]]<a[i]) --top;
		if(!top) R[i]=n;
		else R[i]=sz[top]-1;
		sz[++top]=i;
		v2[R[i]].pb(i,0);
	}
	for(int i=1;i<=m;++i){
		read(l[i]);
	}
	for(int i=1;i<=m;++i){
		read(r[i]);
		ans[i]+=prime[r[i]]-prime[l[i]-1];
	}
	for(int i=0;i<=V;++i) sz[i]=0;
	for(int i=1;i<=n;++i){
		get(b[i]);
		for(auto x:d) sz[x]++;
		for(auto [x,y]:v1[i]){
			c[x]-=sz[a[x]];
		}
		for(auto [x,y]:v2[i]){
			c[x]+=sz[a[x]];
		}
		vector<pii> ().swap(v1[i]);
		vector<pii> ().swap(v2[i]);
	}
	BIT.build(1,1,n);
	for(int i=1;i<=m;++i){
		int pos=BIT.query(1,1,n,l[i],r[i],r[i]);
		if(pos==inf||L[pos]>l[i]) continue;
		v1[R[pos]].pb(i,pos);
		v2[r[i]].pb(i,pos);
	}
	for(int i=0;i<=V;++i) sz[i]=0;
	for(int i=1;i<=n;++i){
		get(b[i]);
		for(auto x:d) sz[x]++;
		for(auto [x,y]:v1[i]){
			ans[x]-=sz[a[y]];
		}
		for(auto [x,y]:v2[i]){
			ans[x]+=sz[a[y]];
		}
		vector<pii> ().swap(v1[i]);
		vector<pii> ().swap(v2[i]);
	}
	vector<pii> ().swap(v1[0]);
	vector<pii> ().swap(v2[0]);
	for(int i=1;i<=n;++i) BIT1.add(i,c[i]);
	for(int i=1;i<=m;++i){
		ans[i]+=BIT1.query(r[i])-BIT1.query(l[i]-1);
	}
	for(int i=1;i<=n;++i){
		v1[L[i]-1].pb(i,0);
	}
	for(int i=1;i<=m;++i){
		v2[l[i]].pb(i,0);
	}
	for(int i=0;i<=n;++i){
		for(auto [x,y]:v2[i]){
			ans[x]-=BIT1.query(r[x]);
		}
		for(auto [x,y]:v1[i]){
			BIT1.add(x,-c[x]);
		}
	}
	for(int i=1;i<=m;++i){
		write(ans[i]);
		putchar(' ');
	}
	
}
```
