观察数据范围，总答案数很小，所以我选择剪枝优化~~乱搞算法~~。

建立一个可持久化平衡树，该平衡树的前序遍历就是下标顺序，平衡树内维护一个包含平衡树内所有点的最小矩形，然后用直线去匹配计算与直线无交的线段数。如果直线和矩形无交，那么这个矩形内的所有线段。

与直线无交，向下递归的时候特判一下当前点与他相连的线段和直线有没有交，最后用总线段数，减去无交线段就是有交线段。

通过这样的剪枝优化就能以一个期望时间复杂度极低的速度跑完。~~什么你问我时间复杂度怎么算，我不会啊，应该用势能分析吧（卖萌 jpg）~~

```cpp
#include <bits/stdc++.h>
using namespace std;
namespace WFH{void Main();}
signed main(){return WFH::Main(),0;}
namespace WFH
{
	inline int read()
	{
		int x = 0,f = 1;
		char ch = getchar();
		while(ch > '9' || ch < '0'){if(ch == '-')f=-f;ch = getchar();}
		while(ch >='0' && ch <='9')x=x*10+ch-'0',ch=getchar();
		return x * f;
	}
	inline char ch_read()
	{
		char ch = getchar();
		while(ch > 'Z' || ch < 'A') ch = getchar();
		return ch;
	}
	inline void write(int x)
	{
		if(x < 0) putchar('-'),x=-x;
		if(x > 9) write(x/10);
		putchar(x%10+'0');
		return;
	}
	inline void out(int x){write(x);putchar('\n');return ;}
	const int N = 1e5+7,MAXN = 4e6+7,INF = 1e9;
	typedef long long ll;
	int cnt,last_ans,n,m,c,tot;
	int rt[N],vx[N],vy[N];
	struct node{
		int ls,rs,size,r;
		int x,y;
		int mnx,mxx,mny,mxy;
		int lx,ly,rx,ry;
	}tree[MAXN];
	inline ll val(int px,int py,int x0,int y0,int dx,int dy)
	{
		return (ll)dx*((ll)py-y0) - (ll)dy*((ll)px-x0);
	}
	inline int sgn(ll v)
	{
		if(v > 0) return 1;
		if(v < 0) return -1;
		return 0;
	}
	inline bool cross(int xa,int ya,int xb,int yb,int x0,int y0,int dx,int dy)
	{
		return sgn(val(xa,ya,x0,y0,dx,dy)) * sgn(val(xb,yb,x0,y0,dx,dy)) <= 0;
	}
	void pushup(int p)
	{
		int ls = tree[p].ls,rs = tree[p].rs;
		tree[p].size = tree[ls].size + tree[rs].size + 1;
		tree[p].mnx = min(tree[p].x,min(tree[ls].mnx,tree[rs].mnx));
		tree[p].mxx = max(tree[p].x,max(tree[ls].mxx,tree[rs].mxx));
		tree[p].mny = min(tree[p].y,min(tree[ls].mny,tree[rs].mny));
		tree[p].mxy = max(tree[p].y,max(tree[ls].mxy,tree[rs].mxy));
		if(ls)
		{
			tree[p].lx = tree[ls].lx;
			tree[p].ly = tree[ls].ly;
		}else
		{
			tree[p].lx = tree[p].x;
			tree[p].ly = tree[p].y;
		}
		if(rs)
		{
			tree[p].rx = tree[rs].rx;
			tree[p].ry = tree[rs].ry;
		}else
		{
			tree[p].rx = tree[p].x;
			tree[p].ry = tree[p].y;
		}
		return;
	}
	int clone(int p)
	{
		tree[++cnt] = tree[p];
		return cnt;
	}
	void split(int now,int k,int &x,int &y)
	{
		if(now == 0){x = y = 0;return ;}
		if(k <= tree[tree[now].ls].size)
		{
			y = clone(now);
			split(tree[now].ls,k,x,tree[y].ls);
			pushup(y);
		}else
		{
			x = clone(now);
			split(tree[now].rs,k - tree[tree[now].ls].size - 1,tree[x].rs,y);
			pushup(x);
		}
		return;
	}
	int merge(int u,int v)
	{
		if(!u || !v) return u|v;
		if(tree[u].r < tree[v].r)
		{
			u = clone(u);
			tree[u].rs = merge(tree[u].rs,v);
			pushup(u);
			return u;
		}else
		{
			v = clone(v);
			tree[v].ls = merge(u,tree[v].ls);
			pushup(v);
			return v;
		}
	}
	int new_node(int kx,int ky)
	{
		++cnt;
		tree[cnt].ls = tree[cnt].rs = 0;
		tree[cnt].size = 1;
		tree[cnt].r = rand();
		tree[cnt].x = tree[cnt].mnx = tree[cnt].mxx = tree[cnt].lx = tree[cnt].rx = kx;
		tree[cnt].y = tree[cnt].mny = tree[cnt].mxy = tree[cnt].ly = tree[cnt].ry = ky;
		return cnt;
	}
	void build(int &p,int l,int r)
	{
		if(l > r){p = 0;return ;}
		int mid = (l + r) >> 1;
		p = new_node(vx[mid],vy[mid]);
		build(tree[p].ls,l,mid-1);
		build(tree[p].rs,mid+1,r);
		pushup(p);
		return;
	}
	void insert_node(int &now,int pos,int kx,int ky)
	{
		int x,y;
		split(now,pos,x,y);
		now = merge(merge(x,new_node(kx,ky)),y);
		return;
	}
	int query(int p,int x0,int y0,int dx,int dy)
	{
		if(tree[p].size <= 1) return 0;
		ll a = val(tree[p].mnx,tree[p].mny,x0,y0,dx,dy),b = val(tree[p].mnx,tree[p].mxy,x0,y0,dx,dy);
		ll d = val(tree[p].mxx,tree[p].mny,x0,y0,dx,dy),e = val(tree[p].mxx,tree[p].mxy,x0,y0,dx,dy);
		if(min(min(a,b),min(d,e)) > 0 || max(max(a,b),max(d,e)) < 0) return 0;
		int res = 0,l = tree[p].ls,r = tree[p].rs;
		if(l && cross(tree[p].x,tree[p].y,tree[l].rx,tree[l].ry,x0,y0,dx,dy)) res++;
		if(r && cross(tree[p].x,tree[p].y,tree[r].lx,tree[r].ly,x0,y0,dx,dy)) res++;
		return res + query(l,x0,y0,dx,dy) + query(r,x0,y0,dx,dy);
	}
	void Main()
	{
		srand(time(0));
		n = read(),m = read(),c = read();
		for(int i=1;i<=n;i++) vx[i] = read(),vy[i] = read();
		tree[0].size = 0;tree[0].mnx = tree[0].mny = INF;tree[0].mxx = tree[0].mxy = -INF;
		build(rt[0],1,n);
		for(int i=1;i<=m;i++)
		{
			char op = ch_read();
			if(op == 'H')
			{
				int T = read(),x0 = read(),y0 = read(),x1 = read(),y1 = read();
				if(c) x0 ^= last_ans,y0 ^= last_ans,x1 ^= last_ans,y1 ^= last_ans;
				rt[i] = rt[T];
				last_ans = query(rt[i],x0,y0,x1,y1);
				out(last_ans);
			}else
			{
				int T = read(),pos = read(),x = read(),y = read();
				if(c) x ^= last_ans,y ^= last_ans;
				rt[i] = rt[T];
				insert_node(rt[i],pos,x,y);
			}
		}
		return;
	}
}
```
