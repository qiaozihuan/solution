考虑问题的弱化版，如果固定最大和最小值怎么做？

那么问题就转化成了，有一些 $a_i$ 可以单独选，有一些 $a_i,a_{i-1}$ 可以一起选，问是否存在一组可行解。

容易想到 dp，设 $f_i$ 表示是否存在以 $i$ 为末尾的可行划分。有转移，$f_i=f_{i-2} \times [l \le a_{i-1}+a_i \le r] \text{ or } f_{i-1} \times [l \le a_i \le r]$。

对于极差最小，可以考虑双指针。由于有用的决策数只有 $2n$ 个，所以可以直接跑双指针。固定 $l$，我们要找到一个最小的 $r$，使得只保留在 $[l,r]$ 中的数，存在一组可行解。

那么每次增加和删除，都会使得一些位置的某个转移系数从 $0$ 变成 $1$ 或者从 $1$ 变成 $0$。而修改次数的总数是 $O(n)$ 级别的（每个数最多被加一次删一次），所以可以直接想办法维护这个 dp。

动态修改，维护 dp，可以考虑用矩阵维护。我们把 dp 转移方程写成矩阵形式：

$$
\begin{bmatrix}
f_i\\f_{i-1}
\end{bmatrix}

=

\begin{bmatrix}
[l \le a_i \le r] & [l \le a_{i-1}+a_i \le r] \\
1 & 0
\end{bmatrix}

 \times \begin{bmatrix}
f_{i-1}\\f_{i-2}
\end{bmatrix}
$$

用线段树维护这个矩阵乘法，然后查询 $f_n$ 就相当于查询所有矩阵乘起来后左上角的那个值。由于我不知道或和乘法结合起来有没有结合律，所以我是直接加起来取模的（因为最坏退化到斐波那契数列，所以必须要找一个质数取模）。时间复杂度 $O(cn \log n)$，其中 $c$ 是矩阵乘法的常数，这里 $c=2^3$。
### Code：

```c++
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define lc(x) x<<1
#define rc(x) x<<1|1
int t, n, m, cnt, a[100010], b[200010];
ll ans;
struct matrix{
	int c[2][2];
}tag[400010];
const int mo = 998244353;
map <int, int> mp;
map <int, int> :: iterator it;
vector <int> posx[200010], posy[200010];
matrix mul(matrix x, matrix y){
	matrix ret;
	for (int i=0; i<2; i++){
		for (int j=0; j<2; j++){
			ret.c[i][j] = 0;
			for (int k=0; k<2; k++){
				ret.c[i][j] = (ret.c[i][j] + 1LL * x.c[i][k] * y.c[k][j] % mo) % mo;
			}
		}
	}
	return ret;
}
matrix operator * (matrix x, matrix y){
	return mul(x, y);
}
void pushup(int k){
	tag[k] = tag[rc(k)] * tag[lc(k)];
}
void build(int k, int l, int r){
	if (l == r){
		tag[k].c[0][0] = tag[k].c[0][1] = tag[k].c[1][1] = 0;
		tag[k].c[1][0] = 1;
		return ;
	}
	int mid = l + r >> 1;
	build(lc(k), l, mid);
	build(rc(k), mid+1, r);
	pushup(k); 
}
void modify(int k, int l, int r, int x, int y, int op){
	if (l == r){
		if (y == 1) tag[k].c[0][0] = op;
		else tag[k].c[0][1] = op;
		return ;
	}
	int mid = l + r >> 1;
	if (x <= mid) modify(lc(k), l, mid, x, y, op);
	else modify(rc(k), mid+1, r, x, y, op);
	pushup(k);
}
int main(){
	scanf ("%d", &t);
	while (t --){
		scanf ("%d", &n);
		for (int i=1; i<=cnt; i++){
			posx[i].clear(); posy[i].clear();
		}
		mp.clear(); cnt = m = 0;
		for (int i=1; i<=n; i++){
			scanf ("%d", &a[i]);
			if (i > 1) mp[a[i]+a[i-1]] = 1;
			mp[a[i]] = 1;
		} 
		for (it=mp.begin(); it!=mp.end(); it++){
			it->second = ++cnt;
			b[++m] = it->first;
		}
		for (int i=1; i<=n; i++){
			posx[mp[a[i]]].push_back(i);
			if (i > 1) posy[mp[a[i]+a[i-1]]].push_back(i);
		}
		build(1, 1, n);
		ans = 1e18;
		for (int i=1, j=0; i<=m; i++){
			while (j < m && !tag[1].c[0][0]){
				j ++;
				int now = mp[b[j]];
				for (int k=0; k<posx[now].size(); k++){
					modify(1, 1, n, posx[now][k], 1, 1);
				}
				for (int k=0; k<posy[now].size(); k++){
					modify(1, 1, n, posy[now][k], 0, 1);
				}
			}
			if (j == m && !tag[1].c[0][0]) break;
			ans = min(ans, (ll)b[j] - (ll)b[i]);
			int now = mp[b[i]];
			for (int k=0; k<posx[now].size(); k++){
				modify(1, 1, n, posx[now][k], 1, 0);
			}
			for (int k=0; k<posy[now].size(); k++){
				modify(1, 1, n, posy[now][k], 0, 0);
			}
		}
		printf ("%lld\n", ans);
	}
	return 0;
}

```
