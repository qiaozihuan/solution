看到这种选区间的问题大概率是贪心。\
为了方便表述，我们称一个**有人**的时间点为**点**，和自己使用相同器材的人称为**同类**，被同类占用的点叫**同类点**，否则为**非同类点**。\
经典套路按右端点排序从小到大考虑。\
排好序后我们假设前 $i-1$ 个都填好了，现在填第 $i$ 个人的方案：

1. 在 $[l_i,r_i]$ 中有一些非同类点，那么就加入这些点中最靠左的点（把后面的点留给需要的人）。
2. 全是同类点，这意味着必须新开一个点。

朴素的想法是要开点就一定在 $r_i$ 开，因为这样可以尽量使后面的人共用同一个点。但是可惜这是错的。\
![](https://cdn.luogu.com.cn/upload/image_hosting/i2a5oyvi.png)\
如图，如果我们直接在末尾开点，就会导致有解变无解。\
但是我们可以修正上面的做法：\
![](https://cdn.luogu.com.cn/upload/image_hosting/dyil9uzv.png)\
如图，我们把每个区间的范围改为红框的部分，使得保证有解（如果把区间弄成长度为 0 就说明一定无解了），然后再做上述贪心，此时就对了。

现在遇到第二个问题：如何快速找到在 $l_i$ 后的第一个没有同类的点。\
我们可以开 $k+1$ 颗动态开点线段树，其中一个存区间内的点的个数，其余的存区间内某一特定同类点的个数。\
然后在线段树上跑二分，每次判断 $[l_i,x]$ 中所有的点是否都是同类点。\
第三个问题：线段树值域为 $10^9$，空间会炸。\
发现我们新增点是按顺序的，对点进行离散化就好了。

```cpp
#include<bits/stdc++.h>
#define mid (l+((r-l)>>1))
using namespace std;
const int N = 1e6+7;
int n, k;
struct uct{
	int l, r;
	int p, id;
}a[N];//人
int liser[N];//对器材进行离散化
int lis[N];//没用的东西
int ef(int x){//用来找离散化后的器材
	int l = 1, r = n+1;
	while(l < r){
		if(liser[mid] < x) l = mid+1;
		else r = mid;
	}
	return l;
}
int tim[N], outp[N];//tim是对点进行离散化，outp显然是答案
struct segment_tree{
	int a[N*41];
	int lp[N*41];
	int rp[N*41];
	int m;
	int head[N];//器材对应线段树的根，其中head[0]代表所有点对应的线段树的根
	inline int ls(int x){
		if(lp[x] == 0) lp[x] = ++m;
		return lp[x];
	}
	inline int rs(int x){
		if(rp[x] == 0) rp[x] = ++m;
		return rp[x];
	}
	void modify(int p, int l, int r, int u){
		a[p]++;
		if(l == r) return ;
		if(u <= mid) modify(ls(p), l, mid, u);
		else modify(rs(p), mid+1, r, u);
		return ;
	}
	int query(int p, int l, int r, int ql, int qr){//查询区间和
		if(qr < 1) return 0;
		if(p == 0) return 0;
		if(ql <= l && r <= qr) return a[p];
		int ans = 0;
		if(ql <= mid) ans += query(lp[p], l, mid, ql, qr);
		if(qr > mid) ans += query(rp[p], mid+1, r, ql, qr);
		return ans;
	}
	int b_check(int p, int q, int l, int r, int u, int v){//线段树二分，u和v表示前面的和
		if(l == r) return l;
		if(u+a[lp[p]] > v+a[lp[q]]) return b_check(lp[p], lp[q], l, mid, u, v);
		else return b_check(rp[p], rp[q], mid+1, r, u+a[lp[p]], v+a[lp[q]]);
	}
	int erf(int x){
		int l = 1, r = n+1;
		while(l < r){
			if(tim[mid] <= x) l = mid+1;
			else r = mid;
		}
		return l-1;
	}
}sgt;
bool cmp(uct x, uct y){
	if(x.p == y.p){
		if(x.r == y.r) return x.l < y.l;
		else return x.r < y.r;
	}else return x.p < y.p;
}
bool cmp2(uct x, uct y){
	if(x.r == y.r) return x.l < y.l;
	else return x.r < y.r;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n >> k;
	for(int i = 1; i <= n; i++) cin >> a[i].l >> a[i].r >> a[i].p, liser[i] = a[i].p, a[i].id = i;
	sort(liser+1, liser+n+1);//离散化
	int use = 0;
	for(int i = 1; i <= n; i++)
		if(liser[use] != liser[i]) liser[++use] = liser[i];
	for(int i = 1; i <= n; i++) a[i].p = ef(a[i].p);
	sort(a+1, a+n+1, cmp);//第一次排序，保有解判无解
	for(int i = n-1; i >= 1; i--){
		if(a[i].p == a[i+1].p) a[i].r = min(a[i].r, a[i+1].r-1);
		if(a[i].l > a[i].r){
			cout << "NIE";
			return 0;
		}
	}
	sort(a+1, a+n+1, cmp2);//第二次排序，计算答案
	int ans = 0;
	for(int i = 0; i <= n; i++) sgt.head[i] = ++sgt.m;
	memset(tim, 0x3f, sizeof tim);
	for(int i = 1; i <= n; i++){
		int c = a[i].p;
		int qwe = sgt.erf(a[i].l-1);
		int rt = sgt.b_check(sgt.head[0], sgt.head[c], 1, n, -sgt.query(sgt.head[0], 1, n, 1, qwe), -sgt.query(sgt.head[c], 1, n, 1, qwe));
		if(rt > ans) tim[++ans] = a[i].r, rt = ans, sgt.modify(sgt.head[0], 1, n, rt);
		outp[a[i].id] = tim[rt];
		sgt.modify(sgt.head[c], 1, n, rt);
	}
	cout << ans << '\n';
	for(int i = 1; i <= n; i++) cout << outp[i] << '\n';
	return 0;
}
```
