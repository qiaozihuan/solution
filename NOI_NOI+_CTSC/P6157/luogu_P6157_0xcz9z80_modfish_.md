## 思路
很容易发现，题目所求其实就是某条链上的次大值。

------------


证明：

设最大值为 $a$，次大值为 $b$。

显然 $w_x\bmod w_y<w_y$。

如果取 $w_y=a$，肯定取 $w_x=b$ 最优，此时结果为 $b$。

如果取 $w_y=k$（$k\leq b$)，有 $w_x\bmod k<k\leq b$，结果最大都只有 $b$。

所以结果最大就是次大值 $b$。

------------

这道题最恶心的点就在于它还要求除了选出来的两数外的次大值。这迫使我们维护所有点中前四大的**不同的**权值。之后简称前四大权值，但请注意这四个值是**不同的**。

先用树剖将树上操作转换为区间操作。

所以可以建一棵线段树，维护每一段区间的前四大的权值，说着容易，做起来是真的麻烦。方法实在不会请去看代码。

最后是选择除查询区间选取的两数外的最大值和次大值。在这里要注意，尽管选出的两数必须不同，但是可以和第一次选出的两数相同。所以还要开个桶，如果桶中第一次选出来的数有多个就不用管，只有一个的话，就必须把所有点中的前四大值中和其相同的值去掉，最后取最大和次大。

可能讲得不是很清楚，作者尽力了，实在不懂得看代码或其他题解吧。

