提供一个不使用 Kruskal 重构树的做法。

首先有一个浅显的结论：每一次必定会跳到当前可以跳到的位置中高度最高的位置。所以相当于是问每次跳到最高的位置，什么时候能走到的位置第一次覆盖了 $(C_i,D_i)$。求每一个位置一步跳到的位置是容易的，直接将所有的相邻点对之间建边，边权为两点高度的 $\max$，将边按照边权排序扫描线即可。那么如果我们求出来整个过程中跳的最高的位置，就可以通过倍增求出答案。

我们考察一下扫描线的过程。注意到对于每一个询问，它在一段后缀里连通，所以具有单调性考虑二分。不过我们如果对于每一个询问单独二分需要将所有时刻的连通性存储下来。这样不太好做，所以我们使用整体二分维护之。时间复杂度 $O(Q\log^2 N)$。

代码细节有点多。写+调花了一些时间。

```cpp
#include<bits/stdc++.h>
#define M 3000005
using namespace std;
int n, m, L, tot, fa[M], maxn[M], sz[M], ps[M], nxt[25][M], nps[25][M], fn[M], ans[M], top, tot1, Maxn[M];
vector<int> v[M];
struct node{
	int ht, id, op;
}seq[M * 2], nseq[M * 2];
struct Query{
	int x, y, z, w, id;
};
vector<int> V[M];
struct info{
	int fx, fy, maxn, ps;
}stk[M * 2];
int dx[4] = {0, 0, 1, -1};
int dy[4] = {1, -1, 0, 0};
bool cmp(node x, node y)
{
	if(x.ht != y.ht) return x.ht < y.ht;
	else return x.op < y.op;
}
inline int gid(int i, int j)
{
	return (i - 1) * m + j;
}
int find(int x)
{
	return ((fa[x] == x) ? x : find(fa[x]));
}
void merge(int x, int y)
{
	int fx = find(x), fy = find(y);
	if(fx == fy) return;
	if(sz[fx] < sz[fy]) swap(fx, fy);
	stk[++top] = {fx, fy, maxn[fx], ps[fx]};
	fa[fy] = fx;
	sz[fx] += sz[fy];
	if(maxn[fy] > maxn[fx])
	{
		maxn[fx] = maxn[fy];
		ps[fx] = ps[fy];
	}
}
void clr(int tmp)
{
	while(top > tmp)
	{
		int fx = stk[top].fx, fy = stk[top].fy, mx = stk[top].maxn, pp = stk[top].ps;
		top--;
		fa[fy] = fy;
		sz[fx] -= sz[fy];
		maxn[fx] = mx;
		ps[fx] = pp;
	}
}
int rb = 0;
void add(int i)
{
	int x = (seq[i].id - 1) / m + 1, y = (seq[i].id - 1) % m + 1;
	for(int j = 0; j < 4; j++)
	{
		int nx = x + dx[j], ny = y + dy[j];
		if(nx >= 1 && nx <= n && ny >= 1 && ny <= m && v[nx][ny] <= seq[i].ht)
		{
			merge(gid(x, y), gid(nx, ny));
		}
	}
}
void calc(int L, int R, vector<Query> Q)
{
	int mid = (L + R) >> 1;
	int tmp = top, pps = rb;
	while(rb < mid)
	{
		rb++;
		for(auto t : V[rb]) add(t);
	}
	if(L == R)
	{
		for(auto t : Q)
		{
			if(find(gid(t.x, t.y)) != find(gid(t.z, t.w))) Maxn[t.id] = -1;
			else Maxn[t.id] = nseq[L].ht - ::L;
		}
		clr(tmp);
		rb = pps;
		return;
	}
	vector<Query> ql, qr;
	for(auto t : Q)
	{
		if(find(gid(t.x, t.y)) != find(gid(t.z, t.w))) qr.push_back(t);
		else ql.push_back(t);
	}
	calc(mid + 1, R, qr);
	clr(tmp);
	rb = pps;
	calc(L, mid, ql);
}
signed main()
{
	scanf("%d%d%d", &n, &m, &L);
	for(int i = 1; i <= n; i++)
	{
		v[i].resize(m + 5);
		for(int j = 1; j <= m; j++)
		{
			scanf("%d", &v[i][j]);
			int id = gid(i, j);
			maxn[id] = v[i][j];
			ps[id] = id;
			seq[++tot] = {v[i][j], id, 0};
			seq[++tot] = {v[i][j] + L, id, 1};
		}
	}
	for(int i = 1; i <= n * m; i++) fa[i] = i, sz[i] = 1;
	sort(seq + 1, seq + tot + 1, cmp);
	for(int i = 1; i <= tot; i++)
	{
		if(seq[i].op == 0)
		{
			add(i);
		}
		else
		{
			nxt[0][seq[i].id] = maxn[find(seq[i].id)];
			nps[0][seq[i].id] = ps[find(seq[i].id)];
		}
	}
	for(int j = 1; j <= 20; j++) for(int i = 1; i <= n * m; i++) nxt[j][i] = nxt[j - 1][nps[j - 1][i]], nps[j][i] = nps[j - 1][nps[j - 1][i]];
	clr(0);
	for(int i = 1; i <= tot; i++)
	{
		if(seq[i].op == 1) nseq[++tot1] = seq[i];
		else V[tot1 + 1].push_back(i);
	}
	top = 0;
	int q;
	scanf("%d", &q);
	vector<Query> Q;
	for(int i = 1, x, y, z, w; i <= q; i++) scanf("%d%d%d%d", &x, &y, &z, &w), Q.push_back({x, y, z, w, i});
	calc(1, tot1, Q);
	for(auto t : Q)
	{
		if(Maxn[t.id] == -1)
		{
			ans[t.id] = -1;
			continue;
		}
		Maxn[t.id] = max(Maxn[t.id], v[t.x][t.y]);
		int res = 0, cur = gid(t.x, t.y), mx = v[t.x][t.y];
		for(int j = 20; j >= 0; j--)
		{
			if(nxt[j][cur] < Maxn[t.id])
			{
				res += (1 << j);
				mx = max(mx, nxt[j][cur]);
				cur = nps[j][cur];
			}
		}
		if(mx < Maxn[t.id])
		{
			res++;
			mx = max(mx, nxt[0][cur]);
			cur = nps[0][cur];
		}
		if(cur != gid(t.z, t.w)) res++;
		if(mx < Maxn[t.id]) ans[t.id] = -1;
		else ans[t.id] = res;
	}
	for(int i = 1; i <= q; i++) printf("%d\n", ans[i]);
	return 0;
}
```
