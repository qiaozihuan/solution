# 背景

第一次写的时候用的线段树常规做法，由于过于复杂写挂了……
第二次写用了线段树分治求图的连通性，写对了。

# 前置芝士🧀

- [线段树分治](https://www.cnblogs.com/Golb/articles/18142070)
- 可撤销并查集

# 分析

题目中给出一个图，要求可以增边、删边并求两个点的连通性。
这不就是动态图求连通性吗，可以想到的一个算法就是线段树分治。

# 具体做法

题目给了我们坐标，~~可是我们不需要坐标啊~~，于是可以给每一个坐标分配一个编号，方便线段树分治操作。

将所有的操作都离线下来，对时间建立线段树，将每一条边的加入时间和删除时间加入线段树中。

对线段树进行 dfs ，用可撤销并查集维护连通性，在此过程中离线记录答案，可因为我们搜索时本来就是按时间顺序搜的，因此早出现的询问必定早计算，这是算完直接输出就不用记录啦～

# 代码
```cpp
#include <iostream>
#include <cstring>
#include <stack>
#include <unordered_map>
#include <vector>
#include <algorithm>

using namespace std;

const int N = 2e5+2;
const int M = 3e5+1;
int ID[3][N];	//给坐标分配的编号
class DSU{	//可撤销并查集：其实就是把操作塞到栈里
private:
	int fa[N];
	int dep[N];
	stack<pair<int, int> >sta;
public:
	inline int size(){
		return sta.size();
	}
	inline void init(int n){
		for(int i = 1; i <= n; i++)
			fa[i] = i, dep[i] = 0;
		while(!sta.empty())
			sta.pop();
	}
	inline int find(int x){
		if(fa[x] == x)
			return x;
		return find(fa[x]);
	}
	inline bool check(int x, int y){
		return find(x) == find(y);
	}
	inline void join(int x, int y){
		x = find(x);
		y = find(y);
		if(x == y)
			return;	
		if(dep[x] > dep[y])
			swap(x, y);
		if(dep[x] == dep[y])
			dep[y]++;
		fa[x] = y;
		sta.push(make_pair(x, y));
	}
	inline void undo(int x){	//撤销到x个节点
		while(sta.size() > x){
			int x = sta.top().first;
			int y = sta.top().second;
			sta.pop();
			if(dep[y] == dep[x]+1)
				dep[y]--;
			fa[x] = x;
		}
	}
};
DSU UN;
typedef struct{
	int tp;
	int x, y;
	inline bool get(){	//操作的输入
		string s;
		cin >> s;
		if(s[0] == 'E')
			return false;
		if(s[0] == 'C')
			tp = 0;
		if(s[0] == 'O')
			tp = 1;
		if(s[0] == 'A')
			tp = 2;
		int r, c;
		scanf("%d%d", &r, &c);
		x = ID[r][c];
		scanf("%d%d", &r, &c);
		y = ID[r][c];
		return true;
	}
}OPT;
OPT a[N];
bool ans[N];
vector<OPT>tree[N<<2];	//线段树
inline int lchild(int x){return x<<1;}
inline int rchild(int x){return x<<1|1;}
inline void modify(int p, int pl, int pr, int l, int r, int x){
	if(pl >= l && pr <= r){
		tree[p].push_back(a[x]);
		return;
	}
	int mid = (pl+pr) >> 1;
	if(mid >= l)
		modify(lchild(p), pl, mid, l, r, x);
	if(mid < r)
		modify(rchild(p), mid+1, pr, l, r, x);
	return;
}
inline void dfs(int p, int pl, int pr){
	int tmp = UN.size();
	for(auto i : tree[p])
		UN.join(i.x, i.y);	//连边
	if(pl == pr){
		if(a[pl].tp == 2)
			puts(UN.check(a[pl].x, a[pl].y) ? "Y" : "N");
		UN.undo(tmp); 
		return;
	}
	int mid = (pl+pr) >> 1;
	dfs(lchild(p), pl, mid);
	dfs(rchild(p), mid+1, pr);
	UN.undo(tmp);
	return;
}
unordered_map<int, int>st[N];	//建边时间
unordered_map<int, int>lst[N];	//删边时间
int main(){
	int n;
	scanf("%d", &n);
	UN.init(2*n);
	int cnt = 0;
	for(int i = 1; i <= 2; i++)
		for(int j = 1; j <= n; j++)
			ID[i][j] = ++cnt;
	cnt = 0;
	while(a[++cnt].get());	//输入
	cnt--;
	for(int i = 1; i <= cnt; i++){
		if(a[i].tp == 0 && st[a[i].x][a[i].y]){
			modify(1, 1, cnt, st[a[i].x][a[i].y], i-1, i);
			st[a[i].x][a[i].y] = st[a[i].y][a[i].x] = 0;
		}
		if(a[i].tp == 1 && !st[a[i].x][a[i].y]){
			st[a[i].x][a[i].y] = st[a[i].y][a[i].x] = i;
			lst[a[i].x][a[i].y] = lst[a[i].x][a[i].y] = i;
		}
	}
	//把没有被删除的边也塞进线段树
	for(int i = 1; i <= cnt; i++)
		if(st[a[i].x][a[i].y] && a[i].tp == 1){
			st[a[i].x][a[i].y] = st[a[i].y][a[i].x] = 0;
			modify(1, 1, cnt, lst[a[i].x][a[i].y], cnt, i);
		}
	//遍历线段树
	dfs(1, 1, cnt);
	return 0;
}
```
