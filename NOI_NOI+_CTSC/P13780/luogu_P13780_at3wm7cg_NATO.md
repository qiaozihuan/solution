学到了自己没见过的典，必须记下来！

神秘结论：一个序列的极小 $\operatorname{mex}$ 区间（指任意一个真子区间 $\operatorname{mex}$ 均小于它的 $\operatorname{mex}$ 的区间）只有 $O(n)$ 个。

证明是考虑这样的区间 $a_l\neq a_r$，钦定 $a_l<a_r$，由于删掉两侧会变，则 $\operatorname{mex}(l+1,r-1)=a_l$，固定 $r-1$ 你找到的 $\operatorname{mex}(l+1,r-1)$ 随 $l$ 变小而变大，所以你至多会找到一种 $a_l$ 满足条件，而多个显然取更大 $l$ 才是极小的，故你只能找到一个对应的 $l$。

求这个你可以从小到大搞出所有 $\operatorname{mex}=x$ 的极小区间，然后把它们左右分别扩展到左右第一个 $x$ 的位置，把这两个区间分别丢到对应 $\operatorname{mex}$ 即可。

区间 $\operatorname{mex}$ 主席树乱做。

搞出区间后你离线做个扫描线维护每个 $\operatorname{mex}$ 的最右 $l$ 线段树二分即可。

时间复杂度 $O(n\log n)$。

代码：

```cpp
#include<bits/stdc++.h>
#define ll int
#define INF 19260817
using namespace std;
ll n,q;
ll a[1000005];
ll rt[1000005];
struct MIN_MAX
{
	struct tree
	{
		ll minn;
		ll son[2];
		#define ls(id) tr[id].son[0]
		#define rs(id) tr[id].son[1]
	}tr[32000005];
	ll cot;
	void update(ll &id,ll l,ll r,ll ml,ll val)
	{
		ll yid=id;
		tr[id=++cot]=tr[yid];
		if(l==r)
		{
			tr[id].minn=val;
			return;
		}
		ll mid=l+r>>1;
		if(ml<=mid)update(ls(id),l,mid,ml,val);
		else update(rs(id),mid+1,r,ml,val);
		tr[id].minn=min(tr[ls(id)].minn,tr[rs(id)].minn);
	}
	ll query(ll id,ll l,ll r,ll ml,ll mr)
	{
		if(!id)return 0;
		if(ml<=l&&r<=mr)return tr[id].minn;
		ll mid=l+r>>1;
		if(mr<=mid)return query(ls(id),l,mid,ml,mr);
		if(ml>mid)return query(rs(id),1+mid,r,ml,mr);
		return min(query(ls(id),l,mid,ml,mr),query(rs(id),1+mid,r,ml,mr));
	}
	ll find(ll id,ll l,ll r,ll minl)
	{
		if(l==r)return l;
		ll mid=l+r>>1;
		if(minl<=tr[ls(id)].minn)return find(rs(id),mid+1,r,minl);
		return find(ls(id),l,mid,minl);
	}
	#undef ls
	#undef rs
}ss;
struct SGT
{
	ll tr[4000010];
	#define ls(id) id*2
	#define rs(id) id*2+1
	void clear()
	{
		for(ll i=1;i<=4*n;++i)tr[i]=-INF;
	}
	void update(ll id,ll l,ll r,ll ml,ll val)
	{
		if(l==r)
		{
			tr[id]=val;
			return;
		}
		ll mid=l+r>>1;
		if(ml<=mid)update(ls(id),l,mid,ml,val);
		else update(rs(id),mid+1,r,ml,val);
		tr[id]=min(tr[ls(id)],tr[rs(id)]);
	}
	ll query(ll id,ll l,ll r,ll ml,ll mr)
	{
		if(ml<=l&&r<=mr)return tr[id];
		ll mid=l+r>>1;
		if(mr<=mid)return query(ls(id),l,mid,ml,mr);
		if(ml>mid)return query(rs(id),1+mid,r,ml,mr);
		return min(query(ls(id),l,mid,ml,mr),query(rs(id),1+mid,r,ml,mr));
	}
	ll find(ll id,ll l,ll r,ll minl)
	{
		if(l==r)return l;
		ll mid=l+r>>1;
		if(minl<=tr[ls(id)])return find(rs(id),mid+1,r,minl);
		return find(ls(id),l,mid,minl);
	}
}s;
struct px
{
	ll l,r,x;
	bool operator<(const px&b)const
	{
		return r<b.r;
	}
};
vector<px>d;
ll res[1000005];
vector<pair<ll,ll>>ask[1000005],val[1000005];
vector<ll>where[1000005];
ll get_mex(ll l,ll r)
{
	if(l<=ss.tr[rt[r]].minn)return n+1;
	return ss.find(rt[r],1,n,l);
}
bool cmp(pair<ll,ll>a,pair<ll,ll>b)
{
	return (a.first^b.first)?a.first>b.first:a.second<b.second;
}
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>q;
	for(ll i=1;i<=n;++i)
	cin>>a[i],where[a[i]].emplace_back(i),rt[i]=rt[i-1],ss.update(rt[i],1,n,a[i],i),val[(a[i]==1?2:1)].emplace_back(make_pair(i,i));
	for(ll i=1;i<=n+1;++i)
	{
		vector<pair<ll,ll>>nv;
		sort(val[i].begin(),val[i].end(),cmp);
		ll nr=INF;
		for(auto it:val[i])
		{
			if(it.second>=nr)continue;
			nv.emplace_back(it);nr=it.second;
		}
		swap(val[i],nv);
		for(auto it:val[i])
		{
			d.emplace_back((px){it.first,it.second,i});
			auto nl=lower_bound(where[i].begin(),where[i].end(),it.first),nr=lower_bound(where[i].begin(),where[i].end(),it.second);
			if(nl!=where[i].begin())
			val[get_mex(*(nl-1),it.second)].emplace_back(make_pair(*(nl-1),it.second));
			if(nr!=where[i].end())
			val[get_mex(it.first,*nr)].emplace_back(make_pair(it.first,*nr));
		}
	}
	n+=2;
	s.clear();
	ll l,r;
	for(ll i=1;i<=q;++i)cin>>l>>r,ask[r].emplace_back(make_pair(l,i));
	sort(d.begin(),d.end());
	ll nr=0;
	for(ll i=1;i<=n-2;++i)
	{
		while(nr<d.size()&&d[nr].r<=i)s.update(1,1,n,d[nr].x,d[nr].l),++nr;
		for(auto it:ask[i])res[it.second]=s.find(1,1,n,it.first);
	}
	for(ll i=1;i<=q;++i)cout<<res[i]<<'\n';
}
```
