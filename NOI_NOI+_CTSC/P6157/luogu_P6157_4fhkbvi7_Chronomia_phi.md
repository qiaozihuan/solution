##### 摘要：树链剖分 + 线段树 + multiset

~~确实是有趣的游戏，朋友说我脸红红的，可能是害羞了。~~

## 题意转化
初看题目要求的 $w_x\bmod w_y$ 最大，有点摸不着头脑。我们思考如下转化。    
- 先思考，如果已经选定两个点权，怎么让这个值最大？  
由于余数一定小于被除数，显然应该用小数去模大数。  
- 再思考，应该如何选定这两个数？  
显然，应该使用范围内的严格次大值去模最大值。因此最终答案就是严格次大值。 

那么，转化后 $opt = 1$ 时的操作问题就变成了这样：  
1. 链上部分   
   选取给定链上点权的严格次大值作为 $suma$，且本次操作中点权为最大值和次大值的两点标记为选过。
2. 树上部分  
   在本次操作里整棵树上没选过的点中，选取点权的严格次大值作为 $sumb$。

输出 $suma$ 与 $sumb$。  
*注：若链上不存在严格次大值，则只输出 $-1$。*

## 思路
经过转化后，思路其实也很明晰了。  
总体而言，我们使用树链剖分和线段树维护链上最大值和次大值，并使用 multiset 树上最大值和次大值即可。

##### 修改
线段树上递归到单点修改值，再 pushup 即可。  
multiset 删除旧值增加新值。  
（注意是增加 $y$ 不是改为 $y$。）
##### 查询
对于链上的部分，每次树链剖分跳链找 lca 并配合线段树上查询即可。  
（注意要判断最大值和次大值是否相等。）

对于树上的部分，使用 multiset 维护。  
即排序后，multiset 中删除链上部分中维护出的最大值和次大值，然后再取出严格次大值作为答案即可。

