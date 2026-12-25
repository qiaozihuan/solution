## 思路
考虑建一张二分图，它的左部点和右部点被强制钦定（即一个点的左右是确定的）。其有 $n$ 个编号为 $1$ 到 $n$ 的左部点和 $n$ 个编号为 $1$ 到 $n$ 的右部点。对于每一个 $i$，连一条边 $(a_i,b_i)$，表示将左部 $a_i$ 和右部 $b_i$ 连接。

### $k=0$
这样必定会得到一个由若干二分图连通块组成的图。每个点表示一个划分的子集，每条边表示一个元素。

我们希望对于每一条边，它的端点中有且仅有一个被选择，要求选择的点数最少。

容易发现，对于一个连通块，要么选择它的所有左部点，要么选择它的所有右部点。

#### 证明
如果我们钦定某个点要选，那么所有和它距离为 $1$ 的点都不能选。相应的，所有与它距离为 $2$ 的都要选（若不选，则存在一条边，它的两个端点都没被选），所有与它距离为 $3$ 的点都要选。以此类推，所有与它相距为奇数的点都不能选，所有与它相距为偶数的都必须选，所以所有和他同侧的都要选，不同侧的都不选。

若钦定某个点不选也同理。

那么，我们处理出每个连通块的左部点个数和右部点个数，取 $\min$ 再求和即可。

### $k=1$
现在，我们可以更改某条边的一个端点。

发现如果将两个连通块连起来一定不优。

#### 证明
设第一个连通块左、右部点分别有 $a,b$ 个，第二个分别有 $c,d$ 个。

连接前，这两个连通块的贡献为 $\min(a,b)+\min(c,d)$。连接后，其贡献为 $\min(a+c,b+d)$。

因为：

$$\min(a,b)+\min(c,d)=\min(a+c,b+d,a+d,b+c)$$

又有：

$$\min(a+c,b+d,a+d,b+c)=\min(\min(a+c,b+d),a+d,b+c)\le \min(a+c,b+d)$$

所以不会更优。

相应的，将一个连通块断成两个一定不会更劣，考虑枚举每条边，考虑断开它会不会使答案变优。

可以跑 Tarjan 求割边，然后挨个断开试试。

但是这种方法必须要判掉 $n=1$ 的情况，因为这时无法断开一条边。

### $k=2$
与 $k=1$ 类似，我们要尝试将某两个连通块连起来。仍然枚举每条边，考虑将其断开再连上后，可能使答案变得多大。

容易发现，问题转换为以下这个问题：

给定 $m$ 二元组 $(l_i,r_i)$，每次给定一个二元组 $(L,R)$，求出：

$$\max_{i=1}^m(\min(L+l_i,R+r_i) - \min(l_i,r_i))$$

我们本质上就是要求出最大的 $k$，使得存在某个 $x$，满足：

$$\min(L+l_x,R+r_x)-\min(l_x,r_x)\ge k$$

也即：

$$l_x-\min(l_x,r_x)\ge k-L$$

$$r_x-\min(l_x,r_x)\ge k-R$$

考虑二分 $k$，用主席树 check，然后就可以了。

复杂度：

$k=0,1$ 时 $O(n\alpha(n))$，$k=2$ 时 $O(n\log^2 n)$。

## 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

const int maxn = 2e5 + 5;

int n;
int a[maxn], b[maxn], fa[maxn << 1], sizl[maxn << 1], sizr[maxn << 1], tag[maxn << 1];
int head[maxn << 1], nxt[maxn << 1], to[maxn << 1], cnt = 1, dfn[maxn << 1], dnt = 0, low[maxn << 1], sl[maxn << 1], sr[maxn << 1];

struct node{
	int l, r;
}bs[maxn];
int rt[maxn << 1], m;
bool cmp(node x, node y){
	return x.l < y.l;
}

