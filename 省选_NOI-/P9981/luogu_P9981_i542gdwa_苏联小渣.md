考虑暴力，建返图后把到达每个点的字典序最小的权值序列记录下来，然后暴力比较即可。时间复杂度 $O(n^2)$。

考虑优化暴力，求最短路本身就是 $O(n)$ 的，考虑从记录序列的角度优化。比较两个序列的字典序本质上就是找到它们的 LCP 下一位看大小关系，而一个点的权值序列只会继承它的某一个入边，不难想到可持久化线段树。

类似线段树维护二进制，我们用线段树维护到每个点的权值序列。对于从 $x$ 更新到 $y$（记 $f$ 表示最短路）：

- 若 $f_x+1>f_y$，则 $y$ 直接继承 $x$，并且往线段树里面加入权值。

- 若 $f_x+1=f_y$，那么我们需要找到它们的 LCP。可以通过经典的二分+哈希的方法，用线段树维护权值序列的哈希值，在线段树上二分找到第一个不相同的位，判断哪个更大即可。

时空复杂度都是 $O(m \log n)$，实现上会有一些细节，不过很好打，而且这题不卡哈希。

### Code：

```c++
#include <bits/stdc++.h>
using namespace std;
#define ll long long
int n, m, p, x, y, z, cnt, base=31, flag, pw[200010], t[200010], h[200010], in[200010], f[200010];
const int mo = 1e9 + 7;
struct node{
	int x, y, z, next;
}d[400010];
struct segment{
	int l, r, s, siz;
	ll tot;
}seg[10000010];
void add(int x, int y, int z){
	d[++p].y = y, d[p].z = z, d[p].next = h[x], h[x] = p;
}
map <int, int> mp;
queue <int> q;
void pushup(int p){
	seg[p].s = (seg[seg[p].r].s + 1LL * seg[seg[p].l].s * pw[seg[seg[p].r].siz] % mo) % mo;
	seg[p].siz = seg[seg[p].l].siz + seg[seg[p].r].siz;
	seg[p].tot = seg[seg[p].l].tot + seg[seg[p].r].tot;
}
void modify(int &p, int lst, int l, int r, int x, int y){
	seg[p=++cnt]=seg[lst];
	if (l == r){
		seg[p].s = seg[p].tot = y, seg[p].siz = 1;
		return ;
	}
	int mid = l + r >> 1;
	if (x <= mid) modify(seg[p].l, seg[lst].l, l, mid, x, y);
	else modify(seg[p].r, seg[lst].r, mid+1, r, x, y);
	pushup(p);
}
void modify2(int &p, int l, int r, int x, int y){
	seg[++cnt] = seg[p], p = cnt;
	if (l == r){
		seg[p].s = seg[p].tot = y, seg[p].siz = 1;
		if (!y) seg[p].siz = 0;
		return ;
	}
	int mid = l + r >> 1;
	if (x <= mid) modify2(seg[p].l, l, mid, x, y);
	else modify2(seg[p].r, mid+1, r, x, y);
	pushup(p);
}
void query(int X, int Y, int l, int r){
	if (l == r){
		if (seg[X].s < seg[Y].s) flag = 1;
		return ;
	}
	int mid = l + r >> 1;
	if (seg[seg[X].r].s != seg[seg[Y].r].s) query(seg[X].r, seg[Y].r, mid+1, r);
	else if (seg[seg[X].l].s != seg[seg[Y].l].s) query(seg[X].l, seg[Y].l, l, mid);
}
int main(){
	scanf ("%d%d", &n, &m);
	for (int i=1; i<=m; i++){
		scanf ("%d%d%d", &x, &y, &z);
		add(y, x, z);
		in[x] ++;
	}
	for (int i=1; i<=n; i++){
		if (in[i] == 0) q.push(i);
	}
	pw[0] = 1;
	for (int i=1; i<=n; i++){
		pw[i] = 1LL * pw[i-1] * base % mo;
	}
	while (!q.empty()){
		int x = q.front(); q.pop();
		for (int i=h[x]; i; i=d[i].next){
			int y = d[i].y;
			if (f[x] + 1 > f[y]){
				f[y] = f[x] + 1;
				modify(t[y], t[x], 1, n, f[y], d[i].z);
			}
			else if (f[x] + 1 == f[y]){
				modify2(t[x], 1, n, f[y], d[i].z);
				flag = 0;
				query(t[x], t[y], 1, n);
				if (flag){
					t[y] = t[x];
				}
				modify2(t[x], 1, n, f[y], 0); 
			}
			if (--in[y] == 0) q.push(y);
		}
	}
	for (int i=1; i<=n; i++){
		printf ("%d %lld\n", f[i], seg[t[i]].tot);
	}
	return 0;
}
```
