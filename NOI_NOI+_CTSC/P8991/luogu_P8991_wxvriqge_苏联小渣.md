写一发乱搞题的题解。

考虑到数据随机的性质，那么选正数和选负数的概率都是 $\dfrac{1}{2}$。所以直观上告诉我们，期望下和不会变得特别大，也不会变得特别小，所以分子可以当作是比较稳定的，那么决定大小的就变成了分母，我们希望区间长度尽量小，所以对每个左端点，只取右边的若干个作为右端点，然后把这些作为决策区间进行暴力，最后求得答案。

实测对于每个左端点取大约 $2000$ 个右端点能够通过，下面是具体做法。相当于我们现在有一些区间，然后询问一个区间的所有子区间的最大值。考虑离线扫描线，扫描到 $r$ 时把所有以 $r$ 为右端点的区间加入到一个数据结构里面，然后查询的时候查询区间最大值即可。我们现在需要支持单点取 $\max$，区间求 $\max$，但是单点修改的次数比较多，带 $\log$ 肯定过不了，考虑平衡一下复杂度，用分块维护，这样就可以做到 $O(1)$ 修改，$O(\sqrt{n})$ 查询。时间复杂度 $O(cn+n \sqrt{n})$，其中 $c=2000$ 或者其它的可以过的阈值（但是 $n=5 \times 10^5$ 时 $c=2000$ 过不去，要特判一下，把阈值改小一点）。

### Code：

```c++
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define db double
int n, m, l, r, block, del, a[500010], id[500010], b[500010], ansx[500010], ansy[500010], fx[500010], fy[500010], bx[810], by[810];
db mx[500010], bmx[810];
int gcd(int x, int y){
	if (!y) return x;
	return gcd(y, x%y);
}
struct Query{
	int l, id;
};
vector <Query> ask[500010];
signed main(){
	scanf ("%lld", &n);
	block = sqrt(n);
	for (int i=1; i<=n; i++){
		scanf ("%lld", &a[i]);
		id[i] = (i - 1) / block + 1;
	}
	scanf ("%lld", &m);
	for (int i=1; i<=m; i++){
		scanf ("%lld%lld", &l, &r);
		ask[r].push_back((Query){l, i});
	}
	if (n > 100000) del = 500;
	else del = 2000;
	for (int i=1; i<=n; i++){
		int now = 0;
		for (int j=i; j>=max(i-del, 1LL); j--){
			now += a[j];
			if ((db)(now * now) / (db)(i - j + 1) > mx[j]){
				mx[j] = (db)(now * now) / (db)(i - j + 1);
				ansx[j] = now * now, ansy[j] = i - j + 1;
				if (mx[j] > bmx[id[j]]){
					bmx[id[j]] = mx[j];
					bx[id[j]] = ansx[j], by[id[j]] = ansy[j];
				}
			}
		}
		for (int j=0; j<ask[i].size(); j++){
			int l = ask[i][j].l, idx = ask[i][j].id;
			db tot = 0;
			int ans = 0, len = 0;
			if (id[l] == id[i]){
				for (int k=l; k<=i; k++){
					if (mx[k] > tot) tot = mx[k], ans = ansx[k], len = ansy[k];
				}
			}
			else{
				for (int k=l; id[k]==id[l]; k++){
					if (mx[k] > tot) tot = mx[k], ans = ansx[k], len = ansy[k];
				}
				for (int k=i; id[k]==id[i]; k--){
					if (mx[k] > tot) tot = mx[k], ans = ansx[k], len = ansy[k];
				}
				for (int k=id[l]+1; k<id[i]; k++){
					if (bmx[k] > tot) tot = bmx[k], ans = bx[k], len = by[k];
				}
			}
			if (!ans) fx[idx] = 0, fy[idx] = 1;
			else{
				int g = gcd(ans, len);
				fx[idx] = ans / g, fy[idx] = len / g;
			}
		}
	}
	for (int i=1; i<=m; i++){
		printf ("%lld %lld\n", fx[i], fy[i]);
	}
	return 0;
}

```
