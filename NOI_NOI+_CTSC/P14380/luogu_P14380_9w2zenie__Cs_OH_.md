**警告：使用本做法可能浪费整整一天调代码。**

本官考验你的数据结构能力。

发现定义的东西不好直接表示，而又注意到如果 $f(l_1,r_1)=f(l_2,r_2)$，那么它们一定都等于 $f(\max(l_1,l_2),\min(r_1,r_2))$。因此挑选最接近的一对 $l,r$ 来计数。

定义这些 $(l,r)$ 是**极小的**。不难发现一对 $(l,r)$ 是**极小的**当且仅当 $f(l,r)\neq f(l+1,r)$ 且 $f(l,r)\neq f(l,r-1)$。进一步转化得到此时 $f(l,r)$ （也就是题目里面定义的那一颗树）上 $l,r$ 均是叶子节点。

定义 $a_i$ 表示最大的 $j$ 使得 $f(i,j)$ 上 $i$ 是叶子节点，$b_i$ 表示最小的 $j$ 使得 $f(j,i)$ 上 $i$ 是叶子节点。由于作者极菜，不知道怎么快速方便地计算，遂使用了一个大主席树。各位大神应该有更加简单的方法。

问题转换为求 $L\le l\le r\le R$ 且 $a_l\ge r$ 且 $b_r\le l$ 的 $(l,r)$ 个数。

一坨限制条件挺吓人，把它拆开成满足 $l\le R$ 的减去满足 $l<L$ 的。其他限制条件不变。

考虑扫描线。对于每个 $i$，定义数组 $c_{i,j}=[b_j\le i \wedge j\ge i]$。每次需要把位置 $j$ 增加 $c_{i,j}$。注意到 $c_j$ 的变化总共只有 $O(n)$ 次，考虑线段树暴力维护。这时候就是一个线段树上没啥用的 trick 了，由于已经可做了，就懒得想下去了。

