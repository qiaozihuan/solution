~~大家好，我非常喜欢暴力数据结构，所以说我用珂朵莉树套线段树解决了这个问题。~~

考虑用珂朵莉树维护很多段有序的区间，那么每次对 $[l,r]$ 进行排序，相当于先把 $l,r$ 所在的区间裂开，然后再将中间的所有区间合并成一个有序区间。

观察整个过程，发现如果直接维护区间里的数肯定是维护不了的。但是区间已经有序了，那我们就不需要再维护具体的顺序了，所以我们相当于维护很多集合的分裂和合并，采用线段树就可以解决了。

不同于珂朵莉树板子的是，这题的复杂度是有保障的。因为每次操作都只会进行两次 `split` 操作，所以这部分时间复杂度是 $O(q \log n)$ 的，又因为每次合并操作会使得线段树的节点对应减少，所以均摊还是 $O(n\log n)$ 量级的。所以我们就以单 $\log$ 的做法过掉了这道题目。


```cpp
#include<bits/stdc++.h>
#define lc(x) son[x][0]
#define rc(x) son[x][1]
#define N 100005
using namespace std;
int n,m,a[N*64],son[N*64][2],idx,rt[N];
void update(int &x,int l,int r,int k){
	if(!x)x=++idx;a[x]++;
	if(l==r)return;
	int mid=(l+r)>>1;
	if(k<=mid)update(lc(x),l,mid,k);
	else update(rc(x),mid+1,r,k);
}
int query(int x,int l,int r){
	if(l==r)return l;
	int mid=(l+r)>>1;
	if(lc(x))return query(lc(x),l,mid);
	else return query(rc(x),mid+1,r);
}
int merge(int x,int y){
	if(!x||!y)return x+y;
	lc(x)=merge(lc(x),lc(y));rc(x)=merge(rc(x),rc(y));
	return a[x]+=a[y],x;
}
void split(int &x,int y,int k,int p){
	if(a[y]==k)return;x=++idx;
	a[x]=a[y]-k;a[y]=k;
	if(k<=a[son[y][p]])split(son[x][p],son[y][p],k,p),son[x][!p]=son[y][!p],son[y][!p]=0;
	else split(son[x][!p],son[y][!p],k-a[son[y][p]],p);
}
struct node{
	int l,r;mutable int v;
	friend bool operator<(const node& a,const node &b){
		return a.l<b.l;
	}
};
set<node>s;
auto split(int p){
	auto it=s.lower_bound({p,0,0});
	if(it!=s.end()&&it->l==p)return it;it--;
	int l=it->l,r=it->r,v=it->v;s.erase(it);split(rt[p],rt[l],p-l,v);
	s.insert({l,p-1,v});return s.insert({p,r,v}).first;
}
void solve(int op,int l,int r){
	auto R=split(r+1),L=split(l);L->v=op;
	for(auto i=++L;i!=R;++i)merge(rt[l],rt[i->l]);
	s.erase(L,R);
}
int ask(int x){
	split(x+1);split(x);
	return query(rt[x],1,n);
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m;s.insert({n+1,n+1,0});
	for(int i=1;i<=n;++i)update(rt[i],1,n,i),s.insert({i,i,0});
	while(m--){
		int op,x;cin>>op>>x;
		if(op==0)solve(1,1,x);
		else solve(0,x,n);
	}
	for(int i=1;i<=n;++i)cout<<ask(i)<<" ";
	return 0;
}
```
