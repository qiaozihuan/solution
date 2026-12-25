## 写在前面

这是本蒟蒻的第一篇题解，本文可能更像是一份二维线段树学习笔记，难免会有一些错漏之处，希望各位耐心指出。\
[我的博客](https://www.cnblogs.com/iamsh/articles/19065500)

## 题目大意

在二维平面上进行两种操作：

- 修改某一点的值
- 查询某一矩形内点值的 $\gcd$

## 解题思路

题目要求实现单点修改区间查询，且是在二维平面上进行操作，因此我们很快想到可以使用二维线段树来实现。

### 四叉树

众所周知，线段树的核心思想是分治，将每个区间分割成更小区间，计算后依次合并。\
普通线段树的节点的两个儿子分别表示它的左区间和右区间。同理，二维线段树有四个儿子，分别代表它的左上、左下、右上、右下矩形，修改和查询也基本和普通线段树相同。\
于是我们可以写出以下代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 5e5 + 5;
int n,m,q;
namespace SgT {
#define luson tr[p].lus
#define ldson tr[p].lds
#define ruson tr[p].rus
#define rdson tr[p].rds
#define mx ((lx + rx) >> 1)
#define my ((ly + ry) >> 1)
#define int unsigned int
	int qlx,qrx,qly,qry,qx,qy;
	ll val;
	int tot,rt;
	struct node {
		int lus,lds,rus,rds;//四个儿子
		ll val;//当前节点的值
		node(ll x = 0) {
			val = x,lus = lds = rus = rds = 0;
		}
		void calc(const node &x) {
			val = __gcd(val,x.val);
		}
	} tr[1 << 23];
	int new_node() { 
		return ++ tot;
	}
	void change(int &p,int lx,int rx,int ly,int ry) {
		if(!p) p = new_node();//动态开点
		//找到对应节点就赋值
		if(lx == rx && ly == ry) return tr[p].val = val,void(0);
		//否则继续分割矩形
		if(qx <= mx && qy <= my) change(luson,lx,mx,ly,my);
		if(qx <= mx && qy >  my) change(ldson,lx,mx,my + 1,ry);
		if(qx >  mx && qy <= my) change(ruson,mx + 1,rx,ly,my);
		if(qx >  mx && qy >  my) change(rdson,mx + 1,rx,my + 1,ry);
		//节点合并
		tr[p].val = tr[luson].val,tr[p].calc(tr[ldson]);
		tr[p].calc(tr[ruson]),tr[p].calc(tr[rdson]);
	}
	node query(int p,int lx,int rx,int ly,int ry) {
		if(!p) return node(0);
		if(lx >= qlx && rx <= qrx && ly >= qly && ry <= qry) return tr[p];
		node ans;
		//分割查询和合并
		if(qlx <= mx && qly <= my) ans.calc(query(luson,lx,mx,ly,my));
		if(qlx <= mx && qry >  my) ans.calc(query(ldson,lx,mx,my + 1,ry));
		if(qrx >  mx && qly <= my) ans.calc(query(ruson,mx + 1,rx,ly,my));
		if(qrx >  mx && qry >  my) ans.calc(query(rdson,mx + 1,rx,my + 1,ry));
		return ans;
	}
	void change(int x,int y,ll v) {
		qx = x,qy = y,val = v;
		// 为了便于分割矩形，我们选择使用边长为 2 的幂的正方形区域（长宽相等）
		change(rt,1,1 << 30,1,1 << 30);
	} 
	ll query(int lx,int ly,int rx,int ry) {
		if(lx > rx) swap(lx,rx);
		if(ly > ry) swap(ly,ry);
		qlx = lx,qrx = rx,qly = ly,qry = ry;
		return query(rt,1,1 << 30,1,1 << 30).val;
	}
#undef luson
#undef ldson
#undef ruson
#undef rdson
#undef mx
#undef my
#undef int
};
using SgT::change;
using SgT::query;
void solve() {
	cin >> n >> m >> q;
	while(q --) {
		int op;cin >> op;
		if(op == 1) {
			int x,y;ll val;
			cin >> x >> y >> val;
			change(++ x,++ y,val);
		}
		else {
			int lx,ly,rx,ry;
			cin >> lx >> ly >> rx >> ry;
			cout << query(++ lx,++ ly,++ rx,++ ry) << "\n";
		}
	}
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	solve();
	return 0;
}
```

然而提交后，我们发现该代码只能获得 [10pts](https://www.luogu.com.cn/record/233226004)。\
原因在于该代码的分治优化实际上是“假” 的，考虑构造以下测试数据：

```
1 1 1 1
1 1 2 1
1 1 3 1
...
1 1 100000 1
2 1 1 1 100000
2 1 1 1 100000
2 1 1 1 100000
...
```

分析发现，该代码每次进行查询时，看似可以只分裂纵坐标，像普通线段树一样查询，但实际上，由于横坐标均为 $1$，每次都需要将矩形分割成 $1 \times 1$ 的小矩形后再依次合并起来，这样查询的时间复杂度就退化成了 $O(n)$！（~~偷懒是没用滴~~）

### 树套树

考虑对于每一列，我们都使用一棵线段树（内层线段树）来维护该列每行的值。修改时找到那一列对应的位置修改，时间复杂度是 $O(\log n)$。但修改时，我们如果枚举每一列再分别计算，那么时间复杂度是 $O(n \log n)$，无法接受。\
于是我们试图优化查询的方式。我们发现，如果再使用一棵线段树（外层线段树）维护每列，其每个节点都是我们上面提到的内层线段树，外层线段树的节点合并就是内层线段树合并，那么时间复杂度就能够大大降低！\
但是，我们不能真的用线段树合并来实现，否则每次修改，我们都需要进行 $\log$ 次线段树合并，时间复杂度又退化成了 $O(n \log n)$\
此时我们可以注意到，每次修改时，只有外侧线段树上到从根到横坐标对应点路径上的 $\log$ 棵内层线段树上从根到纵坐标对应点路径上的 $\log$ 个节点，一共 $\log^2$ 个节点需要修改。有点复杂，让我们画图看看：![](https://cdn.luogu.com.cn/upload/image_hosting/a79ul3b6.png)图中修改了 $(2,3)$ 位置的点，红色节点即为需要修改的节点。\
于是，我们可以愉快地通过本题了。

```cpp
#include<bits/stdc++.h>
#define lson tr[p].ls
#define rson tr[p].rs
#define mid ((l + r) >> 1)
using namespace std;
typedef long long ll;
const int N = 5e5 + 5;
const int T = 1e7 + 5;
int n,m,q;
array<ll,5> qy[N]; // 查询
int tot; // 当前已使用节点数
struct node { // 线段树的节点
	int ls,rs;ll val;
	node(ll x = 0) {
		val = x,ls = rs = 0;
	}
} tr[T];
int new_node() {
	return ++ tot;
}
namespace InSgT { // 维护纵坐标的内层线段树
	void change(int &p,int l,int r,int pos,ll val) {
		if(!p) p = new_node(); // 动态开点
		if(l == r) { // 找到对应纵坐标，修改
			tr[p].val = val;
			return ;
		}
		if(pos <= mid) 
			change(lson,l,mid,pos,val);
		else 
			change(rson,mid + 1,r,pos,val);
		tr[p].val = __gcd(tr[lson].val,tr[rson].val);
	}
	ll query(int p,int l,int r,int ql,int qr) {
		if(!p) return 0;
		if(l >= ql && r <= qr) // 找到对应纵坐标 
		return tr[p].val;
		ll ans = 0;
		if(ql <= mid)
			ans = __gcd(ans,query(lson,l,mid,ql,qr));
		if(qr > mid)
			ans = __gcd(ans,query(rson,mid + 1,r,ql,qr));
		return ans;
	}
}
namespace OutSgT { // 维护横坐标的外层线段树
	int rt[T]; // 外层线段树上每个节点都是一棵内层线段树
	// 记录对应内层线段树的根（rt[0] 是这棵外层线段树的根）
	void change(int &p,int l,int r,int x,int y,ll &val) {
		if(!p) p = new_node();//动态开点
		// 修改每个包含该点的内层线段树上对应的点
		// 而不是修改后依次合并（防止复杂度退化）
		// 对于单列直接修改
		if(l == r) {
			InSgT::change(rt[p],1,m,y,val);
			return ;
		}
		//由于当前节点维护的是一个区间
		//修改的值与该区间其他位置的值合并后才是当前节点的值
		if(x <= mid) {
			change(lson,l,mid,x,y,val);
			val = __gcd(val,InSgT::query(rt[rson],1,m,y,y));
		}
		else {
			change(rson,mid + 1,r,x,y,val);
			val = __gcd(val,InSgT::query(rt[lson],1,m,y,y));
		}
		InSgT::change(rt[p],1,m,y,val);
	}
	ll query(int p,int l,int r,int qlx,int qrx,int qly,int qry) {
		if(!p) return 0;
		if(l >= qlx && r <= qrx) // 找到对应横坐标，就找纵坐标
			return InSgT::query(rt[p],1,m,qly,qry);
		ll ans = 0;
		if(qlx <= mid)
			ans = __gcd(ans,query(lson,l,mid,qlx,qrx,qly,qry));
		if(qrx > mid)
			ans = __gcd(ans,query(rson,mid + 1,r,qlx,qrx,qly,qry));
		return ans;
	}
	void change(int x,int y,ll val) {
		change(rt[0],1,n,x,y,val);
	}
	ll query(int lx,int rx,int ly,int ry) {
		if(lx > rx || ly > ry) return 0;
		return query(rt[0],1,n,lx,rx,ly,ry); 
	}
}
using OutSgT::change;
using OutSgT::query;
struct LSH { // 离散化坐标
	vector<int> mp;
	void add(int x) {mp.push_back(x);}
	void init() {
		sort(mp.begin(),mp.end());
		mp.erase(unique(mp.begin(),mp.end()),mp.end());
	}
	void find(int &x) {
		x = lower_bound(mp.begin(),mp.end(),x) - mp.begin() + 1;
	}
	int size() {return mp.size();}
	int val(int x) {return mp[x - 1];}
} mpx,mpy;
void solve() {
	cin >> n >> m >> q;
	for(int i = 1;i <= q;i ++) {
		int op;
		cin >> op;
		if(op == 1) {
			int x,y;ll val;
			cin >> x >> y >> val;
			mpx.add(x),mpy.add(y);
			qy[i] = {op,x,y,val};
		}
		else {
			int lx,ly,rx,ry;
			cin >> lx >> ly >> rx >> ry;
			if(lx > rx) swap(lx,rx);
			if(ly > ry) swap(ly,ry);
			mpx.add(lx),mpx.add(rx);
			mpy.add(ly),mpy.add(ry);
			qy[i] = {op,lx,ly,rx,ry};
		}
	}
	mpx.init(),n = mpx.size();
	mpy.init(),m = mpy.size();
	for(int i = 1;i <= q;i ++) {
		if(qy[i][0] == 1) {
			int x = qy[i][1],y = qy[i][2];
			ll val = qy[i][3];
			mpx.find(x),mpy.find(y);
			change(x,y,val);
		}
		else {
			int lx = qy[i][1],ly = qy[i][2];
			int rx = qy[i][3],ry = qy[i][4];
			mpx.find(lx),mpx.find(rx);
			mpy.find(ly),mpy.find(ry);
			cout << query(lx,rx,ly,ry) << "\n";
		}
	}
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	solve();
	return 0;
}
```

总时间复杂度是 $O(n \log^3 n)$，无需卡常即可[通过](https://www.luogu.com.cn/record/233296872)。
