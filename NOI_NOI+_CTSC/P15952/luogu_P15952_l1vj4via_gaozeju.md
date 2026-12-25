### 前言

模拟赛 T4，补题时遇到了一些问题，可能有用。

### 正文

首先齿轮相邻的旋转方向反转显然是好做的：我们给树交替染色，分别给点赋上 $1$ 和 $-1$ 的系数，修改和最后算答案时略微处理即可。\
先考虑里如何判定 $x$ 和 $y$ 是否在同一连通块。首先可以转化成 $x$ 或 $y$ 是否与 $lca(x,y)$ 联通；设 $s_x$ 表示 $x$ 到根的路径上有多少个关键点，$x$ 与 $y$ 联通的条件就是 $s_x=s_y=s_{lca(x,y)}$。但是仅凭这点条件还不够，$lca$ 这个东西启发我们找到 $x$ 联通块里深度最小的点 $r$，我们发现 $y$ 与 $x$ 在一个块里的充要条件就是：

1. $y$ 在 $r$ 子树内；
2. $s_y=s_r$。

回到原问题，我们把树按照 dfs 序拍扁，用线段树维护每个位置的 $s_i$ 和答案 $a_i$，子树变成区间，加点删点都是区间加减 $s$，而操作 3 则看起来比较难办：我们要对一个区间内所有 $s_i=s_r$ 的 $i$ 都给 $a_i$ 加一个值，还要求这些 $i$ 的个数。但是我们注意到一个关键性质：

> $s_r$ 在其子树内的 $s$ 里是最小值。

因此我们在线段树的结点上维护区间最小 $s$ 及它们的个数，若区间最小值为 $s_r$ 则给区间打上标记，否则说明区间里的点都不在连通块内，不打标记。这也解决了懒标记的下传问题，我们每次下传第二类标记时只选择 $s$ 与当前点相等的儿子下传，即可保证正确性和复杂度。\
这里再写几个我做题时遇到的问题：

#### 两种标记的下传顺序

先下传第一类标记，因为需要保证子树的 $s$ 是正确的值。修改时无需像加乘线段树一样考虑标记之间的影响，因为区间 $s$ 加是对整个子树操作的，原本相同的 $s$ 值加完后依然是相同的。（没看懂这段没有关系，说明你没有遇到这个问题）。

#### 如何求出 $r$

