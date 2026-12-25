怎么这么卡常。$50$ 发过了。

------------

对 $m$ 个区间分块，块长为 $O( \sqrt m)$。

对于散块，把相同的 $k$ 一起做，有 $O(n)$ 次单点加和 $O(q \sqrt m)$ 次区间求和，用 $O( \sqrt m ) - O(1)$ 的分块平衡，$O(n \sqrt m + q \sqrt m)$。

对于整块，被另一区间包含的一定不优，可以删去。把剩下的区间排成 $l,r$ 递增的形式。

记 $ans_i$ 为 $ \displaystyle \max_{j=1}^{c} \sum_{k=l_j}^{r_j} \left [a_k = i \right ]$，其中 $c$ 是区间数。

枚举最后一个计入贡献的点 $i$。找到最小的 $j$ 使 $r_j \ge i$，将 $ans_{a_i}$ 对 $ \displaystyle \sum_{k=l_j}^{r_j} \left [a_k = a_i \right ]$ 取 $ \max$ 即可。容易用双指针维护，$O(n \sqrt m)$。

------------

接下来是卡常环节，不想看的可以跳过。

散块部分是没有太大优化空间的，也不是瓶颈。

$ \displaystyle \sum_{k=l_j}^{r_j} \left [a_k = a_i \right ]$ 的维护一开始用了 vector，显然是很慢的，改成维护每个位置的 $nxt$ 也不够快。

因此把所有 $ \left (a_i,i \right )$ 排序，可以少开几个数组改成变量，且内存连续。$50 \rightarrow 55$。[Submission](https://www.luogu.com.cn/record/218826020)。

```cpp
	rep(i,1,bm)
	{
		int cnt=0;
		rep(j,bl[i],br[i])
			tmp[++cnt]=b[j];
		sort(tmp+1,tmp+1+cnt,[](pii X,pii Y) { return (X.fi!=Y.fi)? X.fi<Y.fi:X.se>Y.se; } );
		int cntt=0;
		rep(j,1,cnt)
			if(tmp[j].se>tmp[cntt].se)
				tmp[++cntt]=tmp[j];
		cnt=cntt,tmp[cnt+1]=mk(inf32,inf32); int pos=1,l=0;
		memset(cur,0,sizeof(cur));
		rep(j,1,n)
		{
			if(a[j].fi!=a[j-1].fi)
				pos=1,l=j;
			while(tmp[pos].se<a[j].se) ++pos;
			if(pos>cnt)
			{
				while(a[j].fi==a[j+1].fi) ++j;
				continue;
			}
			while(a[l].se<tmp[pos].fi) ++l;
			upd(cur[a[j].fi],j-l+1);
		}
		rep(j,1,q)
			if(c[j].rl<i&&i<c[j].rr)
				upd(c[j].ans,cur[c[j].k]);
	}
```

这时候发现 ```while(tmp[pos].se<a[j].se) ++pos;``` 一句很慢，改成预处理。

又发现 ```if(c[j].rl<i&&i<c[j].rr)``` 一句也很慢，改成 bitset 维护，$55 \rightarrow 95$。[Submission](https://www.luogu.com.cn/record/218848853)。

此时最慢点 1.05s 左右。

```bit[id1[pos1]]=!bit[id1[pos1]];``` 写抽象了，用 ```bit.flip(id1[pos1]);``` 代替，快了一点。调了几次块长过了。973ms。

------------

[完整代码](https://www.luogu.com.cn/record/218850500)。放一下整块部分，不一定可读。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define il inline
#define fi first
#define se second
#define mk make_pair
#define eb emplace_back
#define rep(i,l,r) for(int i=(l); i<=(r); ++i)
#define rep_(i,l,r) for(int i=(l); i>=(r); --i)
typedef pair<int,int> pii;
constexpr int inf32=0x3f3f3f3f,Inf32=0xc0c0c0c0;
template<typename T>il T Max(T x,T y) { return (x>y)? x:y; }
template<typename T>il T Min(T x,T y) { return (x<y)? x:y; }
constexpr int N=200064,B1=469,B2=448;
struct que { int l,r,k,id; }; que c[N];
pii ind[N]; int ans[N],Ans[N];
int bm,rev[N],bl[N],br[N]; bitset<N> bit; int id1[N],id2[N];
int n,m,q; pii b[N],a[N],tmp[N]; int cur[N],nxt[N],rgt[N];
il void upd(int &x,Int y) { if(x<y) x=y; }
il void Solve()
{
	cin>>n>>m>>q,bm=(m+B1-1)/B1;
	rep(i,1,bm)
	{
		bl[i]=(i-1)*B1+1,br[i]=Min(i*B1,m);
		rep(j,bl[i],br[i]) rev[j]=i;
	}
	rep(i,1,n)
		cin>>a[i].fi,a[i].se=i;
	sort(a+1,a+1+n);
	rep_(i,n,1)
		rgt[i]=(a[i].fi==a[i+1].fi)? rgt[i+1]:i;
	rep(i,1,m)
		cin>>b[i].fi>>b[i].se;
	rep(i,1,q)
		cin>>c[i].l>>c[i].r>>c[i].k,c[i].id=i;
	sort(c+1,c+1+q,[](que X,que Y) { return X.k!=Y.k? X.k<Y.k:(X.l!=Y.l? X.l<Y.l:X.r<Y.r); } );
	int qq=0;
	rep(i,1,q)
	{
		ind[i]=mk(rev[c[i].l],rev[c[i].r]);
		if(ind[i].se-ind[i].fi>1)
			id1[++qq]=i,id2[qq]=i;
	}
	sort(id1+1,id1+1+qq,[](int X,int Y) { return ind[X].fi!=ind[Y].fi? ind[X].fi<ind[Y].fi:X<Y; } );
	sort(id2+1,id2+1+qq,[](int X,int Y) { return ind[X].se!=ind[Y].se? ind[X].se<ind[Y].se:X<Y; } );
	ind[q+1]=mk(bm+2,bm+2),id1[qq+1]=id2[qq+1]=q+1;
	int pos1=1,pos2=1;
	rep(i,1,bm)
	{
		int cnt=0;
		rep(j,bl[i],br[i])
			tmp[++cnt]=b[j];
		sort(tmp+1,tmp+1+cnt,[](pii X,pii Y) { return X.fi!=Y.fi? X.fi<Y.fi:X.se>Y.se; } );
		int cntt=0;
		rep(j,1,cnt)
			if(tmp[j].se>tmp[cntt].se)
				tmp[++cntt]=tmp[j];
		cnt=cntt,tmp[cnt+1]=mk(n+1,n+1); int l=0;
		rep(j,1,cnt+1)
			rep(k,tmp[j-1].se+1,tmp[j].se)
				nxt[k]=j;
		memset(cur,0,n+1<<2);
		rep(j,1,n)
		{
			if(a[j].fi!=a[j-1].fi) l=j;
			int pos=nxt[a[j].se];
			if(pos>cnt)
				{ j=rgt[j]; continue; }
			while(a[l].se<tmp[pos].fi) ++l;
			upd(cur[a[j].fi],j-l+1);
		}
		while(ind[id1[pos1]].fi+1<=i)
			bit.flip(id1[pos1]),++pos1;
		while(ind[id2[pos2]].se<=i)
			bit.flip(id2[pos2]),++pos2;
		for(int j=bit._Find_first(); j<=q; j=bit._Find_next(j))
			upd(ans[j],cur[c[j].k]);
	}
}
```
