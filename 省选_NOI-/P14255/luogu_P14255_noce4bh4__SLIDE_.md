本题解将按照我做题的步骤来讲解。
## $O(n^2)$ 暴力
可以发现，从一个城市出发走到的城市，一定是所有城市的后缀，不妨设城市 $i$ 能走到最靠前的城市是 $mn_i$（它能到达城市 $[mn_i,n]$），则最初 $mn_i=i$。

于是，操作 1 相当于对所有满足 $i\in[x,y]$ 的 $i$，都 $mn_i \larr \max\{mn_i,y+1\}$。

操作 2 可以枚举出发点 $s(s\le x)$，当 $mn_s\le y$ 时说明它能直接到达 $y$，最小花费就是 $p_y-p_s$，否则要尽早到达终点，最小花费就是 $p_{mn_s}-p_s$。

代码如下，36 pts。
```cpp line-numbers
#include <iostream>
#include <algorithm>
using namespace std;
using ll= long long;
using cll= const long long;
using cint= const int;
using pii= pair<int,int>;
using cpi= const pair<int,int>;
cint N=100005;
int n,m,K,p[N],mn[N];
void solve() {
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		cin>>p[mn[i]=i];
	for(int op,x,y;m--;) {
		cin>>op>>x>>y;
		if(op==1) {
			for(int i=x;i<=y;i++)
				mn[i]=max(mn[i],y+1);
			continue;
		}
		int ans=2100000000;
		for(int i=x;i>=1;i--) {
			if(p[y]-p[i]>ans) break; // 小优化
			if(mn[i]<=n)
				ans=min(ans,p[max(mn[i],y)]-p[i]);
		}
		if(ans==2100000000) ans=-1;
		cout<<ans<<'\n';
	}
}
int main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	int T;
	for(cin>>T;T--;solve());
	return 0;
}
```
## 发现 $mn$ 的单调性
注意到，$mn$ 总是保持单调不降，打表可以发现。
::::info[证明]
设有整数 $i,j$ 满足 $1\le i<j\le n$。
容易发现每次操作 1 都会让 $mn$ 变大，因此 $mn_i\le j$ 时必然有 $mn_i\le mn_j$。

令 $mn_i>j$，那么有一次操作 1，用 $mn_i$ 更新 $[x,mn_i-1]$，其中 $x\le i$。

因为 $mn_i>j,x\le i<j$，所以 $j\in[x,mn_i-1]$。

于是 $mn_j$ 必然也会被 $mn_i$ 更新，因此 $mn_j\ge mn_i$，即 $mn$ 单调不降，得证。
::::
对于操作 1，利用 $mn$ 的单调性，可以二分找出 $[x,y]$ 中最后一个不超过 $y$ 的位置 $pos$，将 $[x,pos]$ 都赋值为 $y+1$。
## 珂朵莉树优化（不会可以跳过）
上面是区间推平操作，可以珂朵莉树实现。

对于操作 2，二分找出第一个不超过 $y$ 的位置 $q$，用 $p_y-p_q$ 先更新答案。

$q$ 之后的都大于 $y$，就用 $p_{mn_i}-p_i$ 更新答案，其中 $q<i\le n$，且 $mn_i\le n$。可以枚举珂朵莉树上的连续一段，它们的 $mn$ 相同，于是 $p_i$ 越大越好，又因为 $p$ 递增，于是取右端点即可。