感觉我的做法很复杂啊，应该有一车简单一点的做法。\
对树进行重链剖分，每条重链上用一个 set 记录所有断点，然后 $x$ 每次与 `begin ()` 比较深度，若没有就一直往上跳，否则在 set 里二分出来点。\
注意两个细节：一是在 $r$ 往上跳时 $x$ 也要一起往上跳，二是找到断点后还要找到它在 $x$ 方向上的儿子，容易发现 $r$ 不在重链上就是在上一条重链的链头，简单特判即可。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5+7, mod = 360;
int n, q;
basic_string<int> g[N];
struct uct{
	int x, y;
	bool operator <(const uct v)const{ return x < v.x;}
	uct operator +(const uct v)const{
		if(x == v.x) return (uct){x, y+v.y};
		else if(x < v.x) return (uct){x, y};
		else return v;
	}
};
set<uct> s[N];
int fr[N];
int kc(int x){
	if(x >= mod) x -= mod;
	return x;
}
int f[N], nfd[N];//树上父亲，逆dfn
int dfn[N], dep[N], df;//dfn，深度，求dfn所用
int tp[N], siz[N], son[N];//重链头，子树大小，重儿子
int dfs1(int x, int fx){
    if(x == 1) fr[x] = 1;
    else fr[x] = -fr[fx];
	dep[x] = dep[fx]+1;
	f[x] = fx;
	siz[x] = 1;
	for(int y : g[x]){
		if(y == fx) continue;
		siz[x] += dfs1(y, x);
		if(!son[x] || siz[son[x]] < siz[y]) son[x] = y;
	}
	return siz[x];
}
void dfs2(int x, int p){
	dfn[x] = ++df;
	nfd[df] = x;
	tp[x] = p;
	if(son[x]) dfs2(son[x], p);
	for(int y : g[x]){
		if(y == f[x] || y == son[x]) continue;
		dfs2(y, y);
	}
}
int jmp(int x){
	int y = tp[x];
	while(y && (s[y].empty() || (*s[y].begin()).x >= dep[x])){
        x = y;
        y = tp[f[y]];
    }
    if(y == 0) return 1;
	y = nfd[dfn[(--s[y].lower_bound((uct){dep[x], 0}))->y]+1];
    if(tp[f[y]] != tp[f[x]] || dep[y] >= dep[x]) return x;
    else return y;
}
struct segment_tree{
	uct t[N<<2];
	int tg[N<<2], tg2[N<<2];//链断点、值，由于 a 不必立即求出，只需要在最后将所有标记推至叶子即为答案
    uct build(int p, int l, int r){
        if(l == r) return t[p] = (uct){0, 1};
        int mid = l+((r-l)>>1);
        return t[p] = build(p<<1, l, mid)+build(p<<1|1, mid+1, r);
    }
	void pushdown(int p){
		if(tg[p]){
			t[p<<1].x += tg[p];
			t[p<<1|1].x += tg[p];
			tg[p<<1] += tg[p];
			tg[p<<1|1] += tg[p];
			tg[p] = 0;
		}
		if(tg2[p]){
			if(t[p<<1].x == t[p].x) tg2[p<<1] += tg2[p];
			if(t[p<<1|1].x == t[p].x) tg2[p<<1|1] += tg2[p];
			tg2[p] = 0;
		}
	}
	void modify(int p, int l, int r, int ql, int qr, int v){
		if(ql <= l && r <= qr){
			t[p].x += v;
			tg[p] += v;
			return ;
		}
		int mid = l+((r-l)>>1);
		pushdown(p);
		if(ql <= mid) modify(p<<1, l, mid, ql, qr, v);
		if(qr > mid) modify(p<<1|1, mid+1, r, ql, qr, v);
		t[p] = t[p<<1]+t[p<<1|1];
	}
	void modify2(int p, int l, int r, int ql, int qr, uct v){
		if(ql <= l && r <= qr){
			if(v.x == t[p].x) tg2[p] += v.y;
			return ; 
		}
		int mid = l+((r-l)>>1);
		pushdown(p);
		if(ql <= mid) modify2(p<<1, l, mid, ql, qr, v);
		if(qr > mid) modify2(p<<1|1, mid+1, r, ql, qr, v);
		t[p] = t[p<<1]+t[p<<1|1];
	}
	uct query(int p, int l, int r, int ql, int qr){
		if(ql <= l && r <= qr) return t[p];
		int mid = l+((r-l)>>1);
        uct ret = (uct){N, 0};
		pushdown(p);
		if(ql <= mid) ret = ret+query(p<<1, l, mid, ql, qr);
		if(qr > mid) ret = ret+query(p<<1|1, mid+1, r, ql, qr);
        return ret;
	}
	int query2(int p, int l, int r){
		if(l == r) return kc((tg2[p]*fr[nfd[l]]%mod)+mod);
		int mid = l+((r-l)>>1);
		pushdown(p);
		return query2(p<<1, l, mid)+query2(p<<1|1, mid+1, r);
	}
}sgt;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n;
	for(int i = 1; i < n; i++){
		int x, y;
		cin >> x >> y;
		g[x] += y;
		g[y] += x; 
	}
	dfs1(1, 0);
	dfs2(1, 1);
    sgt.build(1, 1, n);
    cin >> q;
    while(q--){
        int op, x;
        cin >> op >> x;
        if(op == 1){
            s[tp[x]].insert((uct){dep[x], x});
            sgt.modify(1, 1, n, dfn[x], dfn[x]+siz[x]-1, 1);
        }else if(op == 2){
            s[tp[x]].erase((uct){dep[x], x});
            sgt.modify(1, 1, n, dfn[x], dfn[x]+siz[x]-1, -1);
        }else{
            cin >> op;
            op *= fr[x];
            x = jmp(x);
            uct k = sgt.query(1, 1, n, dfn[x], dfn[x]+siz[x]-1);
            cout << k.y*abs(op) << '\n';
            sgt.modify2(1, 1, n, dfn[x], dfn[x]+siz[x]-1, (uct){k.x, op});
        }
    }
    cout << sgt.query2(1, 1, n);
	return 0;
}
```
