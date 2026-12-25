#### 思路

首先发现只有存在 $x,w-x$ 都在 $l$ 到 $r$ 里有才行。

发现每次修改只会改变一个数。

考虑对于每个数 $a_i$ 求出一个 $j$ 使得 $i \le j,a_j=w-a_i$，且 $j-i$ 最小。

可以用平衡树维护值为 $i$ 的数的所有位置，这样就可以支持删除，加入和查询了。

不过我们不能对于每个数都去求，不然修改后可能会更改很多东西。

所以对于每个数，如果 $i$ 到 $j$ 之间还存在 $z$ 使得 $a_i=a_z$，那么在这里就可以不算贡献，赋为 $n+1$ 即可。

显然这样做对答案没有影响。

对于修改，直接把**离它最近的前面一个值为 $w-a_i$ 的数** 和 **离它最近的前面一个值为 $w$ 的数** 更改贡献，给它自己更改贡献，把**离它最近的前面一个值为 $w-z$ 的数** 和 **离它最近的前面一个值为 $z$ 的数** 更改贡献即可。

然后线段树维护区间最小值，如果最小值 $ans \le r$ 那么就可行，否则不可行。

**code**
```cpp
#include<bits/stdc++.h>
#define mid ((c[p].l+c[p].r)>>1)
#define ls (p<<1)
#define rs ((p<<1)+1)
using namespace std;
namespace IO
{
	template<typename T>
	void read(T &_x){_x=0;int _f=1;char ch=getchar();while(!isdigit(ch)) _f=(ch=='-'?-1:_f),ch=getchar();while(isdigit(ch)) _x=_x*10+(ch^48),ch=getchar();_x*=_f;}
	template<typename T,typename... Args>
	void read(T &_x,Args&...others){Read(_x);Read(others...);}
	const int BUF=20000000;char buf[BUF],top,stk[32];int plen;
	#define pc(x) buf[plen++]=x
	#define flush(); fwrite(buf,1,plen,stdout),plen=0;
	template<typename T>inline void print(T x){if(!x){pc(48);return;}if(x<0) x=-x,pc('-');for(;x;x/=10) stk[++top]=48+x%10;while(top) pc(stk[top--]);}
}
using namespace IO;
const int N = 3e6+10;
int n,m,w,b[N],root[N],d[N],o,o1,l1,ans,cnt,x,y,z,op,mi;
struct w1
{
	int siz,v,key,l,r;
}a[N];
struct w2
{
	int l,r,mi;
}c[N];
inline void push_up(int x){a[x].siz = a[a[x].l].siz+a[a[x].r].siz+1;}
inline int add(int x)
{
	a[++cnt].siz = 1;
	a[cnt].v = x;
	a[cnt].key = rand();
	return cnt;
}
inline int merge(int l,int r)
{
	if(!l || !r) return l+r;
	if(a[l].key <= a[r].key)
	{
		a[l].r = merge(a[l].r,r);
		push_up(l);
		return l;
	}
	else
	{
		a[r].l = merge(l,a[r].l);
		push_up(r);
		return r;
	}
}
inline void spilt(int p,int x,int &l,int &r)
{
	if(!p) 
	{
		l = r = 0;
		return;
	}
	if(a[p].v <= x)
	{
		l = p;
		spilt(a[p].r,x,a[l].r,r);
	}
	else
	{
		r = p;
		spilt(a[p].l,x,l,a[r].l);
	}
	push_up(p);
	return;
}
inline int check(int x,int y)
{
	if(a[a[x].l].siz + 1 == y) return a[x].v;
	if(a[a[x].l].siz + 1 > y) return check(a[x].l,y);
	else return check(a[x].r,y-a[a[x].l].siz-1);
}
inline void build(int p,int l,int r)
{
	c[p].l = l,c[p].r = r;
	if(l == r)
	{
		int x,x1;
		spilt(root[w-b[l]],l,o,o1);
		x = check(o1,1);
		root[w-b[l]] = merge(o,o1);
		spilt(root[b[l]],l,o,o1);
		x1 = check(o1,1);
		root[b[l]] = merge(o,o1);
		if(x1 >= x) c[p].mi = x;
		else c[p].mi = 1e8;
	//	printf("最小值：%d，范围l=%d,r=%d\n",c[p].mi,c[p].l,c[p].r);
		return;
	}
	build(ls,l,mid),build(rs,mid+1,r);
	c[p].mi = min(c[ls].mi,c[rs].mi);
	//printf("最小值：%d，范围l=%d,r=%d\n",c[p].mi,c[p].l,c[p].r);
}
inline void change(int p,int l)
{
	if(c[p].l == c[p].r && c[p].l == l)
	{
		int x,x1;
		//printf("最小值：%d，范围l=%d,r=%d\n",c[p].mi,c[p].l,c[p].r);
		spilt(root[w-b[l]],l,o,o1);
		x = check(o1,1);
		root[w-b[l]] = merge(o,o1);
		spilt(root[b[l]],l,o,o1);
		x1 = check(o1,1);
		root[b[l]] = merge(o,o1);
		if(x1 >= x) c[p].mi = x;
		else c[p].mi = 1e8;
		//printf("最小值：%d，范围l=%d,r=%d\n",c[p].mi,c[p].l,c[p].r);
		return;
	}
	if(l <= mid) change(ls,l);
	else change(rs,l);
	c[p].mi = min(c[ls].mi,c[rs].mi);
}
inline void query(int p,int l,int r)
{
	if(l <= c[p].l && c[p].r <= r)
	{
		mi = min(mi,c[p].mi);
		return;
	}
	if(l <= mid) query(ls,l,r);
	if(mid < r) query(rs,l,r);
}
signed main()
{
	read(n),read(m),read(w);
	srand(time(0));
	for(int i = 1;i <= n;i++) 
	{
		read(b[i]);
		spilt(root[b[i]],i-1,o,o1);
		root[b[i]] = merge(merge(o,add(i)),o1);
	}
	for(int i = 0;i <= 5e5;i++) 
	{
		spilt(root[i],n,o,o1);
		root[i] = merge(merge(o,add(n+1)),o1);
	}
	build(1,1,n);
	for(int i = 1;i <= m;i++)
	{
		read(x),read(y),read(z);
		if(x == 1)
		{
			int fx = w-b[y];
			spilt(root[b[y]],y-1,o,o1);
			spilt(o1,y,o1,l1);
			o1 = merge(a[o1].l,a[o1].r);
			root[b[y]] = merge(merge(o,o1),l1);
			
			int fy = b[y],bj = 0;
			b[y] = z;
			spilt(root[b[y]],y-1,o,o1);
			root[b[y]] = merge(merge(o,add(y)),o1);
			change(1,y);
			
			spilt(root[fy],y-1,o,o1);
			if(o != 0) bj=check(o,a[o].siz),root[fy] = merge(o,o1),change(1,bj);
			else root[fy] = merge(o,o1);
			
			
			spilt(root[fx],y-1,o,o1);
			if(o != 0) bj=check(o,a[o].siz),root[fx] = merge(o,o1),change(1,bj);
			else root[fx] = merge(o,o1);
			
			
			fx = w-b[y];
			spilt(root[fx],y-1,o,o1);
			if(o != 0) bj=check(o,a[o].siz),root[fx] = merge(o,o1),change(1,bj);
			else root[fx] = merge(o,o1);
		}
		else
		{
			y ^= op,z ^= op;
			mi = 1e8;
			query(1,y,z);
			if(mi <= z) pc('Y'),pc('e'),pc('s'),op++;
			else pc('N'),pc('o');
			pc('\n');
		}
	}
	flush();
	return 0;
}
/*
spilt(root,y-1,f1,f2);	
print(check(f1,a[f1].siz)),pc('\n');
root = merge(f1,f2); 
*/
```
