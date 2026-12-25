做法来自 @goodier，让我们一起膜拜他。

## 题目分析

1. 判定合法区间：

	经过猜测后给出结论：记 $a_{pos}=\max_{i=l}^r a_i$，则序列 $a[1\dotsm n]$ 合法当且仅当 ① $a_{pos}=\text{or}_{i=1}^r a_i$ 且 ② $a_{pos}\in \{\text{or}_{i=1}^{pos-1}a_i,\text{or}_{i=pos+1}^n a_i\}$。证明如下：
    
    必要性①：易知单次操作不改变全局 $\text{or}$，于是最后必然每个数都与其相等，这要求 $a_{pos}=\text{or}_{i=1}^r a_i$。
    
    必要性②：考虑反证（对于不满足第二个性质的序列，我们尝试证明无论如何操作，其都不会满足该性质）。假如 $a_{pos}\not=\text{or}_{i=1}^{pos-1}a_i$ 且 $a_{pos}\not=\text{or}_{i=pos+1}^n a_i$，则操作区间 $[a,b],[c,d]$ 要么均包含 $pos$，要么均不包含 $pos$。后者显然不能使序列具有第二个性质，而前者会将原有的 $a_{pos}$ 覆盖成其它数，对于新的 $a'_{pos'}=a_{pos}$，可知 $\text{or}_{i=1}^{pos'-1}a'_i\leq \text{or}_{i=1}^{pos-1}a_i$ 且 $\text{or}_{i=pos'+1}^{n}a'_i\leq \text{or}_{i=pos+1}^{n}a_i$，同样不改变性质——故性质 ② 也是序列合法的必要条件。
    
    充分性：显然可以用 $a_{pos}$ 逐渐覆盖整个序列，构造操作序列不难，故略过。
    
2. 找出所有合法区间：

	首先考虑平凡解，即所有长为 $1$ 的区间均合法。
    
   对于长度 $>1$ 的区间，我们考虑枚举区间最大值（区间或）。对于每个 $i\in [1,n]$，其既要作为最大值，又要作为区间或，故尝试二分边界。
   
   我们可以二分求出 $la_i$ 表示满足 $\text{or}_{p=j}^{i}\leq a_i$ 的最小数 $j$，$ra_i$ 表示满足 $\text{or}_{p=j}^{i-1}\geq a_i$ 的最大数 $j$，$rb_i$ 表示满足 $\text{or}_{p=i}^{j}\leq a_i$ 的最大数 $j$，$lb_i$ 表示满足 $\text{or}_{p=i+1}^{j}\geq a_i$ 的最小数 $j$。
   
   此时容易发现，一个区间 $[l,r]$ 合法当且仅当 $la_i\leq l\leq r\leq rb_i$（性质①）且 $la_i\leq l\leq ra_i\wedge lb_i\leq r\leq rb_i$ （性质②）。将后者的限制拆开即可得到简洁的表达方式：区间 $[l,r]$ 合法当且仅当 $la_i\leq l\leq ra_i\leq i\leq r\leq rb_i$ 或 $la_i\leq l\leq i\leq lb_i\leq r\leq rb_i$。
   
3. 处理询问：

	由第二部分的说明可知，我们只需处理如下问题：
    
   “共有 $2n$ 个条件，每个条件形如‘左端点在 $[l_{1i},r_{1i}]$，且右端点在 $[l_{2i},r_{2i}]$ 的区间合法’，多次询问 $[l,r]$ 的子区间内最长合法序列的长度”。
   
   这种询问考虑离线下来对 $l_{1i},l,r_{1i}$ 以及 $l_{2i},r,r_{2i}$ 的位置关系分讨，共有以下四种情况：
   
   (1) $l_{1i}\leq l\leq r_{1i}$ 且 $l_{2i}\leq r\leq r_{2i}$。
   
   此情况答案为询问区间长度，故只需对每次询问求存在性。按照左端点从小到大排序作扫描线，碰到 $l_{1i}$ 时令 $[l_{2i},r_{2i}]$ 区间加一，碰到 $r_{1i}+1$ 时令 $[l_{2i},r_{2i}]$ 区间减一，碰到询问时对 $r$ 单点查，若不为 $0$ 则更新答案为询问区间长度即可。
   
   需要用到：区间加 单点查 线段树。
   
   (2) $l\leq l_{li}$ 且 $r_{2i}\leq r$。
   
   此情况答案为 $\max \{r_{2i}-l_{1i}+1\}$。同样考虑扫描线处理，对右端点从小到大排序，碰到 $r_{2i}$ 时令 $l_{1i}$ 处对 $r_{2i}-l_{1i}+1$ 取 $\max$，碰到询问时求出 $[l,r]$ 的区间 $\max$ 更新答案即可。
   
   需要用到 单点修 区间求 $\max$ 线段树。
   
   (3) $l_{1i}\leq l\leq r_{1i}$ 且 $r_{2i}\leq r$。
   
   此情况答案为 $\max \{r_{2i}\}-l+1$。继续扫描线，对左端点从小到大排序，碰到 $l_{1i}$ 时对 $r_{2i}$ 单点加一，碰到 $r_{1i}+1$ 时对 $r_{2i}$ 单点减一，碰到询问时求出区间 $[1,r]$ 内最靠右的非零位置 $opt$ 并用 $opt-l+1$ 更新答案即可。
   
   需要在支持 单点修 区间取 $\min$ 的线段树上二分。
   
   (4) $l\leq l_{1i}$ 且 $l_{2i}\leq r\leq r_{2i}$。
   
   与情况 (3) 类似，同样方法处理即可。
   
4. 最终结果：

	视 $n,q$ 同级，则以上每一步时间复杂度均为 $O(n\log n)$，注意常数应当能够通过本题。
    
## 代码

代码如下。为了方便调试，有些函数实际上很多余。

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
#include <cmath>
using namespace std;

namespace Fastio{/*快读板子*/}using namespace Fastio;
#define cin Fastio::cin
#define cout Fastio::cout
#define endl Fastio::endl

#define mp make_pair
#define pb push_back
#define fi first
#define se second
#define mod 998244353

int T,id,n,q,a[2000005],st[23][2000005],lg[2000005];
int l1[2000005],r1[2000005],l2[2000005],r2[2000005];
int la[4000005],ra[4000005],lb[4000005],rb[4000005],cntq;
int l[2000005],r[2000005],ans[2000005];

void init()
{
	for(int i=1;i<=n;i++) st[0][i]=a[i];
	for(int i=2;i<=n;i++) lg[i]=lg[i>>1]+1;
	for(int i=1;i<=lg[n];i++) for(int j=1;j+(1<<i)-1<=n;j++) st[i][j]=st[i-1][j]|st[i-1][j+(1<<i-1)];
}
int ask(int l,int r)
{
	if(l>r) return -1;
	int dd=lg[r-l+1]; return st[dd][l]|st[dd][r-(1<<dd)+1];
}

struct tree
{
	int num,tagadd;
}tree[8000005];

#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define n(x) tree[x].num
#define tg(x) tree[x].tagadd
#define md(x,y) ((x+y)>>1)
#define push_up1(x) n(x)=max(n(ls(x)),n(rs(x)))
#define push_up2(x) n(x)=max(n(ls(x)),n(rs(x)))
#define push_up3(x) n(x)=max(n(ls(x)),n(rs(x)))
#define push_up4(x) n(x)=max(n(ls(x)),n(rs(x)))
#define cz1(k,p) n(p)+=k,tg(p)+=k
#define push_down1(p) cz1(tg(p),ls(p)),cz1(tg(p),rs(p)),tg(p)=0

void build1(int l,int r,int p)
{
	tg(p)=0; if(l==r) return n(p)=0,void(); int mid=md(l,r);
	build1(l,mid,ls(p)); build1(mid+1,r,rs(p)); push_up1(p);
}
void cza(int l,int r,int x,int y,int k,int p)
{
	if(l>=x&&r<=y) return cz1(k,p),void(); int mid=md(l,r); push_down1(p);
	if(mid>=x) cza(l,mid,x,y,k,ls(p)); if(mid<y) cza(mid+1,r,x,y,k,rs(p)); push_up1(p);
}
int ask1(int l,int r,int x,int p)
{
	if(l==r) return n(p); int mid=md(l,r); push_down1(p);
	if(mid>=x) return ask1(l,mid,x,ls(p)); else return ask1(mid+1,r,x,rs(p));
}

void build2(int l,int r,int p)
{
	n(p)=0; if(l==r) return void(); int mid=md(l,r);
	build2(l,mid,ls(p)); build2(mid+1,r,rs(p)); push_up2(p);
}
void czmx(int l,int r,int x,int k,int p)
{
	if(l==r) return n(p)=max(n(p),k),void(); int mid=md(l,r);
	if(mid>=x) czmx(l,mid,x,k,ls(p)); else czmx(mid+1,r,x,k,rs(p)); push_up2(p);
}
int ask2(int l,int r,int x,int y,int p)
{
	if(l>=x&&r<=y) return n(p); int mid=md(l,r),na=0;
	if(mid>=x) na=max(na,ask2(l,mid,x,y,ls(p))); if(mid<y) na=max(na,ask2(mid+1,r,x,y,rs(p))); return na;
}

void build3(int l,int r,int p)
{
	if(l==r) return n(p)=0,void(); int mid=md(l,r);
	build3(l,mid,ls(p)); build3(mid+1,r,rs(p)); push_up3(p);
}
void czc(int l,int r,int x,int k,int p)
{
	if(l==r) return n(p)+=k,void(); int mid=md(l,r);
	if(mid>=x) czc(l,mid,x,k,ls(p)); else czc(mid+1,r,x,k,rs(p)); push_up3(p);
}
int askfc(int l,int r,int p)
{
    if(l==r) return l; int mid=md(l,r); return n(rs(p))?askfc(mid+1,r,rs(p)):askfc(l,mid,ls(p));
}
int askc(int l,int r,int x,int y,int p)
{
    if(!n(p)) return 0; if(l>=x&&r<=y) return askfc(l,r,p); int mid=md(l,r);
    int kk=askc(mid+1,r,x,y,rs(p)); return kk?kk:askc(l,mid,x,y,ls(p));
}

void build4(int l,int r,int p)
{
	if(l==r) return n(p)=0,void(); int mid=md(l,r);
	build4(l,mid,ls(p)); build4(mid+1,r,rs(p)); push_up4(p);
}
void czd(int l,int r,int x,int k,int p)
{
	if(l==r) return n(p)+=k,void(); int mid=md(l,r);
	if(mid>=x) czd(l,mid,x,k,ls(p)); else czd(mid+1,r,x,k,rs(p)); push_up4(p);
}
int askfd(int l,int r,int p)
{
    if(l==r) return l; int mid=md(l,r); return n(ls(p))?askfd(l,mid,ls(p)):askfd(mid+1,r,rs(p));
}
int askd(int l,int r,int x,int y,int p)
{
    if(!n(p)) return 0; if(l>=x&&r<=y) return askfd(l,r,p); int mid=md(l,r);
    int kk=askd(l,mid,x,y,ls(p)); return kk?kk:askd(mid+1,r,x,y,rs(p));
}

vector <pair<pair<int,int>,int>> cz[2000005],que[2000005];

void solve1()
{
	for(int i=1;i<=n;i++) cz[i].clear(),que[i].clear();
	for(int i=1;i<=cntq;i++) cz[la[i]].pb(mp(mp(lb[i],rb[i]),1)),cz[ra[i]+1].pb(mp(mp(lb[i],rb[i]),-1));
	for(int i=1;i<=q;i++) que[l[i]].pb(mp(mp(r[i],r[i]),i));
	build1(1,n,1);
	for(int i=1;i<=n;i++)
	{
		for(auto j:cz[i]) cza(1,n,j.fi.fi,j.fi.se,j.se,1);
		for(auto j:que[i]) if(ask1(1,n,j.fi.fi,1)) ans[j.se]=r[j.se]-l[j.se]+1;
	}
}
void solve3()
{
	build3(1,n,1);
	for(int i=1;i<=n;i++)
	{
		for(auto j:cz[i]) czc(1,n,j.fi.se,j.se,1);
		for(auto j:que[i])
        {
            if(ans[j.se]==r[j.se]-l[j.se]+1) continue;
            int kk=askc(1,n,1,j.fi.fi,1); ans[j.se]=max(ans[j.se],kk-l[j.se]+1);
        }
	}
}

void solve2()
{
	for(int i=1;i<=n;i++) cz[i].clear(),que[i].clear();
	for(int i=1;i<=cntq;i++) cz[rb[i]].pb(mp(mp(la[i],la[i]),rb[i]-la[i]+1));
	for(int i=1;i<=q;i++) if(ans[i]!=r[i]-l[i]+1) que[r[i]].pb(mp(mp(l[i],r[i]),i));
	build2(1,n,1);
	for(int i=1;i<=n;i++)
	{
		for(auto j:cz[i]) czmx(1,n,j.fi.fi,j.se,1);
		for(auto j:que[i]) ans[j.se]=max(ans[j.se],ask2(1,n,j.fi.fi,j.fi.se,1));
	}
}
void solve4()
{
	for(int i=1;i<=cntq;i++) cz[lb[i]-1].pb(mp(mp(la[i],la[i]),-1));
	build4(1,n,1);
	for(int i=n;i>=1;i--)
	{
		for(auto j:cz[i]) czd(1,n,j.fi.se,(j.se>0)?1:-1,1);
		for(auto j:que[i])
        {
            int kk=askd(1,n,j.fi.fi,n,1); if(kk) ans[j.se]=max(ans[j.se],r[j.se]-kk+1);
        }
	}
}

signed main()
{
	//freopen("binary4.in","r",stdin);
	//freopen("binary4.out","w",stdout);
	cin>>T>>id;
	while(T--)
	{
		cin>>n>>q; for(int i=1;i<=n;i++) cin>>a[i]; init(); cntq=0;
		for(int i=1;i<=n;i++)
		{
			int l=1,r=i-1; while(l<=r) {int mid=(l+r)>>1; if((ask(mid,i-1)|a[i])==a[i]) r=mid-1; else l=mid+1;} l1[i]=l;
			l=l1[i],r=i-1; while(l<=r) {int mid=(l+r)>>1; if(ask(mid,i-1)!=a[i]) r=mid-1; else l=mid+1;} r1[i]=r;
			l=i+1,r=n; while(l<=r) {int mid=(l+r)>>1; if((ask(i+1,mid)|a[i])==a[i]) l=mid+1; else r=mid-1;} r2[i]=r;
			l=i+1,r=r2[i]; while(l<=r) {int mid=(l+r)>>1; if(ask(i+1,mid)!=a[i]) l=mid+1; else r=mid-1;} l2[i]=l;
			if(l1[i]<=r1[i])
			{
				cntq++; la[cntq]=l1[i]; ra[cntq]=r1[i]; lb[cntq]=i; rb[cntq]=r2[i];
			}
			if(l2[i]<=r2[i])
			{
				cntq++; la[cntq]=l1[i]; ra[cntq]=i; lb[cntq]=l2[i]; rb[cntq]=r2[i];
			}
		}
		for(int i=1;i<=q;i++) cin>>l[i]>>r[i]; memset(ans,0,sizeof(ans));
		solve1();
		solve3();
		solve2();
		solve4();
		for(int i=1;i<=q;i++)
		{
			ans[i]=max(ans[i],1); cout<<ans[i]<<endl;
		}
	}
}
```
