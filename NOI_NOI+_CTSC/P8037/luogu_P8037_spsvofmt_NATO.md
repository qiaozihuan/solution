【数据删除】 sol。

### 思路浅析：

我们钦定左端点是合法区间的最小值，右端点是最大值，下面默认只讨论我们钦定的情况，相反情况把值翻转后再跑一遍即可。

考虑离线扫描线，将询问挂到 $r$，维护左端点的贡献。

当我们扫描到位置 $i$，考虑以它为右端点的合法左端点。

我们发现对于一个位置 $j$ 合法当且仅当 $\max\limits_{k=j}^ia_k=a_i$ 和 $\min\limits_{k=j}^ia_k=a_j$ 均成立。

维护后缀 $\min,\max$，容易想到单调栈维护之。

具体地，对于位置 $i$，先用单调栈扫出最小的满足 $\max\limits_{k=j}^ia_k=a_i$ 的 $j$。

然后用单调栈维护后缀 $\min$。

考虑 $l$ 的限制，建立线段树，每个位置表示以该位置为左端点，合法的最大长度。 

考虑已经出栈的部分最大合法右端点已经固定了，出栈时丢入线段树即可。

而当前这个位置显然只会更新单调栈上的一段后缀，用单调栈二分出即可。考虑开一颗线段树维护单调栈内长度最大值，当前位置的更新即是后缀覆盖。

注意到一个区间被覆盖时必然是最左边那个位置对应的长度最长，直接将最大长度赋为 $i-st_l+1$ ，在线段树上直接打标记即可。

查询即取维护出栈的线段树和维护栈内答案的线段树中对应区间的最大值即可。

时间复杂度 $O((n+q)\log n)$。

#### 参考代码：


```cpp
#include<bits/stdc++.h>
#define ll long long
#define INF 214748364719260817ll
#define un unsigned
using namespace std;
ll n,q;
ll a[500005],b[500005];
ll ans[500005];
struct px
{
	ll l,uid;
};
vector<px>ask[500005];
stack<ll>s;
ll st[500005];
ll tr[2000005];
#define ls(id) id*2
#define rs(id) id*2+1
void update(ll id,ll l,ll r,ll ml,ll val)
{
	if(l==r)
	{
		tr[id]=max(tr[id],val);return;
	}
	ll mid=l+r>>1;
	if(ml<=mid)update(ls(id),l,mid,ml,val);
	else update(rs(id),1+mid,r,ml,val);
	tr[id]=max(tr[ls(id)],tr[rs(id)]);
}
ll query(ll id,ll l,ll r,ll ml,ll mr)
{
	if(ml<=l&&r<=mr)return tr[id];
	ll mid=l+r>>1,res=0;
	if(ml<=mid)res=max(res,query(ls(id),l,mid,ml,mr));
	if(mr>mid)res=max(res,query(rs(id),1+mid,r,ml,mr));
	return res;
}
struct SGT
{
	struct tree
	{
		ll maxr_tag,maxn;
	}tr[2000005];
	void pushup(ll id)
	{
		tr[id].maxn=max(tr[ls(id)].maxn,tr[rs(id)].maxn);
	}
	void add_tag(ll id,ll l,ll r,ll val)
	{
		tr[id].maxr_tag=val;tr[id].maxn=val-st[l]+1;
	}
	void pushdown(ll id,ll l,ll r)
	{
		if(!tr[id].maxr_tag)return;
		ll mid=l+r>>1;
		add_tag(ls(id),l,mid,tr[id].maxr_tag);
		add_tag(rs(id),1+mid,r,tr[id].maxr_tag);
		tr[id].maxr_tag=0;
	}
	void update(ll id,ll l,ll r,ll ml,ll mr,ll val)
	{
		if(ml<=l&&r<=mr)
		{
			add_tag(id,l,r,val);return;
		}
		ll mid=l+r>>1;
		pushdown(id,l,r);
		if(ml<=mid)update(ls(id),l,mid,ml,mr,val);
		if(mr>mid)update(rs(id),1+mid,r,ml,mr,val);
		pushup(id);
	}
	ll query(ll id,ll l,ll r,ll ml,ll mr)
	{
		if(ml<=l&&r<=mr)return tr[id].maxn;
		pushdown(id,l,r);
		ll mid=l+r>>1,res=0;
		if(ml<=mid)res=max(res,query(ls(id),l,mid,ml,mr));
		if(mr>mid)res=max(res,query(rs(id),1+mid,r,ml,mr));
		pushup(id);
		return res;
	}
}sgt;
ll l[500005];
void solve()
{
	while(!s.empty())s.pop();
	for(ll i=1;i<=4*n;++i)tr[i]=0,sgt.tr[i].maxn=sgt.tr[i].maxr_tag=0;
	for(ll i=1;i<=n;++i)
	{
		l[i]=0;
		while(!s.empty()&&a[s.top()]<=a[i])s.pop();
		if(!s.empty())l[i]=s.top();
		s.push(i);
	}
	while(!s.empty())s.pop();
	for(ll i=1;i<=n;++i)
	{
		while(!s.empty()&&a[s.top()]>a[i])
		{
			ll val=sgt.query(1,1,n,s.size(),s.size());
			update(1,1,n,s.top(),val);
			s.pop();
		}
		s.push(i);st[s.size()]=i;
		ll where=upper_bound(st+1,st+1+s.size(),l[i])-st;
		sgt.update(1,1,n,where,s.size(),i);
		for(auto it:ask[i])
		{
			ll where=lower_bound(st+1,st+1+s.size(),it.l)-st;
			ans[it.uid]=max(ans[it.uid],max(query(1,1,n,it.l,i),sgt.query(1,1,n,where,s.size())));
		}
	}
}
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	for(ll i=1;i<=n;++i)cin>>a[i],b[i]=a[i];
	sort(b+1,b+1+n);
	ll cot=unique(b+1,b+1+n)-b-1;
	for(ll i=1;i<=n;++i)a[i]=lower_bound(b+1,b+1+cot,a[i])-b;
	cin>>q;
	ll l,r;
	for(ll i=1;i<=q;++i)
	{
		cin>>l>>r;ask[r].push_back((px){l,i});
	}
	solve();
	for(ll i=1;i<=n;++i)a[i]=cot-a[i]+1;
	solve();
	for(ll i=1;i<=q;++i)
	cout<<ans[i]<<'\n';
}
```
