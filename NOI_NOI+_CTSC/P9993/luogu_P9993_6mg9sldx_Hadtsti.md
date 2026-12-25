### 题意简述

给定长为 $n(1\le n\le 5\times 10^5)$ 的序列 $a_i$ 和 $q$ 次操作。操作分为两种：
- 区间加。
- 求对于 $i\in[l,r]$ 且 $a_i<x$，$a_i$ 的历史最大值。

### 题目分析

~~观察到时限 $40s$，考虑带 $log$ 的高复杂度做法~~

看到区间加和对于值域的限制，可以联想到教主的魔法那个题的分块；历史最大值则是线段树 3 中的方法，对区间维护最大值、历史最大值、区间加的 $tag$ 和下传标记前的最大标记 $mxtag$。本题就是把这两个东西拼起来：对 $a_i$ 分块后对每块排序，并维护每块排序后的前缀历史最大值和刚刚提及的两个 $tag$。整块加时直接更新 $tag$，散块则暴力改暴力重构；查询时在整块有序的序列中二分出合法的一段前缀，得到答案，散块直接暴力扫即可。具体实现细节见代码。总复杂度 $O(n\sqrt n\log n)$。

### 代码实现

```cpp
#include<bits/stdc++.h> 
using namespace std;
const long long ninf=0xcfcfcfcfcfcfcfcfll;
const int T=800; 
int n,q,op,l,r,ID[500010],R[810],L[810];
long long x,a[500010],mx[500010],tag[810],mxtag[810];
pair<long long,long long>vec[500010];
void pushdown(int x)
{
	for(int i=L[x];i<=R[x];i++)
		mx[i]=max(mx[i],a[i]+mxtag[x]),a[i]+=tag[x];
	tag[x]=mxtag[x]=0;	
}
void rebuild(int x)
{	
	for(int i=L[x];i<=R[x];i++) 
		vec[i]={a[i],mx[i]};
	sort(vec+L[x],vec+R[x]+1);
	for(int i=L[x]+1;i<=R[x];i++) 
		vec[i].second=max(vec[i].second,vec[i-1].second);
}
int main()
{
	scanf("%d%d",&n,&q);
	for(int i=1;i<=n;i++)
	{
		scanf("%lld",&a[i]);
		mx[i]=a[i];
		ID[i]=(i-1)/T+1;
		R[ID[i]]=i;	
	}
	for(int i=n;i>=1;i--)
		L[ID[i]]=i;
	for(int i=1;i<=ID[n];i++)
		rebuild(i);
	while(q--)
	{
		scanf("%d%d%d%lld",&op,&l,&r,&x);
		if(op==1)
		{
			int p=ID[l],q=ID[r];
			if(p==q)
			{
				pushdown(p);
				for(int i=l;i<=r;i++)
					a[i]+=x,mx[i]=max(mx[i],a[i]);
				rebuild(p);
			}
			else
			{
				for(int i=p+1;i<q;i++)
					tag[i]+=x,mxtag[i]=max(mxtag[i],tag[i]);
				pushdown(p);
				for(int i=l;i<=R[p];i++)
					a[i]+=x,mx[i]=max(mx[i],a[i]);
				rebuild(p);
				pushdown(q);
				for(int i=L[q];i<=r;i++)
					a[i]+=x,mx[i]=max(mx[i],a[i]);
				rebuild(q);
			}
		}
		else
		{
			int p=ID[l],q=ID[r];
			long long ans=ninf;
			if(p==q)
			{
				for(int i=l;i<=r;i++)
					if(a[i]+tag[p]<x)
						ans=max({ans,a[i]+mxtag[p],mx[i]});
				if(ans==ninf)
					printf("-inf\n");
				else
					printf("%lld\n",ans);
			}
			else
			{
				long long ans=ninf;
				for(int i=p+1;i<q;i++)
				{
					if(vec[L[i]].first>=x-tag[i])
						continue;
					int pos=(lower_bound(vec+L[i],vec+R[i]+1,make_pair(x-tag[i],ninf))-vec-1);
					ans=max({ans,vec[pos].first+mxtag[i],vec[pos].second});
				}
				for(int i=l;i<=R[p];i++)
					if(a[i]+tag[p]<x)
						ans=max({ans,a[i]+mxtag[p],mx[i]});
				for(int i=L[q];i<=r;i++)
					if(a[i]+tag[q]<x)
						ans=max({ans,a[i]+mxtag[q],mx[i]});
				if(ans==ninf)
					printf("-inf\n");
				else
					printf("%lld\n",ans);
			}
		}
	}
	return 0;
}
```