## 代码
```cpp
#include<bits/stdc++.h>

using namespace std;

const int N = 1e5 + 10;
const int INF = 1e9 + 10;
int n, c[N], qs;
vector<int> mp[N];

int dep[N], fa[N], siz[N], son[N]; //树链剖分部分
int top[N], w[N], idx[N], cnt = 0;

struct Tree{
	int l, r, ma, se; //ma:最大值 se:次大值 
}tr[N << 2];
int ax1, ax2, bx1, bx2; //A B分别选的数（链、树上分别的最大值和次大值） 

multiset<int, greater<int> > s; //降序

bool cmp(int z1, int z2){
	return z1 > z2;
}

inline void dfs1(int x, int d, int f){ //树链剖分部分 
	dep[x] = d, fa[x] = f;
	siz[x] = 1; int maxson = -1;
	for(int i = 0; i < mp[x].size(); i++){
		int y = mp[x][i];
		if(y == f) continue ;
		dfs1(y, d + 1, x);
		siz[x] += siz[y];
		if(siz[y] > maxson){
			son[x] = y;
			maxson = siz[y];
		}
	}
}
inline void dfs2(int x, int topf){
	top[x] = topf;
	idx[x] = ++cnt, w[cnt] = c[x];
	if(!son[x]) return ;
	dfs2(son[x], topf);
	for(int i = 0; i < mp[x].size(); i++){
		int y = mp[x][i];
		if(y == fa[x] || y == son[x]) continue ;
		dfs2(y, y);
	}
}

inline void pushup(int id){ //此处写法十分诡异，可参考其余大佬的高级代码 
	int ls = id << 1, rs = id << 1 | 1;
	int z[10];
	z[1] = tr[ls].ma, z[2] = tr[rs].ma;
	z[3] = tr[ls].se, z[4] = tr[rs].se;
	sort(z + 1, z + 5, cmp); //把左右儿子分别的最大和次大值放在一堆降序排序 
	tr[id].ma = z[1]; //ma必然为最大的那个 
	if(z[2] != z[1]) tr[id].se = z[2]; //se则取不同于ma的最大，否则为-1 
	else if(z[3] != z[1]) tr[id].se = z[3];
	else if(z[4] != z[1]) tr[id].se = z[4];
	else tr[id].se = -1;
}
inline void tree_build(int id, int l, int r){
	tr[id].l = l, tr[id].r = r;
	if(l == r){
		tr[id].ma = w[l];
		tr[id].se = -1;
		return ;
	}
	int ls = id << 1, rs = id << 1 | 1;
	int mid = (l + r) >> 1;
	tree_build(ls, l, mid);
	tree_build(rs, mid + 1, r);
	pushup(id);
}
inline void tree_add(int id, int x, int k){ //修改部分 
	if(tr[id].l == x && tr[id].r == x){
		tr[id].ma += k;
		return ;
	}
	int ls = id << 1, rs = id << 1 | 1;
	int mid = (tr[id].l + tr[id].r) >> 1;
	if(x <= mid) tree_add(ls, x, k);
	if(x > mid) tree_add(rs, x, k);
	pushup(id);
}
inline void tree_ask(int id, int l, int r){ //查询A 
	if(l <= tr[id].l && r >= tr[id].r){
		int ma = tr[id].ma, se = tr[id].se;
		
		//分情况讨论 
		if(ma > ax1){ 
			ax2 = max(ax1, se);
			ax1 = ma;
		}
		else if(ma == ax1){
			ax2 = max(ax2, se);
		}
		else if(ma < ax1){
			ax2 = max(ax2, ma);
		}
		return ;
	}
	int ls = id << 1, rs = id << 1 | 1;
	int mid = (tr[id].l + tr[id].r) >> 1;
	if(l <= mid) tree_ask(ls, l, r);
	if(r > mid) tree_ask(rs, l, r);
}
inline int lca_ask(int x, int y){ //求lca并查询A 
	while(top[x] != top[y]){
		if(dep[top[x]] < dep[top[y]]) swap(x, y);
		tree_ask(1, idx[top[x]], idx[x]);
		x = fa[top[x]];
	}
	if(dep[x] > dep[y]) swap(x, y);
	tree_ask(1, idx[x], idx[y]);
	return ax2;
}
inline int mul_ask(){ //查询B 
	s.erase(s.find(ax1)); s.erase(s.find(ax2)); //先删除选过的 
	bx1 = *s.begin();
	bx2 = *s.upper_bound(bx1); //选取严格次大值 
	s.insert(ax1); s.insert(ax2); //把删除的加回去，以免下一次操作时漏掉可选点 
	return bx2;
}

int main(){
	
	scanf("%d", &n);
	for(int i = 1; i <= n - 1; i++){
		int ai, bi;
		scanf("%d%d", &ai, &bi);
		mp[ai].push_back(bi);
		mp[bi].push_back(ai); 
	}
	for(int i = 1; i <= n; i++){
		scanf("%d", &c[i]);
		s.insert(c[i]);
	} //插入multiset
	
	dfs1(1, 0, 0); dfs2(1, 1); //树链剖分
	tree_build(1, 1, n); //建线段树
	
	scanf("%d", &qs);
	for(int i = 1; i <= qs; i++){
		int opt, xi, yi;
		scanf("%d%d%d", &opt, &xi, &yi);
		if(opt == 0){ //修改 
			s.erase(s.find(w[idx[xi]]));
			tree_add(1, idx[xi], yi);
			w[idx[xi]] += yi; s.insert(w[idx[xi]]);
		}
		else if(opt == 1){ //查询 
			int suma, sumb;
			ax1 = ax2 = -1; bx1 = bx2 = -1; 
			suma = lca_ask(xi, yi);
			if(suma == -1){
				printf("%d\n", suma);
				continue ;
			}
			sumb = mul_ask();
			printf("%d %d\n", suma, sumb);
		}
	}
	
	return 0;
}
```
