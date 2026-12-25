显然先跑一遍最小生成树。

对于边，有两类。

- 非树边 $(u,v)$：

  ::::info[思考：如何让它成为最小生成树的边？]
  要想让它可能成为最小生成树的边，边权就至多改成 $u$ 到 $v$ 树上路径的边权最大值，因为大于的话，就肯定不选它了。
  ::::

- 树边 $(u,v)$：

  ::::info[思考：如何使其保持最小生成树的边？]
  $p_f$ 则为在树上删去该边后，可使其再次连接的非树边的边权最小值。也是显然，因为如果边权更大，合并这两个联通块的时候就肯定不选它了。

  若此时删去后无法再联通，那么这条边就是整张图的必须边，$p_f=10^9$。
  ::::

接下来考虑如何维护。

前者（非树边）可以用 Kruskal 重构树维护，或者树剖，链上转序列上，用 ST 表维护（没有修改）。

后者（树边）我们考虑每条非树边可以给哪些树边做贡献。假如有非树边 $(u,v)$。

对某树边有贡献的树边，需要满足断开后，分成的两个连通块，一个包含点 $u$，一个包含点 $v$，这样这条非树边才能将两连通块连起来。

可以看图，自己探究一下哪种树边才能满足上述条件。

![](https://cdn.luogu.com.cn/upload/image_hosting/3x7521hx.png)

如果树边在 $u$ 或 $v$ 下面，显然一定会把 $u,v$ 划到一个连通块（蓝色区域）。

如果在 $u,v$ 的 lca（粉点）上面，那么分出的 $u,v$ 在同一子树内。

所以唯一可能把 $u,v$ 分到两连通块的树边，只可能是 $u$ 到 $v$ 树上路径上的边（红色区域）。

这样，利用树剖，可以将链转区间，由于取的是非树边边权最小值，我们不妨按照非树边边权大到小排序，每次做区间覆盖即可。

可以参考下面实现。
::::success[代码 135行]
```cpp
#include <cstdio>
#include <algorithm>
#include <vector>
#include <cstring>
using namespace std;

int n , m;

struct QWQ {
	int u , v , w , id;
	inline bool operator < (const QWQ b){ return w < b.w; }
}eee[400005]; int ans[400005];

int faa[400005];
int find(int x){ if(faa[x] == x) return x; return faa[x] = find(faa[x]); }

vector <pair <int , int> > G[400005];
bool tree_bian[400005];
inline void kkk(){
	for(int i = 1;i <= n;i++) faa[i] = i;
	sort(eee + 1 , eee + 1 + m);
	for(int i = 1;i <= m;i++){
		int xx = find(eee[i].u) , yy = find(eee[i].v);
		if(xx == yy) continue;
		faa[xx] = yy;
		G[eee[i].u].push_back({eee[i].v , eee[i].w});
		G[eee[i].v].push_back({eee[i].u , eee[i].w});
		tree_bian[i] = 1;
	}
}

namespace shupo {
	int dep[400005] , siz[400005] , fa[400005] , son[400005] , w[400005];

	void dfs1(int x , int f){
		dep[x] = dep[f] + 1; siz[x] = 1; fa[x] = f;
		for(pair <int , int> nxt : G[x]) if(nxt.first != f){
			w[nxt.first] = nxt.second;
			dfs1(nxt.first , x);
			siz[x] += siz[nxt.first];
			if(siz[nxt.first] > siz[son[x]]) son[x] = nxt.first;
		}
	}

	int id[400005] , a[400005] , top[400005] , cnt;
	void dfs2(int x , int tp){
		top[x] = tp; id[x] = ++cnt; a[cnt] = w[x];
		if(son[x]) dfs2(son[x] , tp);
		for(pair <int , int> nxt : G[x]) if(nxt.first != fa[x] && nxt.first != son[x])
			dfs2(nxt.first , nxt.first);
	}

	struct ST {
		int st[400005][24] , lg[400005];
		inline void init(){
			for(int i = 2;i <= n;i++) st[i][0] = a[i];
			for(int i = 2;i <= n;i++) lg[i] = lg[i >> 1] + 1;
			for(int k = 1;k <= lg[n];k++) for(int i = 1;i + (1 << k) - 1 <= n;i++)
				st[i][k] = max(st[i][k - 1] , st[i + (1 << (k - 1))][k - 1]);
		}
		inline int query(int l , int r){
			if(l > r) return 0;
			const int le = lg[r - l + 1];
			return max(st[l][le] , st[r - (1 << le) + 1][le]);
		}
	}ZBJ;

	struct Seg {
		int tr[1600005] , tag[1600005];

		inline void pushdown(int p){
			if(tag[p]){
				tr[p << 1] = tr[p << 1 | 1] = tag[p];
				tag[p << 1] = tag[p << 1 | 1] = tag[p];
				tag[p] = 0;
			}
		}

		void upd(int p , int l , int r , int x , int y , int k){
			if(l > y || r < x) return ;
			if(l >= x && r <= y){ tr[p] = tag[p] = k; return ; }
			int mid = (l + r) >> 1; pushdown(p);
			upd(p << 1 , l , mid , x , y , k);
			upd(p << 1 | 1 , mid + 1 , r , x , y , k);
		}
	
		int query(int p , int l , int r , int x){
			if(l == r) return tr[p];
			int mid = (l + r) >> 1; pushdown(p);
			if(x <= mid) return query(p << 1 , l , mid , x);
			return query(p << 1 | 1 , mid + 1 , r , x);
		}
	}LYW;

	inline void init(){ kkk(); dfs1(1 , 0); dfs2(1 , 1); ZBJ.init(); }

	inline int getmax(int x , int y){
		int ret = 0;
		while(top[x] != top[y]){
			if(dep[top[x]] < dep[top[y]]) swap(x , y);
			ret = max(ret , ZBJ.query(id[top[x]] , id[x]));
			x = fa[top[x]];
		}
		if(dep[x] < dep[y]) swap(x , y);
		ret = max(ret , ZBJ.query(id[y] + 1 , id[x]));
		return ret;
	}

	inline void tuiping(int x , int y , int k){
		while(top[x] != top[y]){
			if(dep[top[x]] < dep[top[y]]) swap(x , y);
			LYW.upd(1 , 1 , n , id[top[x]] , id[x] , k);
			x = fa[top[x]];
		}
		if(dep[x] < dep[y]) swap(x , y);
		LYW.upd(1 , 1 , n , id[y] + 1 , id[x] , k);
	}

	inline int solve(int x , int y){
		if(dep[x] < dep[y]) swap(x , y);
		return LYW.query(1 , 1 , n , id[x]);
	}
}

int main(void){
	scanf("%d%d" , &n , &m);
	for(int i = 1;i <= m;i++) scanf("%d%d%d" , &eee[i].u , &eee[i].v , &eee[i].w) , eee[i].id = i;
	shupo::init();
	for(int i = 1;i <= m;i++) if(!tree_bian[i]){
		ans[eee[i].id] = shupo::getmax(eee[i].u , eee[i].v);
	}
	for(int i = m;i >= 1;i--) if(!tree_bian[i]) shupo::tuiping(eee[i].u , eee[i].v , eee[i].w);
	for(int i = 1;i <= m;i++) if(tree_bian[i]) ans[eee[i].id] = shupo::solve(eee[i].u , eee[i].v);
	for(int i = 1;i <= m;i++) printf("%d\n" , (ans[i] == 0? 1000000000 : ans[i]));
}
```
::::