代码如下，44 pts。
```cpp line-numbers
#include <iostream>
#include <algorithm>
#include <set>
using namespace std;
using ll= long long;
using cll= const long long;
using cint= const int;
using pii= pair<int,int>;
using cpi= const pair<int,int>;
cint N=100005,inf=2100000000;
struct node {
	int l,r;
	mutable int v;
	node(cint l,cint r,cint v): l(l),r(r),v(v) {}
	bool operator <(const node& o) const {
		return l<o.l;
	}
};
set<node> odt;
int n,m,K,p[N],mn[N];
auto split(cint x) {
	if(x>n) return odt.end();
	auto it=odt.lower_bound(node(x,0,0));
	if(it->l==x) return it;
	it--;
	cint l=it->l,r=it->r,v=it->v;
	odt.erase(it);
	odt.emplace(l,x-1,v);
	return odt.emplace(x,r,v).first;
}
void upd(cint l,cint r,cint v) {
	if(l>r) return;
	auto itr=split(r+1);
	auto itl=split(l);
	odt.erase(itl,itr);
	odt.emplace(l,r,v);
}
int val(cint x) {
	auto it=odt.lower_bound(node(x,0,0));
	if(it->l==x) return it->v;
	return prev(it)->v;
}
int ef(int l,int r,cint x) {
	while(l<r) {
		cint mid=(l+r+1)>>1;
		if(val(mid)>x) r=mid-1;
		else l=mid;
	}
	if(val(l)>x) l--;
	return l;
}
int query(cint l,cint r) { // p[mn[i]]-p[i]
	if(l>r) return inf;
	auto itr=split(r+1);
	auto itl=split(l);
	int ret=inf;
	for(auto i=itl;i!=itr;i++)
		ret=min(ret,p[i->v]-p[i->r]);
	return ret;
}
void solve() {
	cin>>n>>m;
	odt.clear();
	for(int i=1;i<=n;i++) {
		cin>>p[mn[i]=i];
		odt.emplace(i,i,i);
	}
	for(int op,x,y;m--;) {
		cin>>op>>x>>y;
		if(op==1) {
			upd(x,ef(x,y,y),y+1);
			continue;
		}
		if(val(1)>n) {cout<<"-1\n";continue;}
		cint pos=ef(1,x,n),p2=ef(1,x,y);
		int ans=inf;
		if(val(1)<=y)
			ans=p[y]-p[p2];
		ans=min(ans,query(p2+1,pos));
		if(ans==inf) ans=-1;
		cout<<ans<<'\n';
	}
}
int main() {
//	freopen("train.in","r",stdin);
//	freopen("train.out","w",stdout);
	cin.tie(nullptr)->sync_with_stdio(false);
	int T;
	for(cin>>T;T--;solve());
	return 0;
}
```
## 线段树优化至 $O(n\log^2{n})$
运行大样例 9 可以发现，上面程序 10 秒的运行时间中 `query` 占了 9 秒多，考虑用线段树维护 $\min\{mn_i\}$ 和 $\min\{p_{mn_i}-p_i\}$，其中懒标记可以像上面一样取 $p_{mn_i}-p_r$（$r$ 是右端点）。