namespace seg{
int lc[maxn * 80], rc[maxn * 80], siz[maxn * 80], tot = 0;
void update(int &x, int pr, int l, int r, int id){
	x = ++ tot, lc[x] = lc[pr], rc[x] = rc[pr], siz[x] = siz[pr] + 1;
	if(l == r) return;
	int mid = l + r >> 1;
	if(id <= mid) update(lc[x], lc[pr], l, mid, id);
	else update(rc[x], rc[pr], mid + 1, r, id);
}
int query(int xl, int xr, int l1, int r1, int l, int r, int ql, int qr, int cutl, int cutr){
	if(ql <= l && r <= qr){
		if(l1 <= cutl && cutl <= r1 && l <= cutr && cutr <= r) return siz[xr] - siz[xl] - 1;
		else return siz[xr] - siz[xl];
	}
	int mid = l + r >> 1, res = 0;
	if(ql <= mid) res += query(lc[xl], lc[xr], l1, r1, l, mid, ql, qr, cutl, cutr);
	if(qr > mid) res += query(rc[xl], rc[xr], l1, r1, mid + 1, r, ql, qr, cutl, cutr);
	return res;
}}
int find(int x){
	if(x == fa[x]) return x;
	return fa[x] = find(fa[x]);
}
void merge(int u, int v){
	nxt[++ cnt] = head[u], to[cnt] = v, head[u] = cnt;
}
void Tarjan(int x, int pi, int ans, int &rans, int k){
	dfn[x] = low[x] = ++ dnt;
	if(x <= n) sl[x] = 1, sr[x] = 0;
	else sr[x] = 1, sl[x] = 0;
	for(int i = head[x]; i; i = nxt[i]){
		int j = to[i];
		if(dfn[j]){
			if((i ^ pi) != 1) low[x] = min(low[x], dfn[j]);
		}else{
			Tarjan(j, i, ans, rans, k);
			low[x] = min(low[x], low[j]);
			sl[x] += sl[j], sr[x] += sr[j];
		}
	}
	if(!pi) return;
	int fi = find(x);
	if(dfn[x] == low[x]){
		if(k == 1) rans = min(rans, ans - min(sizl[fi], sizr[fi]) + min(sl[x], sr[x]) + min(sizl[fi] - sl[x], sizr[fi] - sr[x]));
		else{
			int l = 0, r = n << 1, res = 0;
			while(l <= r){
				int mid = l + r >> 1;
				int mxl = max(mid - sl[x], 0), mxr = max(mid - sr[x], 0);
				if(seg::query(mxl ? rt[mxl - 1] : 0, rt[n << 1], mxl, n << 1, 0, n << 1, mxr, n << 1, sizl[fi] - min(sizl[fi], sizr[fi]), sizr[fi] - min(sizl[fi], sizr[fi]))) l = mid + 1, res = mid;
				else r = mid - 1;
			}
			rans = max(rans, ans - min(sizl[fi], sizr[fi]) + res + min(sizl[fi] - sl[x], sizr[fi] - sr[x]));
			l = 0, r = n << 1, res = 0;
			while(l <= r){
				int mid = l + r >> 1;
				int mxl = max(mid - (sizl[fi] - sl[x]), 0), mxr = max(mid - (sizr[fi] - sr[x]), 0);
				if(seg::query(mxl ? rt[mxl - 1] : 0, rt[n << 1], mxl, n << 1, 0, n << 1, mxr, n << 1, sizl[fi] - min(sizl[fi], sizr[fi]), sizr[fi] - min(sizl[fi], sizr[fi]))) l = mid + 1, res = mid;
				else r = mid - 1;
			}
			rans = max(rans, ans - min(sizl[fi], sizr[fi]) + res + min(sl[x], sr[x]));
		}
	}else if(k == 2){
		int l = 0, r = n << 1, res = 0;
		while(l <= r){
			int mid = l + r >> 1;
			int mxl = max(mid - sizl[fi], 0), mxr = max(mid - sizr[fi], 0);
			if(seg::query(mxl ? rt[mxl - 1] : 0, rt[n << 1], mxl, n << 1, 0, n << 1, mxr, n << 1, sizl[fi] - min(sizl[fi], sizr[fi]), sizr[fi] - min(sizl[fi], sizr[fi]))) l = mid + 1, res = mid;
			else r = mid - 1;
		}
		rans = max(rans, ans - min(sizl[fi], sizr[fi]) + res);
	}
}

int main(){
	int T, k;
	scanf("%d %d", &T, &k);
	while(T --){
		scanf("%d", &n);
		for(int i = 1; i <= n * 2; i ++) fa[i] = i;
		for(int i = 1; i <= n; i ++) scanf("%d", &a[i]), sizl[i] = 1, sizr[i + n] = 1;
		for(int i = 1; i <= n; i ++) scanf("%d", &b[i]), b[i] += n;
		if(n == 1){
		    printf("1\n");
    		for(int i = 1; i <= n * 2; i ++) fa[i] = sizl[i] = sizr[i] = tag[i] = head[i] = dfn[i] = low[i] = sl[i] = sr[i] = 0;
    		for(int i = 1; i <= cnt; i ++) nxt[i] = to[i] = 0;
			dnt = 0, cnt = 1;
    		continue;
		}
		for(int i = 1; i <= n; i ++){
			if(find(a[i]) != find(b[i])) sizl[find(b[i])] += sizl[find(a[i])], sizr[find(b[i])] += sizr[find(a[i])], fa[find(a[i])] = find(b[i]);
			merge(a[i], b[i]), merge(b[i], a[i]);
		}
		int ans = 0;
		for(int i = 1; i <= n; i ++){
			if(!tag[find(a[i])]){
				ans += min(sizl[find(a[i])], sizr[find(a[i])]), tag[find(a[i])] = 1;
				bs[++ m] = (node){sizl[find(a[i])] - min(sizl[find(a[i])], sizr[find(a[i])]), sizr[find(a[i])] - min(sizl[find(a[i])], sizr[find(a[i])])};
			}
		}
		bs[++ m] = (node){0, 1}, bs[++ m] = (node){1, 0};
		for(int i = 1; i <= n * 2; i ++) tag[i] = 0;
		if(k == 0){
			printf("%d\n", ans);
		}else if(k == 1){
			int rans = ans;
			for(int i = 1; i <= n; i ++){
				if(!tag[find(a[i])]){
					Tarjan(a[i], 0, ans, rans, k);
					tag[find(a[i])] = 1;
				}
			}
			printf("%d\n", rans);
		}else if(k == 2){
			sort(bs + 1, bs + m + 1, cmp);
			int s = 1;
			rt[0] = 0;
			for(int i = 0; i <= n << 1; i ++){
				if(i) rt[i] = rt[i - 1];
				while(s <= m && bs[s].l == i) seg::update(rt[i], rt[i], 0, n << 1, bs[s].r), s ++;
			}
			int rans = ans;
			for(int i = 1; i <= n; i ++){
				if(!tag[find(a[i])]){
					Tarjan(a[i], 0, ans, rans, k);
					tag[find(a[i])] = 1;
				}
			}
			printf("%d\n", rans);
		}
		for(int i = 1; i <= n * 2; i ++) fa[i] = sizl[i] = sizr[i] = tag[i] = head[i] = dfn[i] = low[i] = sl[i] = sr[i] = 0;
		for(int i = 1; i <= cnt; i ++) nxt[i] = to[i] = 0;
		dnt = 0, cnt = 1, seg::tot = 0, m = 0;
	}
	return 0;
}
```
不得不承认这个 $k=2$ 处理得过于复杂了。

但我真没想到贪心。
