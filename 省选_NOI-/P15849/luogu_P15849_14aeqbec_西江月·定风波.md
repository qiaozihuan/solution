式子是草稿纸上抄下来的，纸比较凌乱，抄错联系我改喵。

只有三种颜色，考虑怎么做。

我们不妨假设一段区间内有 $x$ 个 $1$，$y$ 个 $2$，$z$ 个 $3$。不失一般性地，设 $x \ge y \ge z$。考虑限制：

+ $x \ge y$；
+ $y \ge z$；
+ $x \le z + k$。

一个想法是消元，但是看起来不太能行。考虑先搞成前缀和的形式，设 $A$、$B$、$C$ 分别为三个数的前缀和数组：

+ $A_r-A_l-B_r+B_l \ge 0$；
+ $B_r-B_l-C_r+C_l \ge 0$；
+ $A_r-A_l-C_r+C_l \leq k$。

考虑按照坐标拆分，换元：

$a_r=A_r-C_r$；

$b_r=A_r-B_r$；

$c_r=B_r-C_r$。

然后这样就变成了：

$a_r-a_l \leq k$；

$b_r \ge b_l$；

$c_r \ge c_l$；

$r \ge l$。

吓哭了。考虑找性质弱化约束。

如果没有 $a_r-a_l \leq k$ 就是一个标准的三维偏序，那可以弱化这个性质吗？

答案是可以的。考虑如果 $a_r-a_l<k$，令 $l \leftarrow l-1$ 或令 $r \leftarrow r+1$，由于 $|a_r-a_{r-1}| \leq 1$，这样扩展一定依然合法。

因此只要把 $l=1,r=n$ 特判了，其他的就会变成 $a_r-a_l=k$。

现在可以求解了。

也可以进一步变成二维偏序。按照 $a$ 把状态丢入桶中，每个桶按照 $b$ 排序，然后考虑对一对 $[l,r]$，贡献是 $r-l+1$，那么如果 $r-l+1$ 是负数一定不会贡献进答案。因此可以树状数组上在 $c_i$ 对应的位置设为 $i$，查询的时候当前坐标减去 $\leq c_i$ 的状态中的坐标 $\min$ 即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n, k, a[200005], s[200005], s2[200005], s3[200005], A[200005], B[200005], C[200005];
int p[6][3] = {{1, 2, 3}, {1, 3, 2}, {2, 1, 3}, {2, 3, 1}, {3, 1, 2}, {3, 2, 1}}, ans;
set<int> S;
struct Node{
	int id, x, y;
	Node(){
		id = x = y = 0;
	}
	Node(int a, int b, int c){
		id = a;
		x = b;
		y = c;
	}
};
map<int, vector<Node> > vec;
vector<int> lsh;
int lowbit(int x){
	return x & (-x);
}
struct BIT{
	int n, tr[200005];
	BIT(){
		memset(tr, 0x3f, sizeof tr);
	}
	void upd(int u, int x){
		for (; u <= n; u += lowbit(u))
			tr[u] = min(tr[u], x);
	}
	int qry(int u){
		int res = INT_MAX;
		for (; u; u -= lowbit(u))
			res = min(res, tr[u]);
		return res;
	}
	void clr(int u){
		for (; u <= n; u += lowbit(u))
			tr[u] = 0x3f3f3f3f;
	}
}Bit;
void stat(){
	for (auto u : S)
		sort(vec[u].begin(), vec[u].end(), [](Node u, Node v){return u.x < v.x;});
	for (auto u : S){
		if (!vec.count(u + k))
			continue;
		auto it = vec[u + k].begin(), iit = vec[u].begin();
		while (it != vec[u + k].end()){
			while (iit != vec[u].end() && iit -> x <= it -> x){
				Bit.upd(iit -> y, iit -> id);
				++iit; 
			}
			ans = max(ans, it -> id - Bit.qry(it -> y));
			++it;
		}
		for (auto tmp : vec[u])
			Bit.clr(tmp.y);
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n >> k;
	for (int i = 1; i <= n; i++)
		cin >> a[i];
	for (int t = 0; t < 6; t++){
		vec.clear();
		S.clear(); 
		for (int i = 1; i <= n; i++){
			s[i] = s[i - 1] + (p[t][0] == a[i]);
			s2[i] = s2[i - 1] + (p[t][1] == a[i]);
			s3[i] = s3[i - 1] + (p[t][2] == a[i]);
		//	cerr << i << " " << s[i] << " " << s2[i] << " " << s3[i] << "\n";
		}
	//	cerr << s[n] << " " << s2[n] << " " << s3[n] << "\n";
		int r1 = max(s[n], s2[n]) - min(s[n], s2[n]);
		int r2 = max(s[n], s3[n]) - min(s[n], s3[n]);
		int r3 = max(s2[n], s3[n]) - min(s2[n], s3[n]);
		if (max(max(r1, r2), r3) <= k){
			cout << n;
			exit(0);
		}
		lsh.clear();
		lsh.emplace_back(0);
		for (int i = 1; i <= n; i++){
			A[i] = s[i] - s3[i];
			B[i] = s[i] - s2[i];
			C[i] = s2[i] - s3[i];
			lsh.emplace_back(C[i]); 
		//	cerr << t << " " << i << " " << A[i] << " " << B[i] << " " << C[i] << "\n";
		}
		sort(lsh.begin(), lsh.end()); 
		lsh.resize(unique(lsh.begin(), lsh.end()) - lsh.begin());
		Bit.n = lsh.size();
		vec[0].emplace_back(Node(0, 0, lower_bound(lsh.begin(), lsh.end(), 0) - lsh.begin() + 1));
		S.insert(0);
		for (int i = 1; i <= n; i++){
			S.insert(A[i]);
			vec[A[i]].emplace_back(Node(i, B[i], lower_bound(lsh.begin(), lsh.end(), C[i]) - lsh.begin() + 1));
		}
		stat();
	}
	cout << ans;
	return 0;
}
```
