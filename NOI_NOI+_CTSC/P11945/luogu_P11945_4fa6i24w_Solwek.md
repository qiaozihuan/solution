考虑先对着 $x$ 扫描线。

扫到一条线段之后，找到所有与这条线段有交的线段，然后将这两个矩形合并一下，但这样太劣了，会合并很多不用合并的线段。

考虑对于每个坐标 $i$ 记一个 $id_i$ 表示覆盖 $i$ 的**其中**一条线段编号，每次只需要找到所有 $id_i,i\in [l,r]$ 合并，然后把 $i\in[l,r]$ 的 $id_i$ 全部赋值成当前矩形的编号，因为他们合并完之后肯定在一个连通块里了，所以直接覆盖正确性是对的。那么用珂朵莉树就可以维护插入了。

但是删除很麻烦，而且如果要按照上面的做法就不能只记 $id_i$ 了，而是要记所有编号，这显然是不优的。

考虑不真正删除这个东西，而是让这个东西失效，类似于懒标记，等我查询的时候再去管它。先用线段树维护 $[l,r]$ 是否与之前线段有交，这个只需要区间加区间和即可，那么我想要让 $[l,r]$ 与 $[l',r']$ 合并的时候，先判断一下 $[l',r']$ 这个区间是不是真的有线段，真的有线段就合并，没有线段就不合并，然后再区间覆盖掉，正确性显然。

时间复杂度 $O(n\log n+n\alpha (n))$。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;

const ll N=1000010;
ll x[N],y[N],a[N],b[N],c[N],d[N],fa[N];
ll tr[N<<2],add[N<<2];
struct node{
	ll l,r,id,v;
};
vector<node>g[N];
ll totx,toty;
bool cmp(node x,node y){
	return x.v<y.v;
}
void updadd(ll p,ll len,ll v){
	tr[p]+=len*v;
	add[p]+=v;
}
void pushdown(ll p,ll l,ll r){
	ll mid=(l+r)>>1;
	if(add[p]){
		updadd(p<<1,mid-l+1,add[p]);
		updadd(p<<1|1,r-mid,add[p]);
		add[p]=0;
	}
}
void update(ll l,ll r,ll p,ll a,ll b,ll v){
	if(l>b||r<a)return;
	if(a<=l&&r<=b){
		updadd(p,r-l+1,v);
		return;
	}
	pushdown(p,l,r);
	ll mid=(l+r)>>1;
	update(l,mid,p<<1,a,b,v);
	update(mid+1,r,p<<1|1,a,b,v);
	tr[p]=tr[p<<1]+tr[p<<1|1];
}
ll query(ll l,ll r,ll p,ll a,ll b){
	if(l>b||r<a)return 0;
	if(a<=l&&r<=b)return tr[p];
	pushdown(p,l,r);
	ll mid=(l+r)>>1;
	return query(l,mid,p<<1,a,b)+query(mid+1,r,p<<1|1,a,b);
}
struct qwq{
  	ll l,r;
  	mutable ll v;
  	bool operator<(const qwq &o)const{return l<o.l;}
};
set<qwq>odt;
ll find(ll x){
	return (x==fa[x]?x:fa[x]=find(fa[x]));
}
void merge(ll x,ll y){
	if(!x||!y)return;
	x=find(x);y=find(y);
	if(x!=y)fa[x]=y;
}
auto split(ll x){
  	auto it=odt.lower_bound({x,0,0});
  	if(it!=odt.end()&&it->l==x)return it;
  	it--;
  	ll l=it->l,r=it->r,v=it->v;
  	odt.erase(it);
  	odt.insert({l,x-1,v});
  	return odt.insert({x,r,v}).first;
}
void assign(ll l,ll r,ll v){
  	auto itr=split(r+1),itl=split(l);
  	odt.erase(itl,itr);
  	odt.insert({l,r,v});
}
void perform(ll l,ll r,ll v){
	auto itr=split(r+1),itl=split(l);
	for(;itl!=itr;itl++){
		if(query(1,toty,1,(*itl).l,(*itl).r)){
			merge((*itl).v,v);
		}
	}	
	assign(l,r,v);
}
vector<int>find_union(int n,vector<int>A,vector<int>B,vector<int>C,vector<int>D){
	for(ll i=1;i<=n;i++)fa[i]=i;
	totx=0,toty=0; 
	for(ll i=1;i<=n;i++){
		a[i]=A[i-1];b[i]=B[i-1];
		c[i]=C[i-1];d[i]=D[i-1];
		x[++totx]=a[i];x[++totx]=c[i];
		y[++toty]=b[i];y[++toty]=d[i];
	}
	sort(x+1,x+totx+1);
	sort(y+1,y+toty+1);
	for(ll i=1;i<=n;i++){
		ll l=lower_bound(x+1,x+totx+1,a[i])-x,r=lower_bound(x+1,x+totx+1,c[i])-x;
		ll ql=lower_bound(y+1,y+toty+1,b[i])-y,qr=lower_bound(y+1,y+toty+1,d[i])-y;
		g[l].push_back({ql,qr,i,1});
		g[r+1].push_back({ql,qr,i,-1});
	}
	odt.insert({1,toty,0});
	for(ll i=1;i<=totx;i++){
		sort(g[i].begin(),g[i].end(),cmp);
		for(auto v:g[i]){
			if(v.v==1)perform(v.l,v.r,v.id);
			update(1,toty,1,v.l,v.r,v.v);
		}
	} 
	vector<int>tmp;
	map<int,int>qwq;
	for(int i=1;i<=n;i++)qwq[find(i)]=1;
	int totw=0;
	for(auto it=qwq.begin();it!=qwq.end();it++)it->second=totw++;
	for(ll i=1;i<=n;i++)tmp.push_back(qwq[find(i)]);
	return tmp;
}
```
