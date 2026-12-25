随手写了个代码，发现题解区没一个长一样的，于是我写了这篇题解。

## 思路
头一次见这种恶心数据范围，居然还分两半。开始我也以为要写两份代码，但我懒，只想写一份。所以我选择一棵主席树搞定。

对于一个矩阵，我们可以把它拉直，即一行一行平铺成一段序列，这样就解决了矩阵不好处理的问题。然后在这段序列上用主席树维护权值出现次数。

但是，这样询问的区域也被拆成了若干段，怎么办呢？

发现 $R\leq 200$ 恒成立，所以询问区域至多被拆成 $200$ 段，那就一段一段统计呗。

利用权值线段树的可加减性，每一次在主席树上二分时，只需要用 $R$ 棵代表询问区域右界的主席树减去 $R$ 棵代表询问区域左界的主席树即可得到询问区域的所有元素出现次数。

对于二分查找目标，发现肯定是尽可能选大的元素，这样才能做到选出来的元素最少。对于当前递归到的某一节点，如果其右儿子大小大于等于 $h$，就继续往右儿子走；如果小于，就累加右儿子中元素个数，往左儿子走，并把 $h$ 减去右儿子大小。当当前结点为叶结点时，判断其大小是否比 $h$ 大，如果大的话就拿出尽可能少的个数来满足 $h$，否则返回 $-1$，即无解。

就这样完事啦！时间复杂度 $O(MR\log \max\{P_{i,j}\})$，过得去。~~主要是不用分两种情况做。~~

## 代码
```cpp
#include <bits/stdc++.h>
#define ll long long

using namespace std;

const int maxn = 5e5 + 5, maxv = 1005;

struct node{
	int lc, rc, sum, sum2;
}t[maxv + maxn * 40];
int tot = 0, ver[maxn];
int a[maxn], L[maxn], R[maxn], k = 0;

void up(int x){
	t[x].sum = t[t[x].lc].sum + t[t[x].rc].sum;
	t[x].sum2 = t[t[x].lc].sum2 + t[t[x].rc].sum2;
}
int build(int l, int r){
	int x = ++ tot;
	if(l == r) return x;
	int mid = l + r >> 1;
	t[x].lc = build(l, mid);
	t[x].rc = build(mid + 1, r);
	return x;
}
int clone(int x){
	t[++ tot] = t[x];
	return tot;
}
int update(int x, int l, int r, int id, int k){
	x = clone(x);
	if(l == id && r == id){
		t[x].sum += k;
		t[x].sum2 += l * k;
		return x;
	}
	int mid = l + r >> 1;
	if(id <= mid) t[x].lc = update(t[x].lc, l, mid, id, k);
	else t[x].rc = update(t[x].rc, mid + 1, r, id, k);
	up(x);
	return x;
}
int query(int l, int r, int h){
	if(l == r){
		int res = 0;
		for(int i = 1; i <= k; i ++) res += t[R[i]].sum - t[L[i]].sum;
		int nd = h ? (h - 1) / l + 1 : 0;
		if(nd > res) return -1;
		return nd;
	}
	int res = 0, res2 = 0;
	for(int i = 1; i <= k; i ++){
		res += t[t[R[i]].rc].sum - t[t[L[i]].rc].sum, res2 += t[t[R[i]].rc].sum2 - t[t[L[i]].rc].sum2;
	}
	int mid = l + r >> 1;
	if(res2 >= h){
		for(int i = 1; i <= k; i ++){
			L[i] = t[L[i]].rc;
			R[i] = t[R[i]].rc;
		}
		return query(mid + 1, r, h);
	}else{
		for(int i = 1; i <= k; i ++){
			L[i] = t[L[i]].lc;
			R[i] = t[R[i]].lc;
		}
		int ls = query(l, mid, h - res2);
		if(ls == -1) return -1;
		return ls + res;
	}
}

int main(){
	int r, c, q;
	scanf("%d %d %d", &r, &c, &q);
	int mxv = 0;
	for(int i = 1; i <= r * c; i ++){
		scanf("%d", &a[i]);
		mxv = max(mxv, a[i]);
	}
	ver[0] = build(1, mxv);
	for(int i = 1; i <= r * c; i ++){
		ver[i] = update(ver[i - 1], 1, mxv, a[i], 1);
	}
	while(q --){
		int x1, y1, x2, y2, h;
		scanf("%d %d %d %d %d", &x1, &y1, &x2, &y2, &h);
		k = x2 - x1 + 1;
		for(int i = 1; i <= k; i ++){
			L[i] = ver[(x1 + i - 2) * c + y1 - 1];
			R[i] = ver[(x1 + i - 2) * c + y2];
		}
		int res = query(1, mxv, h);
		if(res != -1) printf("%d\n", res);
		else printf("Poor QLW\n");
	}
	return 0;
}
```