## 代码
```cpp
#include <bits/stdc++.h>
#define l(x) (x << 1)
#define r(x) (x << 1 | 1)

using namespace std;

const int maxn = 1e5 + 5;

struct pair4{
	int a, b, c, d;
};
struct node{
	int l, r;
	pair4 mx;
}t[maxn << 2];
int tol[10], res[5];
int a[maxn], head[maxn], nxt[maxn << 1], to[maxn << 1], cnt = 0;
int fa[maxn], dep[maxn], siz[maxn], son[maxn];
int dfn[maxn], inv[maxn], top[maxn], dnt = 0;
map<int, int> mp;

void add(int u, int v){
	nxt[++ cnt] = head[u];
	to[cnt] = v;
	head[u] = cnt;
}
void dfs1(int x, int f){
	fa[x] = f;
	dep[x] = dep[f] + 1;
	siz[x] = 1;
	for(int i = head[x]; i; i = nxt[i]){
		int j = to[i];
		if(j == f) continue;
		dfs1(j, x);
		siz[x] += siz[j];
		if(siz[j] > siz[son[x]]) son[x] = j;
	}
}
void dfs2(int x, int tp){
	dfn[x] = ++ dnt;
	inv[dnt] = x;
	top[x] = tp;
	if(son[x]) dfs2(son[x], tp);
	for(int i = head[x]; i; i = nxt[i]){
		int j = to[i];
		if(j == fa[x] || j == son[x]) continue;
		dfs2(j, j);
	}
}
pair4 maxer(pair4 l, pair4 r){ //合并两个区间 
	tol[1] = l.a, tol[2] = l.b, tol[3] = l.c, tol[4] = l.d, tol[5] = r.a, tol[6] = r.b, tol[7] = r.c, tol[8] = r.d; //开两个栈存值，显然从栈顶到栈底单点递减 
	res[1] = res[2] = res[3] = res[4] = 0;
	int k1 = 1, k2 = 5;
	for(int i = 1; i <= 4; i ++){ //枚举前四大值 
		while(k1 <= 4 && tol[k1] == res[i - 1]){ //确保值各不相同 
			k1 ++;
		}
		while(k2 <= 8 && tol[k2] == res[i - 1]){
			k2 ++;
		}
		if(k1 > 4 && k2 > 8){
			break;
		}
		if(k1 > 4){
			res[i] = tol[k2 ++];
			continue;
		}
		if(k2 > 8){
			res[i] = tol[k1 ++];
			continue;
		}
		if(tol[k1] > tol[k2]) res[i] = tol[k1 ++];
		else if(tol[k1] < tol[k2]) res[i] = tol[k2 ++];
		else{
			res[i] = tol[k1];
			k1 ++, k2 ++;
		} //上面一段都是取两个栈中栈顶大的那个 
	}
	return (pair4){res[1], res[2], res[3], res[4]};
}
void up(int x){
	t[x].mx = maxer(t[l(x)].mx, t[r(x)].mx);
}
void build(int x, int l, int r){
	t[x].l = l, t[x].r = r;
	if(l == r){
		t[x].mx = (pair4){a[inv[l]], 0, 0, 0};
		return;
	}
	int mid = l + r >> 1;
	build(l(x), l, mid);
	build(r(x), mid + 1, r);
	up(x);
}
void update(int x, int id, int k){
	if(t[x].l == id && t[x].r == id){
		t[x].mx = (pair4){t[x].mx.a + k, 0, 0, 0};
		return;
	}
	int mid = t[x].l + t[x].r >> 1;
	if(id <= mid) update(l(x), id, k);
	else update(r(x), id, k);
	up(x);
}
pair4 query(int x, int l, int r){
	if(l <= t[x].l && t[x].r <= r){
		return t[x].mx;
	}
	int mid = t[x].l + t[x].r >> 1;
	pair4 p1 = (pair4){0, 0, 0, 0}, p2 = (pair4){0, 0, 0, 0};
	if(l <= mid) p1 = query(l(x), l, r);
	if(r >= mid + 1) p2 = query(r(x), l, r);
	return maxer(p1, p2);
}
pair4 link_query(int u, int v){
	pair4 res = (pair4){0, 0, 0, 0};
	while(top[u] != top[v]){
		if(dep[top[u]] < dep[top[v]]) swap(u, v);
		pair4 p = query(1, dfn[top[u]], dfn[u]);
		res = maxer(res, p);
		u = fa[top[u]];
	}
	if(dep[u] > dep[v]) swap(u, v);
	pair4 p = query(1, dfn[u], dfn[v]);
	res = maxer(res, p);
	return res;
}

int main(){
	int n;
	scanf("%d", &n);
	for(int i = 1; i < n; i ++){
		int u, v;
		scanf("%d %d", &u, &v);
		add(u, v);
		add(v, u);
	}
	for(int i = 1; i <= n; i ++){
		scanf("%d", &a[i]);
		mp[a[i]] ++;
	}
	dfs1(1, 0);
	dfs2(1, 1);
	build(1, 1, n);
	int q;
	scanf("%d", &q);
	while(q --){
		int op, x, y;
		scanf("%d %d %d", &op, &x, &y);
		if(op == 0){
			update(1, dfn[x], y);
			mp[a[x]] --;
			mp[a[x] + y] ++;
			a[x] += y;
		}else{
			pair4 A = link_query(x, y), B = query(1, 1, n);
			int a1 = A.a, a2 = A.b, b1 = 0, b2 = 0;
			if(a2 == 0){
				printf("-1\n");
				continue;
			}
			int x1 = B.a, x2 = B.b, x3 = B.c, x4 = B.d;
			if(mp[a1] == 1){
				if(x1 == a1) x1 = 0;
				if(x2 == a1) x2 = 0;
				if(x3 == a1) x3 = 0;
				if(x4 == a1) x4 = 0;
			}
			if(mp[a2] == 1){
				if(x1 == a2) x1 = 0;
				if(x2 == a2) x2 = 0;
				if(x3 == a2) x3 = 0;
				if(x4 == a2) x4 = 0;
			}
			b1 = max(max(x1, x2), max(x3, x4));
			if(b1 == x1) b2 = max(x2, max(x3, x4));
			if(b1 == x2) b2 = max(x3, x4);
			if(b1 == x3) b2 = x4;
			printf("%d %d\n", a2, b2);
		}
	}
	return 0;
}
```
