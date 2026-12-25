考虑怎么走出一个合法的路径。

尝试从 $x$ 走到两个端点都是 `(` 的边（记为 L 型边）反复横跳，再走到一个奇环绕 1 或 2 圈，再走到两个端点都是 `)` 的边（记为 R 型边）反复横跳，然后到 $y$。

如果中间没有奇环，则是二分图，要求 $x$ 和 $y$ 不在二分图的同一部。

如果不能到达 L 型或 R 型边，则最终路径由 `(` 和 `)` 交替构成。

接下来说明一下代码的结构。

- bfs1：构建第一类连通块，防止 $x$ 到不了 $y$。

- bfs2：构建由 `(` 和 `)` 交替构成的第二类连通块。

- bfs3：二分图染色找奇环，`odd[i]` 表示第 i 个第一类连通块里面有奇环，否则 `col[i]` 标记点 i 在二分图的哪一部。

- bfs4：从 L 型边或 R 型边出发，找哪些 `(` 的点能到 L 型边，哪些 `)` 的点能到 R 型边。`okl[i]` 表示在 i 点之前至少要经过 `okl[i]` 个(的点，才能从 i 走到 L 型边，`okr[i]` 类似，用的是 SPFA。

最后，存在合法路径需要满足以下条件：
1. $x$ 和 $y$ 处在同一个第一类连通块中。

1. 如果 $x$ 不能到达 L 型边，或 $r$ 不能到达 R 型边，则要求 $x$ 和 $y$ 在同一个第二类连通块中。

1. 否则，要求 $x$ 和 $y$ 处在的第一类连通块中有奇环，或者 $x$ 和 $y$ 不在二分图的同一部。

AC 代码：

```cpp
#include<bits/stdc++.h>
#define Maxn 500005
using namespace std;
int n,m,t;
char a[Maxn];
vector<int> e[Maxn];

int vis[Maxn],visl[Maxn],visr[Maxn];
queue<int> q,ql,qr;

int scc1[Maxn],tot1;
void bfs1(int x){
	while(!q.empty()){ q.pop(); }
	scc1[x] = ++tot1;
	q.emplace(x); vis[x]=1;
	while(!q.empty()){
		x = q.front(); q.pop();
		for(int y : e[x])if(!vis[y]){
			scc1[y] = tot1;
			q.emplace(y); vis[y]=1;
		}
	}
}

int scc2[Maxn],tot2;
void bfs2(int x){
	while(!q.empty()){ q.pop(); }
	scc2[x] = ++tot2;
	q.emplace(x); vis[x]=1;
	while(!q.empty()){
		x = q.front(); q.pop();
		for(int y : e[x])if(!vis[y] && a[x] != a[y]){
			scc2[y] = tot2;
			q.emplace(y); vis[y]=1;
		}
	}
}

int col[Maxn],odd[Maxn];
void bfs3(int x){
	while(!q.empty()){ q.pop(); }
	col[x] = 0; q.emplace(x);
	while(!q.empty()){
		x = q.front(); q.pop();
		for(int y : e[x]){
			if(~col[y]){
				if(col[y] == col[x]){
					odd[scc1[x]] = 1; return;
				}
			} else {
				col[y] = col[x] ^ 1; q.emplace(y);
			}
		}
	}
}

int okl[Maxn],okr[Maxn];
void bfs4(int x){
	while(!q.empty()){ q.pop(); }
	q.emplace(x); vis[x]=1;
	while(!q.empty()){
		x = q.front(); q.pop();
		for(int y : e[x])if(!vis[y]){
			q.emplace(y); vis[y]=1;
			if(a[x] != a[y]){ continue; }
			if(a[x] == '('){
				okl[x] = okl[y] = 0;
				ql.emplace(x); ql.emplace(y);
			} else {
				okr[x] = okr[y] = 0;
				qr.emplace(x); qr.emplace(y);
			}
		}
	}
}
void spfa(){
	int x,z;
	while(!ql.empty()){
		x = ql.front(); ql.pop();
		visl[x] = 0;
		for(int y : e[x]){
			z = max(0, okl[x] + ((a[y] == ')') ? 1 : -1));
			if(okl[y] > z){
				okl[y] = z;
				if(visl[y]){ continue; }
				ql.emplace(y); visl[y] = 1;
			}
		}
	}
	while(!qr.empty()){
		x = qr.front(); qr.pop();
		visr[x] = 0;
		for(int y : e[x]){
			z = max(0, okr[x] + ((a[y] == '(') ? 1 : -1));
			if(okr[y] > z){
				okr[y] = z;
				if(visr[y]){ continue; }
				qr.emplace(y); visr[y] = 1;
			}
		}
	}
}

int main(){
	scanf("%d%d%d%s",&n,&m,&t,a+1);
	int x,y,z;
	for(int i=1; i<=m; i++){
		scanf("%d%d",&x,&y);
		e[x].emplace_back(y);
		e[y].emplace_back(x);
	}
	
	for(int i=1; i<=n; i++)if(!vis[i]){
		bfs1(i);
	}
	
	memset(col, 0xff, sizeof(col));
	for(int i=1; i<=n; i++)if(col[i] == -1){
		bfs3(i);
	}
	
	memset(vis, 0, sizeof(vis));
	for(int i=1; i<=n; i++)if(!vis[i]){
		bfs2(i);
	}
	
	memset(vis, 0, sizeof(vis));
	memset(okl, 0x3f, sizeof(okl));
	memset(okr, 0x3f, sizeof(okr));
	for(int i=1; i<=n; i++)if(!vis[i]){
		bfs4(i);
		spfa();
	}
	
	while(t--){
		scanf("%d%d",&x,&y);
		if(scc1[x] != scc1[y]){
			printf("0"); continue;
		}
		z = scc1[x];
		if(okl[x] || okr[y]){
			if(a[x]=='(' && a[y]==')' && scc2[x] == scc2[y]){
				printf("1");
			} else {
				printf("0");
			}
			continue;
		}
		if(odd[z] || col[x] != col[y]){
			printf("1");
		} else {
			printf("0");
		}
	}
	return 0;
}
```
