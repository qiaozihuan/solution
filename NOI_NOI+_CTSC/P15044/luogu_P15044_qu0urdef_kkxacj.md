考虑求出 `dfs` 序然后子树查询就变为区间查了。

由于只有单点修改，我们可以用线段树维护区间线性基，单点修改就暴力重构那 `log` 个区间就好了，区间查询也是暴力合并那 `log` 个区间，可以做到 $\operatorname{O}\left(n\log n\log^2V\right)$。

考虑求第 $k$ 小，我们都能求出线性基了直接构造最小线性基跑就好了，不会的可以先去看 [LOJ#114.k大异或和](https://loj.ac/p/114)，复杂度 $\operatorname{O}\left(n\log^2 V\right)$。

然后就没了。

**code**
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ls (p<<1)
#define rs ((p<<1)+1)
#define mid ((c[p].l+c[p].r)>>1)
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
const int N = 5e4+10,M = 19;
int n,g,q,op,x,y,head[N],a[N],dfn[N],id[N],siz[N],cnt,ly,o,o1,T[N],cnt1;
struct w
{
	int to,nxt;
}b[N<<1];
int d[N*4][M+5];
struct w1
{
	int l,r;
}c[N<<2];
inline void add(int x,int y)
{
	b[++cnt].nxt = head[x];
	b[cnt].to = y;
	head[x] = cnt;
}
void dfs(int x,int y)
{
	id[x] = ++cnt,dfn[cnt] = x,siz[x] = 1;
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y)
			dfs(b[i].to,x),siz[x] += siz[b[i].to];
}
inline void xxj(int x,int id)
{
	for(int i = M;i >= 0;i--)
		if(((1<<i)&x))
		{
			if(!d[id][i]){ d[id][i] = x; return; }
			x ^= d[id][i];
		}
}
void build(int p,int l,int r)
{
	c[p].l = l,c[p].r = r;
	if(l == r)
	{
		xxj(a[dfn[l]],p);
		return;
	}
	build(ls,l,mid),build(rs,mid+1,r);
	for(int i = 0;i <= M;i++) d[p][i] = d[ls][i];
	for(int i = 0;i <= M;i++) 
		if(d[rs][i]) xxj(d[rs][i],p);
}
void change(int p,int l)
{
	if(c[p].l == c[p].r)
	{
		for(int i = 0;i <= M;i++) d[p][i] = 0;
		xxj(a[dfn[l]],p);
		return;
	}
	if(l <= mid) change(ls,l);
	else change(rs,l);
	for(int i = 0;i <= M;i++) d[p][i] = d[ls][i];
	for(int i = 0;i <= M;i++) 
		if(d[rs][i]) xxj(d[rs][i],p);
}
void query(int p,int l,int r)
{
	if(l <= c[p].l && c[p].r <= r)
	{
		for(int i = 0;i <= M;i++) 
			if(d[p][i]) xxj(d[p][i],0);
		return;
	}
	if(l <= mid) query(ls,l,r);
	if(mid < r) query(rs,l,r);
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	read(n),read(g);
	for(int i = 1;i < n;i++) read(x),read(y),add(x,y),add(y,x);
	for(int i = 1;i <= n;i++) read(a[i]);
	read(q); cnt = 0; dfs(1,0); build(1,1,n);
	while(q--)
	{
		read(op),read(x),read(y);
		if(op == 1) a[x] = y,change(1,id[x]);
		else 
		{
			for(int j = 0;j <= M;j++) d[0][j] = 0;
			query(1,id[x],id[x]+siz[x]-1); cnt1 = 0; y--;
			for(int j = 0;j <= M;j++) 
				if(d[0][j]) T[++cnt1] = d[0][j];
			if(y > (1<<cnt1)-1) { print(-1),pc('\n'); continue; }
			else if(y == 0) { print(0),pc('\n'); continue; }
			for(int j = 1;j <= cnt1;j++)
				for(int z = j-1;z >= 1;z--)
					if((T[j]^T[z]) < T[j]) T[j] ^= T[z];
			o = 0;
			for(int j = 1;j <= cnt1;j++)
				if(((1<<(j-1))&y)) o ^= T[j];
			print(o),pc('\n');
		} 
	}
	flush();
	return 0;
}
```