代码如下，88pts。
```cpp line-numbers
#include <iostream>
#include <algorithm>
#include <set>
using namespace std;
using ll= long long;
using cll= const long long;
using cint= const int;
using pii= pair<int,int>;
using cpi= const pair<int,int>;
cint N=100005,inf=2100000000;
int n,m,K,p[N];
int val[N<<2],v2[N<<2],tag[N<<2];
void pushup(cint u) {
	val[u]=min(val[u<<1],val[u<<1|1]);
	v2[u]=min(v2[u<<1],v2[u<<1|1]);
}
void app(cint u,cint l,cint r,cint x) {
	val[u]=p[x]-p[r],v2[u]=x,tag[u]=x;
}
void pushdown(cint u,cint l,cint r) {
	if(tag[u]) {
		cint mid=(l+r)>>1;
		app(u<<1,l,mid,tag[u]);
		app(u<<1|1,mid+1,r,tag[u]);
		tag[u]=0;
	}
}
void build(cint u,cint l,cint r) {
	tag[u]=0;
	if(l==r) {
		val[u]=0,v2[u]=l;
		return;
	}
	cint mid=(l+r)>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
	pushup(u);
}
void upd(cint u,cint l,cint r,cint s,cint t,cint x) {
	if(s<=l&&r<=t) {
		app(u,l,r,x);
		return;
	}
	pushdown(u,l,r);
	cint mid=(l+r)>>1;
	if(s<=mid) upd(u<<1,l,mid,s,t,x);
	if(t>mid) upd(u<<1|1,mid+1,r,s,t,x);
	pushup(u);
}
int query(cint u,cint l,cint r,cint s,cint t) {
	if(s<=l&&r<=t) return val[u];
	pushdown(u,l,r);
	cint mid=(l+r)>>1;
	if(t<=mid) return query(u<<1,l,mid,s,t);
	if(s>mid) return query(u<<1|1,mid+1,r,s,t);
	return min(query(u<<1,l,mid,s,t),query(u<<1|1,mid+1,r,s,t));
}
int vv(cint u,cint l,cint r,cint s) {
	if(l==r) return v2[u];
	pushdown(u,l,r);
	cint mid=(l+r)>>1;
	if(s<=mid) return vv(u<<1,l,mid,s);
	else return vv(u<<1|1,mid+1,r,s);
}
int ef(int l,int r,cint x) {
	while(l<r) {
		cint mid=(l+r+1)>>1;
		if(vv(1,1,n,mid)>x) r=mid-1;
		else l=mid;
	}
	if(vv(1,1,n,l)>x) l--;
	return l;
}
void solve() {
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		cin>>p[i];
	build(1,1,n);
	for(int op,x,y;m--;) {
		cin>>op>>x>>y;
		if(op==1) {
			cint t=ef(x,y,y);
			if(x<=t)
				upd(1,1,n,x,t,y+1);
			continue;
		}
		if(v2[1]>n) {cout<<"-1\n";continue;}
		cint pos=ef(1,x,n),p2=ef(1,x,y);
		int ans=inf;
		if(v2[1]<=y)
			ans=p[y]-p[p2];
		if(p2<pos)
			ans=min(ans,query(1,1,n,p2+1,pos));
		if(ans==inf) ans=-1;
		cout<<ans<<'\n';
	}
}
int main() {
//	freopen("train.in","r",stdin);
//	freopen("train.out","w",stdout);
	cin.tie(nullptr)->sync_with_stdio(false);
	int T;
	for(cin>>T;T--;solve());
	return 0;
}
```
## 线段树二分优化至 $O(n\log{n})$
上面代码的复杂度瓶颈在于二分函数 `ef`，利用 $v2$ 线段树二分，100 pts。
```cpp line-numbers
#include <iostream>
#include <algorithm>
#include <set>
using namespace std;
using ll= long long;
using cll= const long long;
using cint= const int;
using pii= pair<int,int>;
using cpi= const pair<int,int>;
cint N=100005,inf=2100000000;
int n,m,K,p[N];
int val[N<<2],v2[N<<2],tag[N<<2];
void pushup(cint u) {
	val[u]=min(val[u<<1],val[u<<1|1]);
	v2[u]=min(v2[u<<1],v2[u<<1|1]);
}
void app(cint u,cint l,cint r,cint x) {
	val[u]=p[x]-p[r],v2[u]=x,tag[u]=x;
}
void pushdown(cint u,cint l,cint r) {
	if(tag[u]) {
		cint mid=(l+r)>>1;
		app(u<<1,l,mid,tag[u]);
		app(u<<1|1,mid+1,r,tag[u]);
		tag[u]=0;
	}
}
void build(cint u,cint l,cint r) {
	tag[u]=0;
	if(l==r) {
		val[u]=0,v2[u]=l;
		return;
	}
	cint mid=(l+r)>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
	pushup(u);
}
void upd(cint u,cint l,cint r,cint s,cint t,cint x) {
	if(s<=l&&r<=t) {
		app(u,l,r,x);
		return;
	}
	pushdown(u,l,r);
	cint mid=(l+r)>>1;
	if(s<=mid) upd(u<<1,l,mid,s,t,x);
	if(t>mid) upd(u<<1|1,mid+1,r,s,t,x);
	pushup(u);
}
int query(cint u,cint l,cint r,cint s,cint t) {
	if(s<=l&&r<=t) return val[u];
	pushdown(u,l,r);
	cint mid=(l+r)>>1;
	if(t<=mid) return query(u<<1,l,mid,s,t);
	if(s>mid) return query(u<<1|1,mid+1,r,s,t);
	return min(query(u<<1,l,mid,s,t),query(u<<1|1,mid+1,r,s,t));
}
int ef(cint u,cint l,cint r,cint x) {
	if(v2[u]>x) return l-1;
	if(l==r) return l;
	pushdown(u,l,r);
	cint mid=(l+r)>>1;
	cint t=ef(u<<1|1,mid+1,r,x);
	if(t>mid) return t;
	return ef(u<<1,l,mid,x);
}
int ef(cint l,cint r,cint x) {
	cint t=ef(1,1,n,x);
	if(t<l) return l-1;
	return min(t,r);
}
void solve() {
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		cin>>p[i];
	build(1,1,n);
	for(int op,x,y;m--;) {
		cin>>op>>x>>y;
		if(op==1) {
			cint t=ef(x,y,y);
			if(x<=t)
				upd(1,1,n,x,t,y+1);
			continue;
		}
		if(v2[1]>n) {cout<<"-1\n";continue;}
		cint pos=ef(1,x,n),p2=ef(1,x,y);
		int ans=inf;
		if(v2[1]<=y)
			ans=p[y]-p[p2];
		if(p2<pos)
			ans=min(ans,query(1,1,n,p2+1,pos));
		if(ans==inf) ans=-1;
		cout<<ans<<'\n';
	}
}
int main() {
//	freopen("train.in","r",stdin);
//	freopen("train.out","w",stdout);
	cin.tie(nullptr)->sync_with_stdio(false);
	int T;
	for(cin>>T;T--;solve());
	return 0;
}
```