这题就这么搞完了。建议神智清醒的时候做，这里给出一份超长的代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
ll n,q,uu,vv,a[500005],b[500005];
vector<ll> son[500005];
ll dfn[500005],pos[500005],sz[500005];
bool vis[500005];
ll ans[500005];
struct tskk{ll x,y,num;}p[1000005];
vector<ll> st[500005],ed[500005];
bool cmp(tskk a,tskk b){return a.x<b.x;}
struct persistree
{
	ll root[500005],ls[10000005],rs[10000005];
	ll cnt[10000005],v;
	void init(ll x)
	{
		v=0;
		for(int i=0;i<=x;i++) root[i]=++v;
	}
	void ins(ll nd,ll lnd,ll l,ll r,ll x)
	{
		cnt[nd]=cnt[lnd]+1;
		if(l==r) return;
		ll mid=(l+r)/2;
		if(x<=mid)
		{
			rs[nd]=rs[lnd],ls[nd]=++v;
			ins(ls[nd],ls[lnd],l,mid,x);
		}
		else
		{
			ls[nd]=ls[lnd],rs[nd]=++v;
			ins(rs[nd],rs[lnd],mid+1,r,x);
		}
		cnt[nd]=cnt[ls[nd]]+cnt[rs[nd]];
	}
	ll qu(ll lnd,ll rnd,ll l,ll r,ll x)
	{
		if(l==r) return cnt[rnd]-cnt[lnd];
		ll mid=(l+r)/2;
		if(x<=mid) return qu(ls[lnd],ls[rnd],l,mid,x);
		else return qu(rs[lnd],rs[rnd],mid+1,r,x);
		return 502424;
	}
	ll getsum(ll lnd,ll rnd,ll l,ll r,ll le,ll ri)
	{
		if(le<=l&&r<=ri) return cnt[rnd]-cnt[lnd];
		ll mid=(l+r)/2,res=0;
		if(le<=mid) res+=getsum(ls[lnd],ls[rnd],l,mid,le,ri);
		if(ri>mid) res+=getsum(rs[lnd],rs[rnd],mid+1,r,le,ri);
		return res;
	}
	ll getmn(ll lnd,ll rnd,ll l,ll r)
	{
		if(l==r) return l;
		ll mid=(l+r)/2;
		if(cnt[ls[rnd]]-cnt[ls[lnd]]) return getmn(ls[lnd],ls[rnd],l,mid);
		return getmn(rs[lnd],rs[rnd],mid+1,r);
	}
	ll getmx(ll lnd,ll rnd,ll l,ll r)
	{
		if(l==r) return l;
		ll mid=(l+r)/2;
		if(cnt[rs[rnd]]-cnt[rs[lnd]]) return getmx(rs[lnd],rs[rnd],mid+1,r);
		return getmx(ls[lnd],ls[rnd],l,mid);
	}
	ll getnxt(ll lnd,ll rnd,ll l,ll r,ll pos)
	{
		if(l==r)
		{
			if(cnt[rnd]-cnt[lnd]>0) return l;
			return n+1;
		}
		ll mid=(l+r)/2;
		if(pos<=mid)
		{
			ll tt=getnxt(ls[lnd],ls[rnd],l,mid,pos);
			if(tt<=mid) return tt;
			else if(cnt[rs[rnd]]-cnt[rs[lnd]]) return getmn(rs[lnd],rs[rnd],mid+1,r);
			else return n+1;
		}
		return getnxt(rs[lnd],rs[rnd],mid+1,r,pos);
	}
	ll getlst(ll lnd,ll rnd,ll l,ll r,ll pos)
	{
		if(l==r)
		{
			if(cnt[rnd]-cnt[lnd]>0) return l;
			return 0;
		}
		ll mid=(l+r)/2;
		if(pos>mid)
		{
			ll tt=getlst(rs[lnd],rs[rnd],mid+1,r,pos);
			if(tt>mid) return tt;
			else if(cnt[ls[rnd]]-cnt[ls[lnd]]) return getmx(ls[lnd],ls[rnd],l,mid);
			else return 0;
		}
		return getlst(ls[lnd],ls[rnd],l,mid,pos);
	}
}psegt;
struct segtree
{
	ll s[2000005],pls[2000005],plssum[2000005];
	void build(ll rt,ll l,ll r)
	{
		s[rt]=0,pls[rt]=0,plssum[rt]=0;
		if(l==r) return;
		ll mid=(l+r)/2;
		build(rt<<1,l,mid);
		build(rt<<1|1,mid+1,r);
	}
	void pushup(ll rt)
	{
		s[rt]=s[rt<<1]+s[rt<<1|1];
		plssum[rt]=plssum[rt<<1]+plssum[rt<<1|1];
	}
	void pushdown(ll rt)
	{
		if(pls[rt])
		{
			pls[rt<<1]+=pls[rt];
			pls[rt<<1|1]+=pls[rt];
			s[rt<<1]+=plssum[rt<<1]*pls[rt];
			s[rt<<1|1]+=plssum[rt<<1|1]*pls[rt];
			pls[rt]=0; 
		}
	}
	void plsrange(ll rt,ll l,ll r,ll le,ll ri)
	{
		if(le<=l&&r<=ri)
		{
			pls[rt]++;s[rt]+=plssum[rt];
			return;
		}
		ll mid=(l+r)/2;
		pushdown(rt);
		if(le<=mid) plsrange(rt<<1,l,mid,le,ri);
		if(ri>mid) plsrange(rt<<1|1,mid+1,r,le,ri);
		pushup(rt);
	}
	void cgpls(ll rt,ll l,ll r,ll x,ll k)
	{
		if(l==r){plssum[rt]=k;return;}
		ll mid=(l+r)/2;
		pushdown(rt);
		if(x<=mid) cgpls(rt<<1,l,mid,x,k);
		else cgpls(rt<<1|1,mid+1,r,x,k);
		pushup(rt);
	}
	ll getsum(ll rt,ll l,ll r,ll le,ll ri)
	{
		if(le<=l&&r<=ri) return s[rt];
		ll mid=(l+r)/2,res=0;
		pushdown(rt);
		if(le<=mid) res+=getsum(rt<<1,l,mid,le,ri);
		if(ri>mid) res+=getsum(rt<<1|1,mid+1,r,le,ri);
		pushup(rt);
		return res;
	}
}s;
void dfs(ll x)
{
	dfn[x]=++vv;
	pos[vv]=x;
	vis[x]=true,sz[x]=1;
	psegt.ins(psegt.root[vv],psegt.root[vv-1],1,n,x);
	for(ll nd:son[x])
		if(!vis[nd]) dfs(nd),sz[x]+=sz[nd];
}
int main()
{
	scanf("%lld%lld",&n,&q);
	for(int i=1;i<n;i++)
	{
		scanf("%lld%lld",&uu,&vv);
		son[uu].push_back(vv);
		son[vv].push_back(uu);
	}
	psegt.init(n);
	uu=0,vv=0;
	dfs(1);
	for(int i=1;i<n;i++)
	{
		ll res=n+1;
		for(ll nd:son[i])
		{
			if(dfn[nd]>dfn[i])
			{
				if(psegt.qu(psegt.root[dfn[nd]-1],psegt.root[dfn[nd]+sz[nd]-1],1,n,i+1)) continue;
				res=min(res,psegt.getnxt(psegt.root[dfn[nd]-1],psegt.root[dfn[nd]+sz[nd]-1],1,n,i+1));
			}
		}
		a[i]=res-1;
		if(psegt.qu(0,psegt.root[dfn[i]-1],1,n,i+1)) continue;
		if(psegt.qu(psegt.root[dfn[i]+sz[i]-1],psegt.root[n],1,n,i+1)) continue;
		a[i]=min(a[i],psegt.getnxt(0,psegt.root[dfn[i]-1],1,n,i+1)-1);
		a[i]=min(a[i],psegt.getnxt(psegt.root[dfn[i]+sz[i]-1],psegt.root[n],1,n,i+1)-1);
	}
	a[n]=n+1;
	for(int i=2;i<=n;i++)
	{
		ll res=0;
		for(ll nd:son[i])
		{
			if(dfn[nd]>dfn[i])
			{
				if(psegt.qu(psegt.root[dfn[nd]-1],psegt.root[dfn[nd]+sz[nd]-1],1,n,i-1)) continue;
				res=max(res,psegt.getlst(psegt.root[dfn[nd]-1],psegt.root[dfn[nd]+sz[nd]-1],1,n,i-1));
			}
		}
		b[i]=res+1;
		if(psegt.qu(0,psegt.root[dfn[i]-1],1,n,i-1)) continue;
		if(psegt.qu(psegt.root[dfn[i]+sz[i]-1],psegt.root[n],1,n,i-1)) continue;
		b[i]=max(b[i],psegt.getlst(0,psegt.root[dfn[i]-1],1,n,i-1)+1);
		b[i]=max(b[i],psegt.getlst(psegt.root[dfn[i]+sz[i]-1],psegt.root[n],1,n,i-1)+1);
	}
	for(int i=1;i<=q;i++)
	{
		ll le=0,ri=0;
		scanf("%lld%lld",&le,&ri);
		p[i*2-1].x=le-1;
		p[i*2-1].y=ri;
		p[i*2].x=ri;
		p[i*2].y=ri;
		p[i*2-1].num=-i;
		p[i*2].num=i;
	}
	for(int i=1;i<=n;i++) a[i]=min(a[i],n),b[i]=max(b[i],1ll); 
	q*=2;
	sort(p+1,p+q+1,cmp);
	ll v=0;
	for(int i=1;i<=n;i++) st[b[i]].push_back(i),ed[i+1].push_back(i);
	for(int i=0;i<=n;i++)
	{
		for(ll nd:st[i]) s.cgpls(1,1,n,nd,1);
		for(ll nd:ed[i]) s.cgpls(1,1,n,nd,0);
		if(i>0){if(i<=a[i]) s.plsrange(1,1,n,i,a[i]);}
		while(v<q&&p[v+1].x==i)
		{
			if(p[v+1].num>0) ans[p[v+1].num]+=s.getsum(1,1,n,1,p[v+1].y);
			else ans[-p[v+1].num]-=s.getsum(1,1,n,1,p[v+1].y);
			v++;
		}
	}
	for(int i=1;i*2<=q;i++) printf("%lld\n",ans[i]);
	return 0;
}
```
