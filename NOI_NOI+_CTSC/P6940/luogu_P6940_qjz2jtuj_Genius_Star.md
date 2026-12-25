模拟赛题，场切了。

### 思路：

第一眼看上去这个问题特别困难啊，需要找一些性质。

实际上这个条件是非常强的，假设在某个时刻我们考虑左上角 $(a, b)$ 还没有匹配（且 $b' \ge b$ 的左上角都匹配了），现在有一些剩下的右下角 $(c, d)(c \ge a, d \ge b)$，那么**只能**其中 $c$ 最小的那个；对于其它情况，一定不合法：

- 具体的，考虑 $c$ 最小的是 $(c_1, d_1)$，如果选择 $(c_2, d_2)(c_2 > c_1)$ 匹配，那么之后某个匹配 $(c_1, d_1)$ 的矩形一定与它有交且非包含。

于是你考虑从右往走考虑每个左上角，与它匹配的是**确定的**右下角，可以扫描线轻松找出来。

于是如果有解的话答案唯一，所以只需要判定是否合法即可；我的一种比较简单的判定方法是，考虑每条竖线，显然它只会和它所在矩形的两条横线有交，其它情况都不合法，所以可以扫描线单点修改区间查询算出每条竖线与横线的交点，如果都是 $2$ 的话那么就合法，否则不合法。

需要离散化，时间复杂度为 $O(n \log n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define lowbit(x) ((x) & (-(x)))
using namespace std;
typedef long long ll;
const int N = 2e5 + 10;
inline ll read(){
	ll x = 0, f = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		if(c == '0')
		  f = -1;
		c = getchar();
	}
	while(c >= '0' && c <= '9'){
		x = (x << 1) + (x << 3) + (c ^ 48);
		c = getchar();
	}
	return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
int n, l1, l2;
int r1[N], c1[N], r2[N], c2[N], h1[N], h2[N];
int ans[N], cnt[N][2];
vector<int> L[N], R[N];
vector<pair<int, int>> X[N];
vector<pair<pair<int, int>, pair<int, int>>> Y[N];
set<pair<int, int>> S;
inline void fail(){
	puts("syntax error");
}
int a[N];
inline void add(int x, int v){
	for(int i = x; i <= l1; i += lowbit(i))
	  a[i] += v;
}
inline int ask(int r){
	int sum = 0;
	for(int i = r; i; i -= lowbit(i))
	  sum += a[i];
	return sum;
}
inline int ask(int l, int r){
	return ask(r) - ask(l - 1);
}
int main(){
//	freopen("rectangle_sample8.in", "r", stdin);
//	freopen("rectangle_sample8.ans", "w", stdout);
	// freopen("rectangle.in", "r", stdin);
	// freopen("rectangle.out", "w", stdout);
	n = read();
	for(int i = 1; i <= n; ++i){
		r1[i] = read(), c1[i] = read();
		h1[++l1] = r1[i], h2[++l2] = c1[i];
	}
	for(int i = 1; i <= n; ++i){
		r2[i] = read(), c2[i] = read();
		h1[++l1] = r2[i], h2[++l2] = c2[i];
	}
	sort(h1 + 1, h1 + l1 + 1), sort(h2 + 1, h2 + l2 + 1);
	l1 = unique(h1 + 1, h1 + l1 + 1) - (h1 + 1), l2 = unique(h2 + 1, h2 + l2 + 1) - (h2 + 1);
	for(int i = 1; i <= n; ++i){
		r1[i] = lower_bound(h1 + 1, h1 + l1 + 1, r1[i]) - h1;
		r2[i] = lower_bound(h1 + 1, h1 + l1 + 1, r2[i]) - h1;
		c1[i] = lower_bound(h2 + 1, h2 + l2 + 1, c1[i]) - h2;
		c2[i] = lower_bound(h2 + 1, h2 + l2 + 1, c2[i]) - h2;
		L[c1[i]].push_back(i);
		R[c2[i]].push_back(i);
	}
	for(int i = l2; i >= 1; --i){
		for(auto v : R[i])
		  S.insert({r2[v], v});
		for(auto v : L[i]){
			auto it = S.lower_bound({r1[v], 0});
			if(it == S.end()){
				fail();
				return 0;
			}
//			cout << "now: " << i << ' ' << v << ' ' << (*it).se << '\n';
			ans[v] = (*it).se;
			S.erase(it);
		}
	}
	for(int i = 1; i <= n; ++i){
		int j = ans[i];
		X[c1[i]].push_back({r1[i], 1});
		X[c2[j] + 1].push_back({r1[i], -1});
		X[c1[i]].push_back({r2[j], 1});
		X[c2[j] + 1].push_back({r2[j], -1});
		Y[c1[i]].push_back({{r1[i], r2[j]}, {i, 0}});
		Y[c2[j]].push_back({{r1[i], r2[j]}, {i, 1}});
	}
	for(int i = 1; i <= l2; ++i){
		for(auto t : X[i])
		  add(t.fi, t.se);
		for(auto t : Y[i])
		  cnt[t.se.fi][t.se.se] = ask(t.fi.fi, t.fi.se);
	}
	for(int i = 1; i <= n; ++i){
		if(cnt[i][0] != 2 || cnt[i][1] != 2){
			fail();
			return 0;
		}
	}
//	cout << "wtf\n";
	for(int i = 1; i <= n; ++i){
		write(ans[i]);
		putchar('\n');
	}
//    puts("YES");
	return 0;
}
```
