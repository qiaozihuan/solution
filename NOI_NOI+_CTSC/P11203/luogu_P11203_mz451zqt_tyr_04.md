[传送门](https://www.luogu.com.cn/problem/P11203)

鲜花：NOIP 模拟 T3，看错 T1 题意被绿创飞，开这道题时思路出得非常快，如果少卡一会儿 T1 应该是能切的，正好两个多月没写题解了，写来纪念一下。

### 题意

某天，有 $n$ 位客人来到餐厅就餐，其中第 $i$ 位客人 $l_i$ 到达餐厅，$r_i$ 离开餐厅（即 $l_i + 1 \sim r_i$ 这段区间内每个时间点都在餐厅内）。刚开始有 $1$ 人感染了传染病（此人在进餐厅前被感染），如果有一位没有感染的顾客与一位或多位感染的顾客同时在餐厅内的累计时间超过 $x$，$x > 0$，则此人也感染传染病（不管感染的顾客人数和身份是否改变，该时间点算且只被算一次）。有 $q$ 个询问，每个询问给定刚开始携带传染病的人 $p$，及参数 $x$ 的值。$n,q$ 的上界为 $2e6$。

### 思路

一定要注意到的两个结论。

1. 我们将“餐厅内有感染者的时间点”称为“感染时间点”，对于任何一组询问，所有“感染时间点”一定构成一段连续的时间段。

::::info[证明]
由于最开始只有顾客 $p$ 感染传染病，且此顾客 $p$ 在餐厅内的时间点位一段连续的时间段（即即使该顾客不感染其它任何一个人也满足结论）。对于其他的的顾客，他被感染的必要条件是他与另一位感染者在餐厅内的时间点有交，又因为该顾客停留在餐厅内的时间点是一段连续的区间，他与之前的感染时间点构成集合也一定是连续的（两段有交的区间合并后一定是一段新的区间）。
::::

根据上面这个结论，我们可以推导出当顾客 $i,j$ 满足 $l_i < l_j$ 且最终 $i,j$ 都被感染，则 $j$ 被感染的时间点一定不早于 $i$ 被感染的时间点。

如果我们将 $1 \sim n$ 以 $l$ 为第一关键字，$r$ 为第二关键字升序排序，由该结论可知对于所有**可能被感染**的 $i$ 且满足 $l_i > l_p$，所有的 $i$ 一定构成一个连续段（在最终的“感染时间点”构成的时间段确定时，$l_j + x$ 必须小于该时间段的右端点，显然满足条件的 $i$ 是连续的。至于为什么是**可能被感染**，对于顾客 $i$，如果 $r_i - l_i < x$，哪怕顾客 $i$ 完全被这段时间包含，依旧无法被感染）。

2. 先把 $1 \sim n$ 以 $l$ 为第一关键字，$r$ 为第二关键字升序排序（证明中默认排好了序），我们记 $r'_i = \max_{j = 1}^{i} r_j$（即前缀最大 $r$），并记下 $id_i$ 的值为任意一个 $j$ 满足 $r_j = r'_i$。对于顾客 $i$，且满足 $i \ne p,l_i \ge l_p$，他被感染的**充分必要**条件是 $id_i$ 被感染，同时满足 $r_i - l_i \ge x$ 和 $r_i' - l_i \ge x$。

::::info[证明]
#### 充分性

显然，满足两个条件时 $i$ 一定被 $id_i$ 感染。

#### 必要性

考虑分类讨论：如果第一个条件不满足，那么这个位置不会被感染；如果第一个条件满足，且 $l_{id_i} \le l_i,r_i \ge r_{id_i}$ 时，根据结论 1，我们证明了“感染时间点”是一段连续的时间段，$id_i$ 在餐厅内的时间段完全包含 $i$ 在餐厅内的时间段，那么 $i$ 如果被感染 $j$ 也一定被感染（$i$ 包含的时间段 $j$ 一定也包含），且根据第一个结论 1 的推导，$i$ 被感染的时间点一定不早于 $id_i$ 感染的时间点；剩下的情况，如果不满足第二个条件，我们找到最小的 $i$ 使得它不满足条件，在这之前，我们已经把“感染时间段”扩到了最大，且右端点已经确定，根据结论 1 的第二个推导，如果 $i$ 无法被感染，则对于顾客 $k$（$k > i$） 更不可能被感染。也就是说，在遇到第一个不满足以上条件的位置时，前面的顾客都是感染满了的，而 $i$ 以及 $i$ 后面的顾客一定无法感染到。
::::

将 $1 \sim n$ 以 $l$ 为第一关键字，$r$ 为第二关键字升序排序。我们先单独统计 $i < p$（此时的 $i,p$ 都是排序后的新编号） 且 $i$ 被感染的数量，由于这种情况下 $l_p$ 是“感染时间段”的左端点 ，因此充要条件是 $l_p + x \le r_i$，这是一个经典二维数点问题，将查询离线下来并按感染者的新编号排序（即排序后的新 $p$），使用离散化 + 线段树可以轻松解决，注意在此之前要判断 $r_p - l_p$ 是否大于等于 $x$。

接着处理 $i > p$ 的情况，正着扫一遍求出每个 $i$ 的 $r'_i$，此时也需先判断 $r_p - l_p$ 是否大于等于 $x$，思考以上两个结论的作用，我们再将查询按照 $x$ 的值升序排序，使用线段树来计算贡献，这时我们可以使用小根堆来处理 $r_i - l_i < x$ 的情况，并将所有 $i$ 的贡献由 $1$ 改为 $0$。接着考虑如何找到第一个 $r_i' - l_i < x$ 且 $i> p$ 的 $i$，再开一个小根堆，把当前所有满足 $r_i' - l_i < x$ 的 $i$ 存到 set 里，每次查询 upper_pound 一下就好了，注意一开始 set 里要存入 $n + 1$，也就是有可能后面的所有位置能被感染到，最后使用线段树区查计算贡献即可。

总时间复杂度 $O((n + q) \log n)$，实现细节见代码。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,q,now=0,cnt=0,wz=0,sz[400005],zs[100005],t1[800005],t2[1600005];
set<int> st;
map<int,int> mp;
priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > > q1,q2;
struct node
{
	int l,r,id,us,now;
}s[100005];
struct nide
{
	int u,x,id,ans;
}ans[100005];
bool cmp(node x,node y)
{
	if(x.l==y.l)
	{
		return x.r<y.r;
	}
	return x.l<y.l;
}
bool cmp1(nide x,nide y)
{
	return x.u<y.u;
}
bool cmp2(nide x,nide y)
{
	return x.x<y.x;
}
bool cmp3(nide x,nide y)
{
	return x.id<y.id;
}
void push_up(int *t,int x)
{
	t[x]=t[x*2]+t[x*2+1];
	return;
}
void build1(int x,int l,int r)
{
	if(l==r)
	{
		t1[x]=1;
		return;
	}
	int mid=(l+r)/2;
	build1(x*2,l,mid);
	build1(x*2+1,mid+1,r);
	push_up(t1,x);
	return;
}
void build2(int x,int l,int r)
{
	if(l==r)
	{
		t2[x]=0;
		return;
	}
	int mid=(l+r)/2;
	build2(x*2,l,mid);
	build2(x*2+1,mid+1,r);
	push_up(t2,x);
	return;
}
void become(int *t,int x,int l,int r,int wz,int k)
{
	if(l==r)
	{
		t[x]+=k;
		return;
	}
	int mid=(l+r)/2;
	if(wz<=mid)
	{
		become(t,x*2,l,mid,wz,k);
	}
	else
	{
		become(t,x*2+1,mid+1,r,wz,k);
	}
	push_up(t,x);
	return;
}
int ask(int *t,int x,int l,int r,int nl,int nr)
{
	if(nl<=l&&r<=nr)
	{
		return t[x];
	}
	else if(l>nr||r<nl)
	{
		return 0;
	}
	int mid=(l+r)/2;
	return ask(t,x*2,l,mid,nl,nr)+ask(t,x*2+1,mid+1,r,nl,nr);
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		cin>>s[i].l>>s[i].r;
		cnt++;
		sz[cnt]=s[i].l;
		cnt++;
		sz[cnt]=s[i].r;
		s[i].id=i;
	}
	sort(s+1,s+n+1,cmp);
	for(int i=1;i<=n;i++)
	{
		zs[s[i].id]=i;
		s[i].id=i;
	}
	cin>>q;
	for(int i=1;i<=q;i++)
	{
		int u,x;
		cin>>u>>x;
		ans[i].u=zs[u];
		ans[i].x=x;
		ans[i].id=i;
		ans[i].ans=1;
		cnt++;
		sz[cnt]=s[ans[i].u].l+x;
	}
	sort(sz+1,sz+cnt+1);
	sz[0]=-1;
	for(int i=1;i<=cnt;i++)
	{
		if(sz[i]!=sz[i-1])
		{
			wz++;
			mp[sz[i]]=wz;
		}
	}
	build2(1,1,wz);
	sort(ans+1,ans+q+1,cmp1);
	int nd=0;
	for(int i=1;i<=q;i++)
	{
		int u=ans[i].u,p=s[ans[i].u].l,x=ans[i].x;
		if(s[u].r-s[u].l<x)
		{
			continue;
		}
		while(nd<u)
		{
			become(t2,1,1,wz,mp[s[nd].r],1);
			nd++;
		}
		ans[i].ans+=ask(t2,1,1,wz,mp[s[u].l+ans[i].x],wz);
	}
	int now=0;
	for(int i=1;i<=n;i++)
	{
		s[i].now=now;
		s[i].us=max(0ll,now-s[i].l);
		now=max(now,s[i].r);
	}
	for(int i=1;i<=n;i++)
	{
		q1.push({s[i].r-s[i].l,i});
		q2.push({s[i].us,i});
	}
	st.insert(n+1);
	sort(ans+1,ans+q+1,cmp2);
	build1(1,1,n);
	for(int i=1;i<=q;i++)
	{
		int u=ans[i].u,x=ans[i].x;
		if(ans[i].ans==1&&s[u].r!=s[u+1].now)
		{
			continue;
		}
		while(!q1.empty())
		{
			pair<int,int> u=q1.top();
			if(u.first<x)
			{
				become(t1,1,1,n,u.second,-1);
				q1.pop();
			}
			else
			{
				break;
			}
		}
		while(!q2.empty())
		{
			pair<int,int> u=q2.top();
			if(u.first<x)
			{
				st.insert(u.second);
				q2.pop();
			}
			else
			{
				break;
			}
		}
		auto o=st.upper_bound(u);
		int g=*o;
		ans[i].ans+=ask(t1,1,1,n,u+1,g-1);
	}
	sort(ans+1,ans+q+1,cmp3);
	for(int i=1;i<=q;i++)
	{
		cout<<ans[i].ans<<'\n';
	}
	return 0;
}
```
