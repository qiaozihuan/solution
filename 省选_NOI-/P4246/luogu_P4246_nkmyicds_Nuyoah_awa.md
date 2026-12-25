### 题目大意

一个 $2\times n$ 的棋盘，起初都不连通，然后连通一些边再堵塞一些边后问两点间是否连通。

### 题目分析

先想如果没有堵塞边的情况，那就是裸并查集了，但是考虑到并查集查询合并速度和可撤销性不可兼得，所以很明显并查集做不了。

再看题目里面很有意思的是只有两排，所以感觉可以分类讨论维护区间合并，而且询问也很像区间是否连通（但不完全是，后面再说）。所以可以考虑用线段树维护。

观察一个区间，若区间之间可合并可拆分，最后询问都可以转化为一段区间内四个端点之间是否可以相互连通，假设四个端点为 $a,b,c,d$，我们非常~~草率且~~直接地将我们想知道的连通性命名为 $ab,ac,ad,bc,bd,cd$。

![P4246-1](https://s21.ax1x.com/2024/06/06/pkYT9Bj.png)

然后从线段树最基本的区间合并开始入手。观察下图，以 $ad$ 讨论，不难发现根据已知信息，这个状态可以连通仅有两种可能（图中绿色和橙色方案），然后拓展到所有状态，发现合并时只用枚举连接点走上面还是走下面，能否连通都可根据已知状态得出。分类讨论即可（见下代码）。

![P4246-2](https://s21.ax1x.com/2024/06/06/pkYTpuQ.png)

由于所有改变都可以视为线段树上点修改，区间查询，所以都没有标记，也不用 `push_down`。正常线段树 `push_up` 中分讨即可。

但是在计算答案的时候，可不只是两点作为左右界的区间端点是否连通那么简单，因为有可能他们在这个区间内并不连通，而是从左边或右边绕行连通。但是这样也好判断，就是判断左边的点是否能通过他左边绕行到这一列另一个点，右边同理，再判断绕行后是否能连通，这就是单纯的区间查询端点是否连通了，各种情况同理（依旧是分类讨论，详见代码在此不做过多赘述）。

ps：记得注意一些边界问题：对于初始值，单点的 $ab,cd$ 是连通的；对于单点上下修改，由于单点为边界，不会执行自己对自己的 `push_up`，所以记得修改时除了要改 $ac,bd$，边 $ad,cb$ 也是需要手动改的（亲测会挂，开始交好几发都因为这个问题 $50pts$）。

再说一些看似没有用的小技巧，由于 `push_up` 中和查询操作中都可能会出现区间合并的操作，虽然它们可能格式或者区间可能范围都不相同，但本质都是合并，所以可以略作修改封装到一个函数里，看上去可能没什么用，但是却可以有效避免写错，而且方便调试和找错。

### code
```cpp
#include <iostream>
#include <cstdio>
#define mid ((t[p].l+t[p].r)>>1)
#define ls (p<<1)
#define rs (ls^1)

using namespace std;

const int N = 1e5 + 5;
int n, x1, x2, y1, y2, s[5][N];
string opt;
struct fhq{
	int l, r, ac, bd, ab, cd, ad, bc;
}t[N<<2];

void push_up(fhq &p, fhq lp, fhq rp, int md)
{
	p.ac = lp.ac | (lp.ab & s[1][md] & rp.ac & s[2][md] & lp.cd);
	p.bd = rp.bd | (rp.ab & s[1][md] & lp.bd & s[2][md] & rp.cd);
	p.ab = (lp.ab & s[1][md] & rp.ab) | (lp.ad & s[2][md] & rp.bc);
	p.cd = (lp.cd & s[2][md] & rp.cd) | (lp.bc & s[1][md] & rp.ad);
	p.ad = (lp.ad & s[2][md] & rp.cd) | (lp.ab & s[1][md] & rp.ad);
	p.bc = (lp.bc & s[1][md] & rp.ab) | (lp.cd & s[2][md] & rp.bc);
}

void update1(int p, int x, int val)
{
	if(t[p].l == t[p].r)
	{
		t[p].ac = t[p].bd = t[p].ad = t[p].bc = val;
		return ;
	}
	if(x <= mid)	update1(ls, x, val);
	if(x > mid)		update1(rs, x, val);
	push_up(t[p], t[ls], t[rs], mid);
}

void update2(int p, int ll, int rr)
{
	if(t[p].l == t[p].r)	return ;
	if(ll <= mid)	update2(ls, ll, rr);
	if(rr > mid)	update2(rs, ll, rr);
	push_up(t[p], t[ls], t[rs], mid);
}

fhq query(int p, int ll, int rr)
{
	if(ll <= t[p].l && t[p].r <= rr)
		return t[p];
	fhq res;
	if(ll <= mid && mid < rr)
		push_up(res, query(ls, ll, rr), query(rs, ll, rr), mid);
	else if(ll <= mid)
		res = query(ls, ll, rr);
	else
		res = query(rs, ll, rr);
	return res;
}

void build(int p, int l, int r)
{
	t[p].l = l, t[p].r = r;
	if(l == r)
	{
		t[p].ab = t[p].cd = 1;
		return ;
	}
	build(ls, l, mid), build(rs, mid + 1, r);
}

signed main()
{
    scanf("%d", &n);
    build(1, 1, n);
    while(1)
    {
    	cin >> opt;
    	if(opt == "Exit")	return 0;
    	if(opt == "Close")
    	{
    		scanf("%d %d %d %d", &x1, &y1, &x2, &y2);
			if(y1 > y2)	swap(x1, x2), swap(y1, y2);
    		if(x1 != x2)	update1(1, y1, 0);
    		else
			{
				s[x1][y1] = 0;
				update2(1, y1, y2);
			}
		}
		else if(opt == "Open")
		{
    		scanf("%d %d %d %d", &x1, &y1, &x2, &y2);
			if(y1 > y2)	swap(x1, x2), swap(y1, y2);
    		if(x1 != x2)	update1(1, y1, 1);
    		else
			{
    			s[x1][y1] = 1;
				update2(1, y1, y2);
			}
		}
		else
		{
    		scanf("%d %d %d %d", &x1, &y1, &x2, &y2);
			if(y1 > y2)	swap(x1, x2), swap(y1, y2);
			fhq ans = query(1, y1, y2), ansl = query(1, 1, y1), ansr = query(1, y2, n);
			if(x1 == 1)
			{
				if(x2 == 1)
				{
					if(ans.ab)	puts("Y");
					else if(ans.ad & ansr.ac)	puts("Y");
					else if(ans.bc & ansl.bd)	puts("Y");
					else if(ansl.bd & ans.cd & ansr.ac)	puts("Y");
					else	puts("N");
				}
				else
				{
					if(ans.ad)	puts("Y");
					else if(ansl.bd & ans.cd)	puts("Y");
					else if(ansr.ac & ans.ab)	puts("Y");
					else if(ansl.bd & ans.bc & ansr.ac)	puts("Y");
					else	puts("N");
				}
			}
			else
			{
				if(x2 == 1)
				{
					if(ans.bc)	puts("Y");
					else if(ansl.bd & ans.ab)	puts("Y");
					else if(ansr.ac & ans.cd)	puts("Y");
					else if(ansl.bd & ans.ad & ansr.ac)	puts("Y");
					else	puts("N");
				}
				else
				{
					if(ans.cd)	puts("Y");
					else if(ansl.bd & ans.ad)	puts("Y");
					else if(ansr.ac & ans.bc)	puts("Y");
					else if(ansl.bd & ans.ab & ansr.ac)	puts("Y");
					else	puts("N");
				}
			}
		}
	}
	return 0;
}
```
