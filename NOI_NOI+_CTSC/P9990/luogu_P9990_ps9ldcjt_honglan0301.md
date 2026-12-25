## 题目分析

记出现过的数的个数是奇数的区间权值 $val_{l,r}$ 为 $1$，是偶数的区间 $val_{l,r}$ 为 $0$，则题意变为求 $\sum\limits_{l\leq i\leq j\leq r} val_{i,j}$。

我们首先考虑当左端点确定时，$[l_0,r]\ (r\geq l_0)$ 的权值该怎么算，容易发现这可以从右往左扫描线，记 $nxt_i$ 表示 $\min\{j|\ j>i,a_j=a_i\}$，则 $val_{l_0,r}=val_{l_0+1,r}\bigoplus[r<nxt_i]$，于是可以用线段树维护 $val$ 构成的 $01$ 序列，只需支持区间反转和区间求和即可。

那么再考虑原题中左右端点都在一段区间内的情况，这等价于我们要对每个 $l_0 \in [l,r]$ 求出其对应线段树版本的 $[l_0,r]$ 区间和，即区间历史版本和，这是经典问题，我们多加两个 $tag$ 即可解决。时间复杂度 $O((n+m)\log n)$，可以通过本题。

## 代码

具体实现如下。

```cpp
/*
  author: honglan0301
  Sexy_goodier _ xiaoqing
 */
#include <iostream>
#include <cstring>
#include <algorithm>
#include <vector>
using namespace std;
#define mp make_pair
#define pb push_back
#define fi first
#define se second
#define int long long
#define mod 998244353

int n,a[1000005],nr[1000005],nxt[1000005],m,u,v,ans[1000005];
vector <pair<int,int>> qu[1000005];

struct tree
{
	int len,sum,fsum,tagyh,tagf0,tagf1;
}tree[4000005];

#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define ln(x) tree[x].len
#define n(x) tree[x].sum
#define s(x) tree[x].fsum
#define tagy(x) tree[x].tagyh
#define tagf0(x) tree[x].tagf0
#define tagf1(x) tree[x].tagf1
#define md(x,y) ((x+y)>>1)
#define push_up(x) ln(x)=ln(ls(x))+ln(rs(x)),n(x)=n(ls(x))+n(rs(x)),s(x)=s(ls(x))+s(rs(x))

void czf(int k0,int k1,int p) {s(p)+=k0*n(p)+k1*(ln(p)-n(p)); tagf0(p)+=k0; tagf1(p)+=k1;}
void czy(int p) {n(p)=ln(p)-n(p); tagy(p)^=1; swap(tagf0(p),tagf1(p));}
void push_down(int p)
{
	if(tagy(p)) czy(ls(p)),czy(rs(p)),tagy(p)=0;
	czf(tagf0(p),tagf1(p),ls(p)); czf(tagf0(p),tagf1(p),rs(p)); tagf0(p)=tagf1(p)=0;
}
void build(int l,int r,int p)
{
	if(l==r) return ln(p)=1,void(); int mid=md(l,r);
	build(l,mid,ls(p)); build(mid+1,r,rs(p)); push_up(p);
}
void czy(int l,int r,int x,int y,int p)
{
	if(l>=x&&r<=y) return czy(p),void(); int mid=md(l,r); push_down(p);
	if(mid>=x) czy(l,mid,x,y,ls(p)); if(mid<y) czy(mid+1,r,x,y,rs(p)); push_up(p);
}
int ask(int l,int r,int x,int y,int p)
{
	if(l>=x&&r<=y) return s(p); int mid=md(l,r),na=0; push_down(p);
	if(mid>=x) na+=ask(l,mid,x,y,ls(p)); if(mid<y) na+=ask(mid+1,r,x,y,rs(p)); return na;
}

signed main()
{
	cin>>n; for(int i=1;i<=n;i++) cin>>a[i],nr[i]=n+1;
	for(int i=n;i>=1;i--) nxt[i]=nr[a[i]],nr[a[i]]=i;
	cin>>m; for(int i=1;i<=m;i++) cin>>u>>v,qu[u].pb(mp(v,i)); build(1,n,1);
	for(int i=n;i>=1;i--)
	{
		czy(1,n,i,nxt[i]-1,1); czf(1,0,1);
		for(auto j:qu[i]) ans[j.se]=ask(1,n,i,j.fi,1);
	}
	for(int i=1;i<=m;i++) cout<<ans[i]<<endl;
}
```
