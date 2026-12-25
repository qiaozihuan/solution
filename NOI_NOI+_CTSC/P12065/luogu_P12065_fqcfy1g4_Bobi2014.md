这是一道~~可癌的~~数据结构题。

### 前置知识

- [KD-Tree](https://oi.wiki/ds/kdt/)

### 思路

考虑每个节点维护 $x$ 和 $y$ 的最小值和最大值以及节点下的点的个数：

```cpp
struct node{
	int l,r,x,y,ax,ay,bx,by,siz;
} tri[N << 1];
void pushup(int p){
	tri[p].ax = tri[p].bx = tri[p].x;
	tri[p].ay = tri[p].by = tri[p].y;
	tri[p].siz = 1;
	if(tri[p].l != 0){
		tri[p].ax = min(tri[p].ax,tri[tri[p].l].ax);
		tri[p].ay = min(tri[p].ay,tri[tri[p].l].ay);
		tri[p].bx = max(tri[p].bx,tri[tri[p].l].bx);
		tri[p].by = max(tri[p].by,tri[tri[p].l].by);
		tri[p].siz += tri[tri[p].l].siz;
	}
	if(tri[p].r != 0){
		tri[p].ax = min(tri[p].ax,tri[tri[p].r].ax);
		tri[p].ay = min(tri[p].ay,tri[tri[p].r].ay);
		tri[p].bx = max(tri[p].bx,tri[tri[p].r].bx);
		tri[p].by = max(tri[p].by,tri[tri[p].r].by);
		tri[p].siz += tri[tri[p].r].siz;
	}
}
```

然后建树的时候使用螺旋建树，即一次按照 $x$，下一次按照 $y$：

```cpp
char mode;
struct point{
	int x,y;
	bool operator < (const point &opt) const {
		if(mode == 'x'){
			return x < opt.x;
		}else{
			return y < opt.y;
		}
	}
} nodes[N];
int build(int l,int r,int dep){
	if(l > r){
		return 0;
	}
	int mid = (l + r) >> 1;
	mode = (dep & 1) ? 'y' : 'x';
	nth_element(nodes + l,nodes + mid,nodes + r + 1);
	int p = new_node(nodes[mid].x,nodes[mid].y);
	tri[p].l = build(l,mid - 1,dep + 1);
	tri[p].r = build(mid + 1,r,dep + 1);
	pushup(p);
	return p;
}
```

这道题因为需要插入节点，所以需要优化树的结构，所以我们加上节点的回收池：

```cpp
int tot,cnt,root;
queue<int> q;
int new_node(int x,int y){
	int p = 0;
	if(q.empty() == true){
		p = ++tot;
	}else{
		p = q.front();
		q.pop();
	}
	tri[p].ax = tri[p].bx = tri[p].x = x;
	tri[p].ay = tri[p].by = tri[p].y = y;
	tri[p].siz = 1;
	tri[p].l = tri[p].r = 0;
	return p;
}
```

这个函数是负责优化树的结构的，作用是按照前序顺序将每个点存下来：

```cpp
void dfs(int p){
	if(p == 0){
		return;
	}
	q.push(p);
	nodes[++ cnt].x = tri[p].x;
	nodes[cnt].y = tri[p].y;
	dfs(tri[p].l);
	dfs(tri[p].r);
}
```

插入也非常简单，就是每次根据当前层数是负责 $x$ 还是负责 $y$ 的插入，如果树过于不平衡了，就重构一次：

```cpp
void check(int &p,int dep){
	if(tri[tri[p].l].siz > (double)(tri[p].siz) * 0.75 or tri[tri[p].r].siz > (double)(tri[p].siz) * 0.75){
		cnt = 0;
		dfs(p);
		p = build(1,cnt,dep);
	}
}
int insert(int p,int x,int y,int dep){
	if(p == 0){
		return new_node(x,y);
	}
	int &nxt = (dep & 1) ? ((y < tri[p].y) ? tri[p].l : tri[p].r) : ((x < tri[p].x) ? tri[p].l : tri[p].r);
	nxt = insert(nxt,x,y,dep + 1);
	pushup(p);
	check(p,dep);
	return p;
}
```

这几个函数分别是计算两点距离、节点上的点和查询点的距离以及子树和查询点最短的距离的：

```cpp
ll get_dis(int ax,int ay,int bx,int by){
	if(K == 1){
		return abs(ax - bx) + abs(ay - by);
	}else{
		return P((ll)(ax - bx)) + P((ll)(ay - by));
	}
}
ll get_dis(int p,int x,int y){
	return get_dis(tri[p].x,tri[p].y,x,y);
}
ll get_tri_dis(int p,int x,int y){
	ll res = 0;
	if(tri[p].ax <= x and x <= tri[p].bx){
		res += 0;
	}else{
		res += min(get_dis(tri[p].ax,0,x,0),get_dis(tri[p].bx,0,x,0));
	}
	if(tri[p].ay <= y and y <= tri[p].by){
		res += 0;
	}else{
		res += min(get_dis(0,tri[p].ay,0,y),get_dis(0,tri[p].by,0,y));
	}
	return res;
}
```

接下来就是跟普通 kd 树不一样的地方了，答案需要用 `multiset` 存储，如果当前树的距离最小值比 `multiset` 的最大值还大，那么就跳过，否则就往下递归找答案：

```cpp
void query(int p){
	if(p == 0){
		return;
	}
	if(ans.size() == P and get_tri_dis(p,x,y) >= *ans.rbegin()){
		return;
	}
	ll dis = get_dis(p,x,y);
	if(ans.size() < P){
		ans.insert(dis);
	}else if(dis < *ans.rbegin()){
		ans.erase(-- ans.end());
		ans.insert(dis);
	}
	if(get_tri_dis(tri[p].l,x,y) < get_tri_dis(tri[p].r,x,y)){
		query(tri[p].l);
		query(tri[p].r);
	}else{
		query(tri[p].r);
		query(tri[p].l);
	}
}
```

接下来就做完了。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define ll long long
#define N 100005
#define P(x) (x * x)
using namespace std;
char mode;
struct point{
	int x,y;
	bool operator < (const point &opt) const {
		if(mode == 'x'){
			return x < opt.x;
		}else{
			return y < opt.y;
		}
	}
} nodes[N];
int n,Q,K,P,x,y;
multiset<ll> ans;
namespace KD_Tree{
	int tot,cnt,root;
	queue<int> q;
	struct node{
		int l,r,x,y,ax,ay,bx,by,siz;
	} tri[N << 1];
	int new_node(int x,int y){
		int p = 0;
		if(q.empty() == true){
			p = ++tot;
		}else{
			p = q.front();
			q.pop();
		}
		tri[p].ax = tri[p].bx = tri[p].x = x;
		tri[p].ay = tri[p].by = tri[p].y = y;
		tri[p].siz = 1;
		tri[p].l = tri[p].r = 0;
		return p;
	}
	void pushup(int p){
		tri[p].ax = tri[p].bx = tri[p].x;
		tri[p].ay = tri[p].by = tri[p].y;
		tri[p].siz = 1;
		if(tri[p].l != 0){
			tri[p].ax = min(tri[p].ax,tri[tri[p].l].ax);
			tri[p].ay = min(tri[p].ay,tri[tri[p].l].ay);
			tri[p].bx = max(tri[p].bx,tri[tri[p].l].bx);
			tri[p].by = max(tri[p].by,tri[tri[p].l].by);
			tri[p].siz += tri[tri[p].l].siz;
		}
		if(tri[p].r != 0){
			tri[p].ax = min(tri[p].ax,tri[tri[p].r].ax);
			tri[p].ay = min(tri[p].ay,tri[tri[p].r].ay);
			tri[p].bx = max(tri[p].bx,tri[tri[p].r].bx);
			tri[p].by = max(tri[p].by,tri[tri[p].r].by);
			tri[p].siz += tri[tri[p].r].siz;
		}
	}
	int build(int l,int r,int dep){
		if(l > r){
			return 0;
		}
		int mid = (l + r) >> 1;
		mode = (dep & 1) ? 'y' : 'x';
		nth_element(nodes + l,nodes + mid,nodes + r + 1);
		int p = new_node(nodes[mid].x,nodes[mid].y);
		tri[p].l = build(l,mid - 1,dep + 1);
		tri[p].r = build(mid + 1,r,dep + 1);
		pushup(p);
		return p;
	}
	void dfs(int p){
		if(p == 0){
			return;
		}
		q.push(p);
		nodes[++ cnt].x = tri[p].x;
		nodes[cnt].y = tri[p].y;
		dfs(tri[p].l);
		dfs(tri[p].r);
	}
	void check(int &p,int dep){
		if(tri[tri[p].l].siz > (double)(tri[p].siz) * 0.75 or tri[tri[p].r].siz > (double)(tri[p].siz) * 0.75){
			cnt = 0;
			dfs(p);
			p = build(1,cnt,dep);
		}
	}
	int insert(int p,int x,int y,int dep){
		if(p == 0){
			return new_node(x,y);
		}
		int &nxt = (dep & 1) ? ((y < tri[p].y) ? tri[p].l : tri[p].r) : ((x < tri[p].x) ? tri[p].l : tri[p].r);
		nxt = insert(nxt,x,y,dep + 1);
		pushup(p);
		check(p,dep);
		return p;
	}
	ll get_dis(int ax,int ay,int bx,int by){
		if(K == 1){
			return abs(ax - bx) + abs(ay - by);
		}else{
			return P((ll)(ax - bx)) + P((ll)(ay - by));
		}
	}
	ll get_dis(int p,int x,int y){
		return get_dis(tri[p].x,tri[p].y,x,y);
	}
	ll get_tri_dis(int p,int x,int y){
		ll res = 0;
		if(tri[p].ax <= x and x <= tri[p].bx){
			res += 0;
		}else{
			res += min(get_dis(tri[p].ax,0,x,0),get_dis(tri[p].bx,0,x,0));
		}
		if(tri[p].ay <= y and y <= tri[p].by){
			res += 0;
		}else{
			res += min(get_dis(0,tri[p].ay,0,y),get_dis(0,tri[p].by,0,y));
		}
		return res;
	}
	void query(int p){
		if(p == 0){
			return;
		}
		if(ans.size() == P and get_tri_dis(p,x,y) >= *ans.rbegin()){
			return;
		}
		ll dis = get_dis(p,x,y);
		if(ans.size() < P){
			ans.insert(dis);
		}else if(dis < *ans.rbegin()){
			ans.erase(-- ans.end());
			ans.insert(dis);
		}
		if(get_tri_dis(tri[p].l,x,y) < get_tri_dis(tri[p].r,x,y)){
			query(tri[p].l);
			query(tri[p].r);
		}else{
			query(tri[p].r);
			query(tri[p].l);
		}
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> Q >> K >> P;
	for(int i = 1;i <= n;i ++){
		cin >> nodes[i].x >> nodes[i].y;
	}
	KD_Tree::root = KD_Tree::build(1,n,0);
	while(Q --){
		char opt;
		cin >> opt;
		if(opt == 'A'){
			int x,y;
			cin >> x >> y;
			KD_Tree::root = KD_Tree::insert(KD_Tree::root,x,y,0);
		}else{
			cin >> x >> y;
			ans.clear();
			KD_Tree::query(KD_Tree::root);
			for(ll i : ans){
				if(K == 1){
					cout << fixed << setprecision(4) << (double)(i) << " ";
				}else{
					cout << fixed << setprecision(4) << sqrt((double)(i)) << " ";
				}
			}
			cout << "\n";
		}
	}
	return 0;
}
```
