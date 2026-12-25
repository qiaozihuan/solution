# Solution

考虑扫描线，维护所有满足 $l_i \le p \le r_i$ 的询问 $i$ 操作了 $[l_i,p]$ 中的操作得到的结果。

每个询问需要在 $p=l_i$ 时插入（在操作之前），在 $p=r_i$ 时查询（在操作之后）。

每次操作，将 $x \le a_i - x$ 的位置翻转、整体加，并且和另一部分合并。

所以我们需要**支持值域有交合并的平衡树**。

我们平时用的 fhq-treap 的合并需要保证值域无交。显然不能使用启发式合并。

考虑以下算法：

合并 $u$ 和 $v$。不妨设 $u$ 的权值更小，设 $u$ 是新合并之后的根。

那么需要将 $v$ 按照 $u$ 的变量值分裂成两个子树，并且同时与 $u$ 的左右儿子合并。

可以证明，这个算法的复杂度为均摊 $O(\log^2 n)$（$n$ 和 $V$ 同阶）。

据说在发现有重复元素的时候需要手动去重，否则复杂度不对。我采用了并查集实现这一过程。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10;
int n,q,rt;
ll a[MAXN];
struct TAG {int flp;ll ad;};
struct Node {int ls,rs,fa,key;ll v;TAG tg;}t[MAXN];
inline TAG operator +(TAG A,TAG B) {if(B.flp) A.ad=-A.ad,A.flp^=1;return A.ad+=B.ad,A;}
inline ll operator +(ll A,TAG B) {if(B.flp) A=-A;A+=B.ad;return A;}
inline void assign(const int u,const TAG tg) {if(tg.flp) swap(t[u].ls,t[u].rs);return t[u].v=t[u].v+tg,t[u].tg=t[u].tg+tg,void();}
inline void push_up(const int u) {return t[t[u].ls].fa=t[t[u].rs].fa=u,void();}
inline void push_down(const int u) {if(t[u].tg.flp||t[u].tg.ad) assign(t[u].ls,t[u].tg),assign(t[u].rs,t[u].tg),t[u].tg={0,0};return ;}
inline void split(const int u,const ll val,int &p,int &q) {
	if(!u) return p=q=0,void();
	push_down(u);
	if(t[u].v<=val) return p=u,split(t[u].rs,val,t[u].rs,q),push_up(u),void();
	return q=u,split(t[u].ls,val,p,t[u].ls),push_up(u),void();
}
inline int merge(const int u,const int v) {
	if(!u||!v) return u|v;
	push_down(u),push_down(v);
	if(t[u].key<=t[v].key) return t[u].rs=merge(t[u].rs,v),push_up(u),u;
	return t[v].ls=merge(u,t[v].ls),push_up(v),v;	
}
int fa[MAXN];
int find(int k) {return (fa[k]==k)?k:(fa[k]=find(fa[k]));}
inline int Merge(int u,int v) {
	if(!u||!v) return u|v;
	if(t[u].key>t[v].key) swap(u,v);
	push_down(u),push_down(v);
	int A,B,C;split(v,t[u].v-1,A,C),split(C,t[u].v,B,C);
	if(B) fa[find(B)]=find(u);
	return t[u].ls=Merge(A,t[u].ls),t[u].rs=Merge(C,t[u].rs),push_up(u),u;
}
mt19937 myrand(time(NULL));
inline void get_node(const ll v,const int id) {return t[id]={0,0,0,myrand(),v,{0,0}},void();}
ll ori[MAXN],ans[MAXN];
vector<int> upd[MAXN],qr[MAXN];
inline void Update(const int id) {
	if(t[id].fa) Update(t[id].fa);
	push_down(id);
	return ;	
}
inline ll query(int id) {return id=find(id),Update(id),t[id].v;}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	ffor(i,1,n) cin>>a[i];
	ffor(i,1,q) {int l,r;fa[i]=i,cin>>ori[i]>>l>>r,upd[l].push_back(i),qr[r].push_back(i);}
	ffor(i,1,n) {
		for(auto id:upd[i]) {
			int A,B,C;
			split(rt,ori[id]-1,A,B),split(B,ori[id],B,C);
			if(B) fa[find(B)]=id;
			get_node(ori[id],id);
			rt=merge(merge(A,id),C);
		}
		int A,B;ll x=a[i]/2;
		while(x>a[i]-x) x--;
		split(rt,x,A,B),assign(A,{1,a[i]});
		rt=Merge(A,B);
		for(auto id:qr[i]) ans[id]=query(id);
	}
	ffor(i,1,q) cout<<ans[i]<<'\n';
	return 0;
}
```
