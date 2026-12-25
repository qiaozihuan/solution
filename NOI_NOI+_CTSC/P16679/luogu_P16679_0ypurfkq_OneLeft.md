## 题意
给定一个长度为 $n$ 的序列 $a$，初始所有元素均为 $0$。你需要维护如下操作：
1. 对于所有 $i\in[l,r]$，令 $a_i\gets x$。
2. 将所有 $x$ 修改为 $w$。具体的，对于所有 $i\in[l,r]\wedge a_i=x$，令 $a_i\gets w$。满足 $x\in[1,m]$，$w\in[0,m]$。
3. 交换 $x$ 和 $y$。具体的，对于所有 $i\in[l,r]\wedge a_i=x$，令 $a_i\gets y$，同时，对于所有 $i\in[l,r]\wedge a_i=y$，令 $a_i\gets x$。满足 $x,y\in[1,m]$。
4. 求 $\displaystyle\sum_{i=1}^n[a_i=w]$。
5. 求序列中出现最多次的值（不包括 $0$），若有出现次数相同则优先考虑较小的值。
## 做法
区间赋值操作再加上一下别的乱七八糟的操作，可以考虑用老司机树的方法维护，考虑求出每一种操作如何实现：
1. 区间赋值，老司机树的经典操作。
2. 将某个值修改为另一个值：我们在用老司机树维护不同区间的时候，可以顺手记录一下等于某个值 $i$ 的所有区间，令其所成的集合为 $st_i$，然后这里只需要将那些区间加入到另一个值（同时也需顺手修改老司机树维护的区间）即可。
3. 令将某个值 $x$ 修改为另一个值 $k$ 的操作称为 $modify(x,k)$，则交换 $x$ 和 $y$ 等价于先 $modify(x,m+1)$ 再 $modify(y,x)$ 最后 $modify(m+1,y)$。
4. 在维护 $st_i$ 的时候顺手记录一下即可。
5. 维护一棵线段树来求最大值即可。

考虑先分析时间复杂度。区间赋值操作会遍历所有被 $[l,r]$ 完全包含的区间，然后它们会被删除，均摊时间复杂度为 $O(q\log q)$，线段树时间复杂度为 $O(q\log q)$。然后我们可以发现，单次 $modify$ 操作的时间复杂度就可以去到 $O(q)$，这是我们不能接受的，考虑优化。

$modify$ 可以视为合并两个区间，而合并两个区间直接启发式合并就行了，这样就可以做到均摊 $O(q\log^2q)$（`set` 自身还有一个 $\log$）的时间复杂度。

实现细节见代码。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
struct data1
{
	int l,r;
	mutable int typ;
};
bool operator<(const data1&x,const data1&y){return x.l<y.l;}
struct data2{int mx,pos;};
data2 operator+(const data2&ls,const data2&rs){return !ls.pos||rs.mx>ls.mx||rs.mx==ls.mx&&rs.pos<ls.pos?rs:ls;}
#define ls (u<<1)
#define rs (u<<1|1)
class SegmentTree
{
	private:
		data2 node[N<<2];
		void PushUp(int u){node[u]=node[ls]+node[rs];}
	public:
		void update(int u,int l,int r,int x,int k)
		{
			if(l==r){node[u].mx+=k;return;}
			int mid=(l+r)>>1;
			if(x<=mid)update(ls,l,mid,x,k);
			else update(rs,mid+1,r,x,k);
			PushUp(u);
		}
		void modify(int u,int l,int r,int x,int k)
		{
			if(l==r){node[u].pos=k;return;}
			int mid=(l+r)>>1;
			if(x<=mid)modify(ls,l,mid,x,k);
			else modify(rs,mid+1,r,x,k);
			PushUp(u);
		}
		auto query(int u,int l,int r,int x,int y)
		{
			if(x<=l&&r<=y)return node[u];
			int mid=(l+r)>>1;
			if(y<=mid)return query(ls,l,mid,x,y);
			if(x>mid)return query(rs,mid+1,r,x,y);
			return query(ls,l,mid,x,y)+query(rs,mid+1,r,x,y);
		}
}tr;
#undef ls
#undef rs
set<data1>odt;
int mx=5e5,fa[N];
int find(int u){return fa[u]==u?u:fa[u]=find(fa[u]);}
set<pair<int,int>>st[N];
auto split(int n,int x)
{
	if(x>n)return odt.end();
	auto it=odt.lower_bound({x,0,0});
	if(it!=odt.end()&&it->l==x)return it;
	it--;
	int l=it->l,r=it->r,typ=it->typ;
	auto pos=st[find(typ)].lower_bound({l,0});
	st[find(typ)].erase(pos),st[find(typ)].insert({l,x-1});
	if(x<=r)st[find(typ)].insert({x,r});
	odt.erase(it);
	odt.insert({l,x-1,typ});
	if(x<=r)return odt.insert({x,r,typ}).first;
	return odt.end();
}
void remove(set<data1>::iterator it)
{
	int l=it->l,r=it->r,typ=find(it->typ);
	tr.update(1,1,mx,typ,l-r-1);
	st[typ].erase(st[typ].lower_bound({l,0}));
}
void cover(int&x,int&k)
{
	bool flg=false;
	int u=find(x),v=find(k);
	if(st[u].size()>st[v].size())
	{
		int id1=tr.query(1,1,mx,u,u).pos,id2=tr.query(1,1,mx,v,v).pos;
		tr.modify(1,1,mx,v,id1),tr.modify(1,1,mx,u,id2);
		swap(st[u],st[v]),swap(u,v),swap(x,k),flg=true;
	}
	for(auto[l,r]:st[u])
	{
		st[v].insert({l,r});
		auto pos=odt.lower_bound({l,0,0});
		pos->typ=k;
	}
	int len=tr.query(1,1,mx,u,u).mx;
	tr.update(1,1,mx,u,-len),tr.update(1,1,mx,v,len);
	st[u].clear();
	fa[u]=v;
}
int tot=1,id[N];
void modify(int x,int k)
{
	if(!id[x])return;
	if(!id[k])id[k]=++tot,fa[tot]=tot,tr.modify(1,1,mx,tot,k);
	cover(id[x],id[k]);id[x]=0;
}
signed main()
{
	cin.tie(0)->sync_with_stdio(0);
	int n,m,q;cin>>n>>m>>q;
	odt.insert({1,n,1}),tr.update(1,1,mx,1,n),st[1].insert({1,n}),id[0]=1,fa[1]=1;
	for(int op,x,y,k;q;q--)
	{
		cin>>op;
		if(op==1)
		{
			cin>>x>>y>>k;
			if(!id[k])id[k]=++tot,fa[tot]=tot,tr.modify(1,1,mx,tot,k);
			k=id[k];
			auto itr=split(n,y+1),itl=split(n,x);
			for(auto it=itl;it!=itr;it++)remove(it);
			tr.update(1,1,mx,find(k),y-x+1);
			st[k].insert({x,y}),odt.erase(itl,itr),odt.insert({x,y,k});
		}
		if(op==2)cin>>x>>k,modify(x,k);
		if(op==3)cin>>x>>y,modify(x,m+1),modify(y,x),modify(m+1,y);
		if(op==4)cin>>k,cout<<(id[k]?tr.query(1,1,mx,find(id[k]),find(id[k])).mx:0)<<'\n';
		if(op==5)
		{
			auto ans=tr.query(1,1,mx,2,mx);
			cout<<(ans.mx?ans.pos:0)<<'\n';
		}
	}
	return 0;
}
```
