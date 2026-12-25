### 题意

$r\times c$ 的棋盘上有 $n$ 种不同颜色的棋子，每种棋子两个。每次操作可以选择一个无棋子的点和两个方向，如果往两个方向走都碰到棋子且碰到的第一颗棋子相同，那么就将两个棋子消去。

给出某人的操作序列，求这个人消去了多少棋子。还需要求最多消去多少棋子。（输出问颜色数要除以 2）

### 做法

考虑第一问怎么模拟。每行每列用 `set` 维护对应棋子的坐标和编号。查询的时候做个 `lower_bound` 之类的，此处不赘述。为了避免选到非空节点，可以在查询坐标和棋子坐标相同时返回 0。

对于第二问，先考虑这样一个问题：判断一个棋子是否能被消去。分两种情况：

1. 在同一行或者同一列。用 `set` 检查两个点之间是否有点。具体地，设不同坐标为 $x1,x2(x1<x2)$，只需判断 `.upper_bound(x1)` 是否对应 $x2$。还要判 $x1+1<x2$ **否则相邻的无法消除**。

2. 不在同一行统一列，设坐标为 $ax,ay,bx,by$，检查 $(ax,by),(bx,ay)$ 相应方向是否有障碍即可。

每次删去两个棋子后一定会导致更多的棋子可以删去，但是只可能是两个棋子四个方向碰到的第一个棋子。

时间复杂度 $O((n+m)\log n)$ 瓶颈在 `set`，可以用并查集实现找左边/右边第一个，时间复杂度 $O((n+m)\alpha(n))$。

### 代码

细节有亿点多。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5 + 10;
int out[N], xa[N], ya[N], xb[N], yb[N];
struct dsu
{
	set<pair<int,int> >S;
	int getl(int x)
	{
		auto it = S.upper_bound({x,1000000000});
		if(it==S.begin()) return 0;
		it--;
		if(it->first==x) return 0;
		return it -> second;
	}
	int getr(int x)
	{
		auto it = S.lower_bound({x,0});
		if(it==S.end()) return 0;
		if(it->first==x) return 0;
		return it -> second;
	}
	void del(int x)
	{
		auto it = S.lower_bound({x,0});
		S.erase(it);
	}
}x[N],y[N];

struct node{int x,y,id;}p[N*2];

int get(int X, int Y, char c)
{
	if(c=='U') return y[Y].getl(X);
	if(c=='D') return y[Y].getr(X);
	if(c=='L') return x[X].getl(Y);
	if(c=='R') return x[X].getr(Y);
	return 0;
}

void del(int X, int Y){y[Y].del(X),x[X].del(Y);}

queue<int>q;

bool check(int col)
{
	if(!col||out[col]) return 0;
	if(xa[col]==xb[col]&&x[xa[col]].getr(min(ya[col],yb[col])+1)==col) return 1;
	if(ya[col]==yb[col]&&y[ya[col]].getr(min(xa[col],xb[col])+1)==col) return 1;
	int ax = xa[col], ay = ya[col], bx = xb[col], by = yb[col];
	if(ax>bx) swap(ax,bx), swap(ay,by);
	if(ay<by)
	{
		if(get(ax,by,'L')==col&&get(ax,by,'D')==col) return 1;
		if(get(bx,ay,'U')==col&&get(bx,ay,'R')==col) return 1;
	}
	else
	{
		if(get(ax,by,'D')==col&&get(ax,by,'R')==col) return 1;
		if(get(bx,ay,'L')==col&&get(bx,ay,'U')==col) return 1;
	}
	return 0;
}

int main()
{
	int r, c, n, m, i, ans = 0;
	scanf("%d%d%d", &r, &c, &n);
	for(i=1;i<=n;i++) scanf("%d%d%d%d", &p[i*2-1].x, &p[i*2-1].y, &p[i*2].x, &p[i*2].y), p[i*2-1].id = p[i*2].id = i;
	for(i=1;i<=n;i++) xa[i] = p[i*2-1].x, ya[i] = p[i*2-1].y, xb[i] = p[i*2].x, yb[i] = p[i*2].y;
	for(i=1;i<=n*2;i++) x[p[i].x].S.insert({p[i].y,p[i].id}), y[p[i].y].S.insert({p[i].x,p[i].id});
	scanf("%d", &m);
	while(m--)
	{
		int x, y;
		char op1[10], op2[10];
		scanf("%d%d%s%s", &x, &y, op1, op2);
		if(*op1==*op2) continue;
		int id1, id2;
		id1 = get(x,y,*op1), id2 = get(x,y,*op2);
		if(id1&&id1==id2) out[id1] = 1, del(xa[id1],ya[id1]), del(xb[id1],yb[id1]), ans++;
	}
	printf("%d ", ans);
	for(i=1;i<=n;i++) if(!out[i]&&check(i)) out[i] = 1, q.push(i);
	while(!q.empty())
	{
		int d = q.front();q.pop();
		ans++;
		vector<int>x;
		del(xa[d],ya[d]), del(xb[d],yb[d]);
		x.clear();
		x.emplace_back(get(xa[d],ya[d],'U'));
		x.emplace_back(get(xa[d],ya[d],'D'));
		x.emplace_back(get(xa[d],ya[d],'L'));
		x.emplace_back(get(xa[d],ya[d],'R'));
		x.emplace_back(get(xb[d],yb[d],'U'));
		x.emplace_back(get(xb[d],yb[d],'D'));
		x.emplace_back(get(xb[d],yb[d],'L'));
		x.emplace_back(get(xb[d],yb[d],'R'));
		for(auto i:x) if(i&&!out[i]&&check(i)) out[i] = 1, q.push(i);
	}
	printf("%d", ans);
	return 0;
}
```
