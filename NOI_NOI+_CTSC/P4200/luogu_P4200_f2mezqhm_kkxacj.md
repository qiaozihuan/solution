#### 前言

此题解写的为 `FHQ` 平衡树，并且默认读者已经能够完成模板题，对 `FHQ` 平衡树有一定的理解。

[P3369 【模板】普通平衡树](https://www.luogu.com.cn/problem/P3369)

[P3369 【模板】普通平衡树 FHQ 题解 ](https://www.luogu.com.cn/article/06dba236)

#### 思路

首先很显然的是先离散化所有输入给出的位置，这样**方便储存**。

其次根据题目，我们需要动态维护离散化后位置 $x$ 里的最大值和点的个数。每次移动等同于一次删点和加点，容易想到平衡树维护。

先考虑加点的情况，注意题面所说**计算士气值和团结值时不能算上自己**，所以在加入前就给加入的位置打上标记，分别是这个点的权值和这个位置的点的个数，注意**不算上自己**，自己的初始最大值就赋为位置里的点的最大权值，最大点个数就为这个位置的点的个数，为了方便查找第 $i$ 个点以方便之后的删除，我们直接**以下标建平衡树**。

至于标记下传，只要在**每次删除前，合并前都下传**，就不会遇到传输错误问题了。

对于删除，我们先对删除的这个点求最大士气值和团结值，然后删除掉，加入新的位置就行了。

移动结束后，将每个点删除然后求最大士气值和团结值，最后输出就行了。

**code**

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1 == p2 && (p2 = (p1 = buf1) + fread(buf1, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++)
char buf1[1 << 23], *p1 = buf1, *p2 = buf1, ubuf[1 << 23], *u = ubuf;
namespace IO
{
	template<typename T>
	void read(T &_x){_x=0;int _f=1;char ch=getchar();while(!isdigit(ch)) _f=(ch=='-'?-1:_f),ch=getchar();while(isdigit(ch)) _x=_x*10+(ch^48),ch=getchar();_x*=_f;}
	template<typename T,typename... Args>
	void read(T &_x,Args&...others){Read(_x);Read(others...);}
	const int BUF=20000000;char buf[BUF],to,stk[32];int plen;
	#define pc(x) buf[plen++]=x
	#define flush(); fwrite(buf,1,plen,stdout),plen=0;
	template<typename T>inline void print(T x){if(!x){pc(48);return;}if(x<0) x=-x,pc('-');for(;x;x/=10) stk[++to]=48+x%10;while(to) pc(stk[to--]);}
}
using namespace IO;
const int N = 6e5+10;
int n,t,z,x,y,f[N],a[N],v[N],root[N],ans[N],ans1[N],cnt,fl,fr,fz,o,o1,o2;
int sum[N],sum1[N];
map<pair<int,int>,int>mp;
struct w
{
	int w,x;
}c[N];
struct w1
{
	int siz,l,r,key,val;
	int ad,ad1;
	//ad为最大士气值标记，ad1为最大团结值标记
	int mx,mx1,mx2,mx3;//标记下传喵 
	//mx为最大士气值,mx1为最大团结值,mx3为点权,mx2为子树最大点权 
}b[N<<1];
inline int insert(int z,int x,int y){b[++cnt].siz = 1,b[cnt].key = rand(),b[cnt].mx3 = b[cnt].mx2 = c[z].w,b[cnt].val = z,b[cnt].mx = x,b[cnt].mx1 = y; return cnt;}
//新建一个点，附上一些初值 
inline void push_up(int p){b[p].siz = b[b[p].l].siz+b[b[p].r].siz+1; b[p].mx2 = max(b[p].mx3,max(b[b[p].l].mx2,b[b[p].r].mx2));}
inline void push(int p)//标记下传 
{
	b[b[p].l].mx = max(b[b[p].l].mx,b[p].ad),b[b[p].r].mx = max(b[b[p].r].mx,b[p].ad);
	b[b[p].l].mx1 = max(b[b[p].l].mx1,b[p].ad1),b[b[p].r].mx1 = max(b[b[p].r].mx1,b[p].ad1);
	b[b[p].l].ad = max(b[b[p].l].ad,b[p].ad),b[b[p].r].ad = max(b[b[p].r].ad,b[p].ad);
	b[b[p].l].ad1 = max(b[b[p].l].ad1,b[p].ad1),b[b[p].r].ad1 = max(b[b[p].r].ad1,b[p].ad1);
	b[p].ad = b[p].ad1 = 0;
}
void spilt(int p,int &l,int &r,int v)
{
	if(!p)
	{
		l = r = 0;
		return;
	}
	push(p); 
	if(b[p].val <= v)
	{
		l = p; spilt(b[p].r,b[p].r,r,v);
		push_up(l);
		return; 
	}
	else 
	{
		r = p; spilt(b[p].l,l,b[p].l,v);
		push_up(r);
		return; 
	}
}
int merge(int l,int r)//直接默认b[l].val <= b[r].val 
{
	if(!l || !r) return l+r;
	if(b[l].key <= b[r].key)
	{
		push(l); 
		b[l].r = merge(b[l].r,r);
		push_up(l);
		return l;
	} 
	else
	{
		push(r); 
		b[r].l = merge(l,b[r].l);
		push_up(r);
		return r;
	}
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	read(n); srand(time(0));
	for(int i = 1;i <= n;i++) 
	{
		read(c[i].w),read(x),read(y);
		if(!mp[make_pair(x,y)]) mp[make_pair(x,y)] = ++cnt;//离散化 
		c[i].x = mp[make_pair(x,y)]; o = b[root[c[i].x]].siz,o2 = b[root[c[i].x]].mx2;
		b[root[c[i].x]].mx = max(b[root[c[i].x]].mx,c[i].w),b[root[c[i].x]].mx1 = max(b[root[c[i].x]].mx1,o);
		b[root[c[i].x]].ad = max(b[root[c[i].x]].ad,c[i].w),b[root[c[i].x]].ad1 = max(b[root[c[i].x]].ad1,o);//打标记 
		spilt(root[c[i].x],fl,fr,i-1);//按下标建方便删除 
		root[c[i].x] = merge(merge(fl,insert(i,o2,o)),fr);
		//add
	}
	read(t);
	for(int i = 1;i <= t;i++) 
	{
		read(z),read(x),read(y);
		if(!mp[make_pair(x,y)]) mp[make_pair(x,y)] = ++cnt;
		spilt(root[c[z].x],fl,fr,z-1); spilt(fr,fr,fz,z);
		ans[z] = max(ans[z],b[fr].mx),ans1[z] = max(ans1[z],b[fr].mx1);
		root[c[z].x] = merge(fl,fz); 
		//del
		o1 = mp[make_pair(x,y)]; o = b[root[o1]].siz,o2 = b[root[o1]].mx2;
		b[root[o1]].mx = max(b[root[o1]].mx,c[z].w),b[root[o1]].mx1 = max(b[root[o1]].mx1,o);
		b[root[o1]].ad = max(b[root[o1]].ad,c[z].w),b[root[o1]].ad1 = max(b[root[o1]].ad1,o);
		spilt(root[o1],fl,fr,z-1);
		root[o1] = merge(merge(fl,insert(z,o2,o)),fr),c[z].x = o1;
		//add 
	}
	for(int i = 1;i <= n;i++)
	{
		spilt(root[c[i].x],fl,fr,i-1); spilt(fr,fr,fz,i); 
		ans[i] = max(ans[i],b[fr].mx),ans1[i] = max(ans1[i],b[fr].mx1);
		root[c[i].x] = merge(fl,fz); 
	}
	for(int i = 1;i <= n;i++) print(ans[i]*ans1[i]),pc('\n');
	flush();
	return 0;
}
```
