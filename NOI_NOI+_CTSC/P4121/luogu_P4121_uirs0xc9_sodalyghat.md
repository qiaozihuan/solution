### 分析
把这个网格当作一个无向图，每次修改点的颜色的时候枚举它周围的四个点，在对应的时间区间建边。如果现在颜色相同，那么就给这个边打上时间戳，否则就用上一次的时间戳到现在的前一个时间点在树上加入这个边的贡献。然后就可以操作序列分治了。
### 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef pair<int, int> pii;
namespace Luo_ty{
	const int MAXN = 40005;
	int ls[MAXN << 2], rs[MAXN << 2];
	struct edge{
		int u, v, op;
	};
	vector<edge> e[MAXN << 2];
	int cnt;
	void Build(int &x, int l, int r){
		x = ++cnt;
		if(l == r) return ;
		int mid = l + r >> 1;
		Build(ls[x], l, mid);
		Build(rs[x], mid + 1, r);
	}
	void change(int x, int l, int r, int L, int R, edge ed){
		if(L <= l && r <= R){
			e[x].push_back(ed);
			return ;
		}
		if(l > R || r < L) return ;
		int mid = l + r >> 1;
		change(ls[x], l, mid, L, R, ed);
		change(rs[x], mid + 1, r, L, R, ed);
	}
	int fa[MAXN], sz[MAXN];
	struct His{
		int x, y, op;
	}his[MAXN << 2];
	int top, n;
	int id(int x, int y){
		return (x - 1) * n + y;
	}
	int belong(int x){
		while(x != fa[x]) x = fa[x];
		return x;
	}
	int numb, numw;
	void Union(int u, int v, int op){
		int x = belong(u), y = belong(v);
		if(x == y) return ;
		if(op) numb++;
		else numw++;
		if(sz[x] < sz[y]) swap(x, y);
		his[++top] = (His){x, y, op};
		fa[y] = x;
		sz[x] += sz[y];
	}
	void roll(){
		int x = his[top].x, y = his[top].y;
		fa[y] = y;
		sz[x] -= sz[y];
		if(his[top].op) numb--;
		else numw--;
		top--;
	}
	int blk[MAXN];
	void dfs(int x, int l, int r){
		int tmp = top;
		for(edge i : e[x]) Union(i.u, i.v, i.op);
		if(l == r){
			printf("%d %d\n", blk[l] - numb, n * n - blk[l] - numw);
		}
		else{
			int mid = l + r >> 1;
			dfs(ls[x], l, mid);
			dfs(rs[x], mid + 1, r);
		}
		while(top != tmp) roll();
	}
	int c[205][205];
	map<pii, int> t;
	int dx[4] = {0, 1, 0, -1};
	int dy[4] = {1, 0, -1, 0};
	int main(){
		scanf("%d", &n);
		for(int i = 1;i <= n;i++){
			for(int j = 1;j <= n;j++){
				scanf("%d", &c[i][j]);
				blk[0] += c[i][j];
				fa[id(i, j)] = id(i, j);
				sz[id(i, j)] = 1;
			}
		}
		int q, rt;
		scanf("%d", &q);
		for(int i = 1;i <= n;i++){
			for(int j = 1;j <= n;j++){
				for(int k = 0, x, y;k < 4;k++){
					x = i + dx[k], y = j + dy[k];
					if(1 <= x && x <= n && 1 <= y && y <= n){
						if(c[i][j] == c[x][y]){
							int a = id(i, j), b = id(x, y);
							if(a > b) swap(a, b);
							t[make_pair(a, b)] = 1;
						}
					}
				} 
			}
		}
		Build(rt, 1, q);
		for(int i = 1, x, y;i <= q;i++){
			scanf("%d%d", &x, &y);
			c[x][y] ^= 1;
			if(c[x][y]) blk[i] = blk[i - 1] + 1;
			else blk[i] = blk[i - 1] - 1;
			for(int ii = 0;ii < 4;ii++){
				int X = x + dx[ii], Y = y + dy[ii];
				if(1 <= X && X <= n && 1 <= Y && Y <= n){
					int a = id(x, y), b = id(X, Y);
					if(a > b) swap(a, b);
					pii I = make_pair(a, b);
					if(c[X][Y] ^ c[x][y]){
						if(t[I] <= i - 1 && t[I]){
							change(1, 1, q, t[I], i - 1, (edge){a, b, c[X][Y]});
						}
						t[I] = 0;
					}
					else{
						t[I] = i;
					}
				}
			}
		}
		for(int i = 1;i <= n;i++){
			for(int j = 1;j <= n;j++){
				for(int k = 0, x, y;k < 4;k++){
					x = i + dx[k], y = j + dy[k];
					if(1 <= x && x <= n && 1 <= y && y <= n){
						int a = id(i, j), b = id(x, y);
						if(a > b) swap(a, b);
						pii I = make_pair(a, b);
						if(t[I]){
							change(1, 1, q, t[I], q, (edge){a, b, c[i][j]});
							t[I] = 0;
						}
					}
				} 
			}
		}
		numb = numw = 0;
		dfs(1, 1, q);
		return 0;
	}
}
int main(){
	return Luo_ty::main();
}
```
