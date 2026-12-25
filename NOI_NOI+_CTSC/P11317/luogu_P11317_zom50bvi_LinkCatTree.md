来水一发题解喵。

首先我们观察到对于确定根，我们可以对原树进行**长链剖分**，答案即为前 $k$ 长的链之和，于是我们考虑在换根 dp 时维护长链信息。不难发现换根 $u \rightarrow v$ 影响到的长链仅有**两**条：$v$ 子树内和子树外的最长链。

到这里就已经有 inf 种方法维护了，这里介绍一个魔怔的手写非旋 Treap 的做法：考虑先求出每个点子树内外的最长链长度，这是一个很简单的换根 dp；于是我们需要一个支持**插入**、**删除**和**求前 $k$ 大之和**的数据结构，~~由于作者不会对顶堆~~这看起来非常平衡树啊，所以直接写就好了。

各种操作的量级都是 $\mathcal{O}(n)$ 的，总时间复杂度 $\mathcal{O}(n \log n)$。由于神秘原因以下实现在 C++17 中明显快于 C++20（可以节省近一半的常数）。

```cpp
%:include <bits/stdc++.h>
using namespace std;

#define il inline
template <typename T>
il void read(T& x) {
	static_assert(is_integral<T>::value);
	x=0; int ch=getchar(),negat=0;
	for(;!isdigit(ch);ch=getchar()) negat^=(ch=='-');
	for(;isdigit(ch);ch=getchar()) x=(x<<3)+(x<<1)+(ch&15);
	negat&&(x=1+~x);
}
template <typename T,typename ...args>
il void read(T& x,args& ...res) {read(x),read(res...);}
char buf[31];
template <typename T>
il void write(const T& x) {
	static_assert(is_integral<T>::value);
	T tmp=x<0?putchar('-'),1+~x:x; int tp=0;
	do {buf[++tp]=(tmp%10)|48;} while(tmp/=10);
	while(tp) putchar(buf[tp--]);
}

using ll=long long;
using Pii=pair<int,int>;
const int N=1e5+5;
int n,k,son[N];
ll ans[N],f[N][2],g[N];
vector<Pii> edg[N];

// FHQ Treap
struct Fhqt {
	#define lc(p) tr[p].lc
	#define rc(p) tr[p].rc
	static const int S=8e5+5;
	struct Node {
		int lc,rc,pri,siz; ll sum,key;
		Node() {sum=key=lc=rc=pri=siz=0;}
	} tr[S];
	int sz,rt; Fhqt() {sz=1,rt=0;}
	il int make(ll k) {
		lc(sz)=rc(sz)=0,tr[sz].siz=1;
		tr[sz].key=tr[sz].sum=k,tr[sz].pri=rand();
		return sz++;
	}
	il void pushup(int p) {
		tr[p].siz=tr[lc(p)].siz+tr[rc(p)].siz+1;
		tr[p].sum=tr[lc(p)].sum+tr[rc(p)].sum+tr[p].key;
	}
	il int merge(int u,int v) {
		if(!u||!v) return u^v;
		if(tr[u].pri>tr[v].pri) {
			tr[u].rc=merge(tr[u].rc,v);
			return pushup(u),u;
		}
		else {
			tr[v].lc=merge(u,tr[v].lc);
			return pushup(v),v;
		}
	}
	il void split(int p,ll x,int& u,int& v) {
		if(!p) {u=v=0; return ;}
		if(tr[p].key<=x) u=p,split(rc(p),x,rc(p),v);
		else v=p,split(lc(p),x,u,lc(p));
		pushup(p);
	}
	il void insert(ll k) {
		// fprintf(stderr,"insert %d\n",k);
		int u,v; split(rt,k,u,v);
		rt=merge(merge(u,make(k)),v);
	}
	il void kill(ll k) {
		// fprintf(stderr,"kill %d\n",k);
		int u,v,t; split(rt,k,u,v),split(u,k-1,u,t);
		t=merge(lc(t),rc(t)),rt=merge(merge(u,t),v);
	}
	il ll query(int p,int k) {
		// fprintf(stderr,"query ( %d , %d)\n",p,k);
		if(!p) return 0;
		if(k<=tr[rc(p)].siz) return query(rc(p),k);
		else if(k==tr[rc(p)].siz+1) return tr[rc(p)].sum+tr[p].key;
		return tr[rc(p)].sum+tr[p].key+query(lc(p),k-tr[rc(p)].siz-1);
	}
	#undef lc
	#undef rc
} qaq;

void df1s(int u,int fa) {
	for(const auto& [v,w]:edg[u]) {
		if(v==fa) continue ;
		df1s(v,u);
		if(f[v][0]+w>f[u][0]) {
			f[u][1]=f[u][0],son[u]=v;
			f[u][0]=f[v][0]+w;
		}
		else if(f[v][0]+w>f[u][1]) {
			f[u][1]=f[v][0]+w;
		}
	}
}
void df2s(int u,int fa) {
	for(const auto& [v,w]:edg[u]) {
		if(v==fa) continue ;
		if(v==son[u]) g[v]=f[u][1]+w;
		else g[v]=f[u][0]+w,qaq.insert(f[v][0]+w);
		g[v]=max(g[v],g[u]+w);
		df2s(v,u);
	}
}
void solve(int u,int fa) {
	ans[u]=qaq.query(qaq.rt,k);
	for(const auto& [v,w]:edg[u]) {
		if(v==fa) continue ;
		ll tmp=(v==son[u]?f[u][1]:f[u][0]);
		if(u>1) tmp=max(tmp,g[u]);
		qaq.kill(tmp),qaq.kill(f[v][0]+w);
		qaq.insert(tmp+w),qaq.insert(f[v][0]);
		solve(v,u);
		qaq.kill(tmp+w),qaq.kill(f[v][0]);
		qaq.insert(tmp),qaq.insert(f[v][0]+w);
	}
}

int main() {
	srand((unsigned)time(0)),read(n,k);
	for(int i=1,u,v,w;i<n;i++) {
		read(u,v,w);
		edg[u].emplace_back(v,w);
		edg[v].emplace_back(u,w);
	}
	df1s(1,0),qaq.insert(f[1][0]),df2s(1,0),solve(1,0);
	for(int i=1;i<=n;i++) write(ans[i]),putchar('\n');
	return 0;
}
```
