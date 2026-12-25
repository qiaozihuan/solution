# Splay 做法

把每个出现过的坐标都当做是一个集合，即停留在这个位置的鸟的集合，发现本题需要进行这样的操作：

1. 把一个元素从一个集合移到另一个集合（也就是删除和插入）
2. 维护一个元素的“士气值”的历史最大值以及“团结值”的历史最大值。

集合中插入一个元素 $x$ 时，只需知道插入前的“威武值”最大值和集合大小即可更新 $x$ 的两个信息。但集合的其它元素仍需要用上面两个值更新，想到 splay 中插入完后 $x$ 在**根节点**的位置，又想到线段树中可以由**父节点向下打延迟标记**来更新大块区间，于是就想到把此时的集合大小以及 $x$ 的“威武值”作为延迟标记先存着，不影响复杂度。

由于不同的鸟可以有一样的“威武值”。如果用“威武值”作为键值，首先难通过键值找到所有对应的鸟，其次不同时间进来的的鸟都存在同一个节点里，而节点存的延迟标记只是想给插入时就已经在的鸟更新而已，这样行不通。

所以可以把**鸟的编号作为键值**，这样一个节点对应一只鸟，更新整个集合时后来再加入的节点也不影响。插入一个数时先 splay 到树根，用延迟标记即可完成更新整棵树，此时树中还差根节点没更新，集合大小本来就有，而维护集合“威武值”的最大值怎么做呢？再放个 `multiset` 解决。

# 代码

建多棵树时可以共用同一份数组，每棵树有自己的根。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 4e5+5; 

int n, m, cnt, w[N], b[N], ans[N], Ans[N];
int tot, fa[N], sz[N], vl[N], stg[N], vtg[N], ch[N][3];
map<pair<int, int>, int> mp;

void update(int &x, int y) { // x = max(x, y);
	if (y > x) x = y;
}
int get(int x, int y) { // 给出一个坐标对应的数
	pair<int, int> pr = make_pair(x, y);
	if (mp.find(pr) == mp.end()) mp[pr] = ++cnt;
	return mp[pr]; 
}

struct Splay{
	int rt; multiset<int> s; 
	
	int  judge(int x) {return x == ch[fa[x]][1];}
	void renew(int x) {sz[x] = sz[ch[x][0]]+sz[ch[x][1]]+1;}
	void clear(int x) {fa[x]=sz[x]=vl[x]=stg[x]=vtg[x]=ch[x][0]=ch[x][1] = 0;}
	
	int  newnode(int val) {vl[++tot] = val; sz[tot] = 1; return tot;}
	void connect(int x, int y, int o) {
		if (x) fa[x] = y;
		if (y) ch[y][o] = x, renew(y);
	}

	void Spread(int x, int *tag, int *arr) {
		if (tag[x]) {
			int lx = ch[x][0], rx = ch[x][1];
			if (lx) 
				update(arr[vl[lx]], tag[x]),
				update(tag[lx], tag[x]);
			if (rx)
				update(arr[vl[rx]], tag[x]),
				update(tag[rx], tag[x]);
			tag[x] = 0;
		}
	}
	void spread(int x) {
		Spread(x, vtg, ans);
		Spread(x, stg, Ans);
	}
	
	void rotate(int x) { 
		int y = fa[x], z = fa[y], o = judge(x), O = judge(y);
		connect(ch[x][o^1], y, o);
		connect(y, x, o^1);
		connect(x, z, O);
	}
	void splay(int x) {
		// splay 是从下往上走，此时标记未下传
		stack<int>  s;
		for (int f = x; f; s.push(f), f = fa[f]);
		while(s.size()) spread(s.top()), s.pop(); 
		for (int f = fa[x]; f = fa[x], f; rotate(x))
			if (fa[f]) rotate(judge(x) == judge(f) ? f: x);
		rt = x;
	}
	
	int find(int val) { // 找到编号为 val 的节点并 splay 到根 
		int x = rt; 
		while (x && val != vl[x]) 
			spread(x), x = ch[x][val > vl[x]];
		if (x) splay(x);
		return x;
	}
	int pre() {
		int x = ch[rt][0];
		while (ch[x][1]) 
			spread(x), x = ch[x][1];
		splay(x);			
		return x; 
	}
	void insert(int val) {
		if (sz[rt]) 
			update(ans[val], *(--s.end())),
			update(Ans[val], sz[rt]);
		s.insert(w[val]);
		// 编号一定不同，插入就简单了，二分查找到空位就行了 
		int x = rt, f = 0; 
		if (!rt) return (void)(rt = newnode(val));
		while (x) {
			spread(x); f = x; 
			x = ch[x][val > vl[x]];			
		}
		x = newnode(val);
		connect(x, f, val > vl[f]);
		splay(x);
		// 延迟标记
		stg[x] = max(stg[x], sz[x]-1); 
		vtg[x] = max(vtg[x], w[val]);
	}
	void erase(int val) {
		s.erase(s.find(w[val]));
		
		int x = find(val), y;
		spread(x);
		if (!ch[x][0] && !ch[x][1]) 
			rt = 0;
		else if (!ch[x][0] || !ch[x][1]) // 这个地方一定要把 fa[rt] 清空 ！！否则后面rotate会错
			rt = ch[x][0] + ch[x][1], fa[rt] = 0;
		else // x 的前驱 splay 到根时，x 只剩下右儿子 
			y = pre(), connect(ch[x][1], y, 1);
		clear(x);
	}
}T[N];
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for (int i = 1, x, y; i <= n; i++) {
		cin >> w[i] >> x >> y; 
		b[i] = get(x, y); // bi 存着第 i 只鸟在哪个 splay树（坐标）上。
		T[b[i]].insert(i);
	} 
	cin >> m;
	for (int i = 1, u, x, y; i <= m; i++) {
		cin >> u >> x >> y;
		T[b[u]].erase(u);
		b[u] = get(x, y);
		T[b[u]].insert(u);
	}
	for (int i = 1; i <= n; i++) {
		T[b[i]].find(i);
		cout << (long long)ans[i]*Ans[i] << '\n';
	}
	return 0;
}
```
