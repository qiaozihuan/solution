## Description
[原题链接](https://www.luogu.com.cn/problem/P11219)。

[更好的浏览体验](https://www.luogu.com.cn/article/2vxyzhjt)。

-----

## Solution

首先进行一个特判，如果询问的区间中含有大于 $w_1$ 的数字，那么 youyou 无论如何都无法将这个数染色，输出 ```tetris```。

随后我们默认当前询问的部分没有大于 $w_1$ 的单个数字。

**Hint 1：对于所有子区间，除非序列总长度小于 $c_2$，否则 yy 选择长度正好为 $c_2$ 的子区间是一定不劣的。**

显然，因为所有数均非负，所以对于任意一个长度小于 $c_2$，总和大于 $w_2$ 的子区间，都有一个长度为 $c_2$，总和大于等于它的子区间将其包含。

接着，我们来思考 youyou 获胜的条件。

以下称长度为 $c_2$，总和大于 $w_2$ 的子区间为“合法区间”。也即 yy 可以操作的区间。

**Hint 2：对于序列中不在任何一个“合法区间”内的数，一定不会对答案产生影响。**

对于这些数字，youyou 可以用任意多次回合将它们染红，且 yy 无法重新将它们染蓝。而由于回合数是可视作无限的，youyou 总有时间去将这些数字染色。

接下来我们分情况讨论。

性质 $1$：对于不存在任何一个“合法区间”的序列，youyou 显然必胜。

性质 $2$：存在“合法区间”，若 youyou 可以一次性染红所有未染红的合法区间，则 youyou 必胜。

性质 $3$：存在“合法区间”，若 youyou 不可以做到一次性染红所有未染红的合法区间，则 yy 必胜。

假如满足性质 $2$，显然，yy 没有办法防的住。

下面对性质 $3$ 进行证明。

**Hint 3：yy 的最优策略是：尽量在整个数列的边缘进行染色。**

这一点很好理解，作为防守方，yy 的目的是防止 youyou 将整个序列染成红色。设所有“合法区间”中位于最左边的左端点为 $l$，最右边的右端点为 $r$。

如果满足性质 $3$，只考虑位置 $l,r$。若 youyou 每次把哪个点染了，yy 就可以跟着染。进而回到上述讨论。此时 youyou 必须重新将所有“合法区间”染色。此时进入循环，那么 youyou 必败。

那么只要 youyou 无法一次染红 $l$ 和 $r$，即 $r-l+1>c_1$ 或 $sum(l,r)>w_1$ 时，yy 必胜。

瓶颈在于求出：在 $[x,y]$ 内，满足 $\sum^{l+c_2-1}_{i =l}a_i > w_2$ 的最小 $l$ 和满足 $\sum^{r}_{i =r-c_2+1}a_i > w_2$ 的最大 $r$。

如果暴力求值，时间复杂度 $O(qn)$，不可接受，预计得分 $40$ 。

注意到 $c_2$ 恒定，因为有修改，选择线段树进行维护。以长度为 $c_2$ 的所有区间作为线段树的一个叶子结点。考虑二分。$[x,mid]$ 中是否存在 $1$，与 $[mid,y]$ 是否存在 $1$ 满足单调性。时间复杂度 $O(q\log^2 n )$。预计得分 $40\sim 70$。

可以暴力更新所有修改时受影响的区间，时间复杂度 $O(qc_2)$。预计得分 $70$。

实现线段树上二分，可以做到 $O(q \log n)$，预计得分 $100$。

特别的，在求出 $l,r$ 后，用一个树状数组即可判断 $sum(l,r)>w_1$，而开头的特判也容易使用线段树实现，总时间复杂度 $O(q \log n)$。

## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

namespace fastio {
const int MAXBUF = 1 << 23;
char buf[MAXBUF], *p1 = buf, *p2 = buf;
char pbuf[MAXBUF], *pp = pbuf;
inline char getc() { return (p1 == p2) && (p2 = (p1 = buf) + fread(buf, 1, MAXBUF, stdin)), p1 == p2 ? EOF : *p1++; }
inline void putc(char c) { (pp == pbuf + MAXBUF) && (fwrite(pbuf, 1, MAXBUF, stdout), pp = pbuf), *pp++ = c; }
inline void print_final() { fwrite(pbuf, 1, pp - pbuf, stdout), pp = pbuf; }
} // namespace fastio
using fastio::getc; using fastio::putc; using fastio::print_final;
template <class _Tp>
inline _Tp& read(_Tp& x) {
  bool sign = 0;
  char ch = getc();
  for (; !isdigit(ch); ch = getc()) sign |= (ch == '-');
  for (x = 0; isdigit(ch); ch = getc()) x = x * 10 + (ch ^ 48);
  return sign ? (x = -x) : x;
}
template <class _Tp>
inline void write(_Tp x) {
  if (x > 9) write(x / 10);
  putc((x % 10) ^ 48);
}

int maxx[1200005];
int tr[300005];
int tag[1200005];
int reg[1200005];
int a[300005];

int n,q,c1,c2,w1,w2;

int lowbit(int t)
{
	return t&(-t);
}

void upd(int t,int x)
{
	while(t<=n)
	{
		tr[t]+=x;
		t+=lowbit(t);
	}
}

int ad(int t)
{
	int ans=0;
	while(t)
	{
		ans+=tr[t];
		t-=lowbit(t);
	}
	return ans;
}

void down(int p,int l,int r)
{
	if(tag[p]==0||l==r) return;
	maxx[p*2]+=tag[p];
	maxx[p*2+1]+=tag[p];
	tag[p*2]+=tag[p];
	tag[p*2+1]+=tag[p];
	tag[p]=0;
}

void update(int p,int l,int r,int nl,int nr,int u)
{
	if(nl<=l&&nr>=r)
	{
		maxx[p]+=u;
		tag[p]+=u;
		return;
	}
	down(p,l,r);
	int mid=(l+r)/2;
	if(mid>=nl) update(p*2,l,mid,nl,nr,u);
	if(mid+1<=nr) update(p*2+1,mid+1,r,nl,nr,u);
	maxx[p]=max(maxx[p*2],maxx[p*2+1]);
}

int query(int p,int l,int r,int nl,int nr)
{
	if(nl>nr) return 0;
	if(nl<=l&&nr>=r) return maxx[p];
	if(nl>r||nr<l) return 0;
	down(p,l,r);
	int mid=(l+r)/2;
	int u=0;
	if(mid>=nl) u=max(u,query(p*2,l,mid,nl,nr));
	if(mid+1<=nr) u=max(u,query(p*2+1,mid+1,r,nl,nr));
	return u;
}

void update2(int p,int l,int r,int d,int x)
{
	if(l==r)
	{
		reg[p]+=x;
		return;
	}
	int mid=(l+r)/2;
	if(d<=mid) update2(p*2,l,mid,d,x);
	else update2(p*2+1,mid+1,r,d,x);
	reg[p]=max(reg[p*2],reg[p*2+1]);
}

int query2(int p,int l,int r,int nl,int nr)
{
	if(nl<=l&&nr>=r) return reg[p];
	int mid=(l+r)/2;
	int v=0;
	if(mid>=nl) v=max(v,query2(p*2,l,mid,nl,nr));
	if(mid+1<=nr) v=max(v,query2(p*2+1,mid+1,r,nl,nr));
	return v;
}

int searchl(int p,int l,int r,int nl,int nr,int k)
{
	if(r<nl||l>nr) return 0;
    if(maxx[p]<=k) return 0;
    if(l==r) return l;
    int mid=(l+r)/2;
    down(p,l,r);
    if(nl<=l&&nr>=r)
    {
    	if(maxx[p*2]>k) return searchl(p*2,l,mid,nl,nr,k);
    	else return searchl(p*2+1,mid+1,r,nl,nr,k);
    }
    int ans=0;
    if(maxx[p*2]>k&&mid>=nl) ans=searchl(p*2,l,mid,nl,nr,k);
    if(ans) return ans;
    if(maxx[p*2+1]>k&&mid+1<=nr) return searchl(p*2+1,mid+1,r,nl,nr,k);
    else return 0;
}

int searchr(int p,int l,int r,int nl,int nr,int k)
{
	
	if(l>nr||r<nl) return 0;
    if(maxx[p]<=k) return 0;
    if(l==r) return l;
    int mid=(l+r)/2;
    down(p,l,r);
    if(nl<=l&&nr>=r)
    {
    	if(maxx[p*2+1]>k) return searchr(p*2+1,mid+1,r,nl,nr,k);
    	else return searchr(p*2,l,mid,nl,nr,k);
    }
    int ans=0;
    if(maxx[p*2+1]>k&&mid+1<=nr) ans=searchr(p*2+1,mid+1,r,nl,nr,k);
    if(ans) return ans;
    if(maxx[p*2]>k&&mid>=nl) return searchr(p*2,l,mid,nl,nr,k);
    else return 0;
}

void work(int ld,int rd)
{
	int f=query(1,1,n,ld+c2-1,rd);
	int uop=query2(1,1,n,ld,rd);
	if(uop>w1)
	{
		printf("tetris\n");
		return;
	}
	if(rd-ld+1<=c2)
	{
		f=ad(rd)-ad(ld-1);
	}
	if(w1<=w2)
	{
		if(f>w2) printf("tetris\n");
		else printf("cont\n");
		return;
	}
	if(f>w1)
	{
		printf("tetris\n");
		return;
	}
	if(f<=w2)
	{
		printf("cont\n");
		return;
	}
	if(rd-ld+1<=c2)
	{
		if(rd-ld+1<=c1)
		{
			printf("cont\n");
			return;
		}
		else
		{
			printf("tetris\n");
			return;
		}
	}
	if(c1<c2)
	{
		printf("tetris\n");
		return;
	}
	int l=ld+c2-1,r=rd;
	int ans1=searchl(1,1,n,l,r,w2);
	int ans2=searchr(1,1,n,l,r,w2);
	ans1-=c2-1;
	if(ans2-ans1+1>c1||ad(ans2)-ad(ans1-1)>w1) printf("tetris\n");
	else printf("cont\n");
}

signed main()
{
    read(n);
    read(q);
    read(c1);
    read(c2);
    read(w1);
    read(w2);
    for(int i=1;i<=n;i++)
    {
    	read(a[i]);
    	upd(i,a[i]);
    	update2(1,1,n,i,a[i]);
    }
    int cnt=0;
    for(int i=1;i<=n;i++)
    {
    	cnt+=a[i];
    	if(i>=c2)
    	{
    		cnt-=a[i-c2];
    		update(1,1,n,i,i,cnt);
    	}
    }
    for(int i=1;i<=q;i++)
    {
    	int opt,x,y;
    	read(opt);
    	read(x);
    	read(y);
    	if(opt==1)
    	{
    		a[x]+=y;
    		upd(x,y);
    		update(1,1,n,x,min(x+c2-1,n),y);
    		update2(1,1,n,x,y);
    	}
    	else work(x,y);
    }
}
```
