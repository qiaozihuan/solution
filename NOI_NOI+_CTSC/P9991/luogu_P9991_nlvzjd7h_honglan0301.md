## 题目分析

一个合法的子区间 $[l',r']$ 必然不包含至少一种存在于 $[l,r]$ 中的元素，那么为了让其长度尽可能长，我们发现一个极长子区间必然满足 $(l=l'\bigvee r=r'\bigvee a_{l'-1}=a_{r'+1})\bigwedge (\sum\limits_{l\leq i\leq r}[a_i=a_{l'-1}]=0)$，即要么是在某种数于 $[l,r]$ 中第一次出现之前，要么是在某种数于 $[l,r]$ 中最后一次出现之后，要么是某种数两次出现之间。

于是发现这三种情况都可以扫描线处理，具体讨论如下。

1. 形如 $[l,r']$ 的区间。这要求 $a_{r'+1}\notin \{a_l,\dots , a_{r'}\}$，于是按照左端点排序后维护每种数最靠前的出现位置，然后最优方案就是找 $r+1$ 在其中的前驱，可以用 `set` 或树状数组倍增解决。

2. 形如 $[l',r]$ 的区间。把第一种情况反过来即可。

3. 形如 $[l',r']$ 的区间。这要求 $(a_{l'-1}=a_{r'+1})\bigwedge (a_{l'-1}\notin \{a_{l'},\dots,a_{r'}\})$。于是记 $nxt_i$ 表示 $\min \{j|\ j>i,a_j=a_i\}$，则每个 $[i,nxt_i-1]$ 会有 $nxt_i-i-1$ 的贡献，我们把贡献放到右端点，然后扫描线即可，可以用线段树进行单点修、区间询问最大值。

总时间复杂度 $O(n\log n)$，略有些卡常，代码如下。

## 代码

```cpp
/*
  author: honglan0301
  Sexy_goodier _ xiaoqing
 */
#include <iostream>
#include <cstring>
#include <algorithm>
#include <cstdio>
#include <vector>
using namespace std;
// 要加快读快写板子，此处省略。
#define mp make_pair
#define pb push_back
#define fi first
#define se second
#define mod 998244353

int n,m,a[2000005],u[2000005],v[2000005],ans[2000005];
int frm[2000005],nr[2000005];
vector <pair<int,int>> qu[2000005];

struct tree{int nmx;} tree[8000005];

#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define n(x) tree[x].nmx
#define md(x,y) ((x+y)>>1)
#define push_up(x) n(x)=max(n(ls(x)),n(rs(x)))

void cz(int l,int r,int x,int k,int p)
{
	if(l==r) return n(p)=k,void(); int mid=md(l,r);
	if(mid>=x) cz(l,mid,x,k,ls(p)); else cz(mid+1,r,x,k,rs(p)); push_up(p);
}
int ask(int l,int r,int x,int y,int p)
{
	if(l>=x&&r<=y) return n(p); int mid=md(l,r),na=0;
	if(mid>=x) na=max(na,ask(l,mid,x,y,ls(p))); if(mid<y) na=max(na,ask(mid+1,r,x,y,rs(p))); return na;
}

int tr[5000005];
#define lowbit(x) (x&(-x))
void add(int x,int k) {for(int i=x;i<=3000000;i+=lowbit(i)) tr[i]+=k;}
int askn(int x) {int ns=0,nr=0; for(int i=20;i>=0;i--) if(ns+tr[nr+(1<<i)]<=x) ns+=tr[nr+(1<<i)],nr+=(1<<i); return nr;}
int asks(int x) {int na=0; for(int i=x;i>0;i-=lowbit(i)) na+=tr[i]; return na;}
#define askq(x) askn(asks(x-1)-1)+1
#define askh(x) askn(asks(x))+1

signed main()
{
	cin>>n>>m; for(int i=1;i<=n;i++) cin>>a[i];
	memset(nr,0,sizeof(nr)); for(int i=1;i<=n;i++) frm[i]=nr[a[i]],nr[a[i]]=i;
	for(int i=1;i<=m;i++) cin>>u[i]>>v[i],qu[v[i]].pb(mp(u[i],i));
	memset(nr,0,sizeof(nr));
	for(int i=1;i<=n;i++)
	{
		if(nr[a[i]]) add(nr[a[i]],-1); add(nr[a[i]]=i,1);
		if(frm[i]) cz(1,n,frm[i],i-frm[i]-1,1);
		for(auto j:qu[i])
		{
			int fr=askh(j.fi-1); ans[j.se]=max(ans[j.se],i-fr);
			ans[j.se]=max(ans[j.se],ask(1,n,j.fi,n,1));
		}
	}
	memset(nr,0,sizeof(nr)); memset(tr,0,sizeof(tr));
	for(int i=1;i<=n;i++) qu[i].clear();
	for(int i=1;i<=m;i++) qu[u[i]].pb(mp(v[i],i));
	for(int i=n;i>=1;i--)
	{
		if(nr[a[i]]) add(nr[a[i]],-1); add(nr[a[i]]=i,1);
		for(auto j:qu[i])
		{
			int nx=askq(j.fi+1); ans[j.se]=max(ans[j.se],nx-i);
			//cout<<j.se<<" "<<i<<" "<<j.fi<<" "<<asks(j.fi-1)<<" "<<nx<<endl;
		}
	}
	for(int i=1;i<=m;i++) cout<<ans[i]<<endl;
}
```
