为了方便，我们把 $s' = s + \operatorname{inf} + R(s) + (\operatorname{inf} - 1)$ 丢进 SA 里，设 $m = |s'|$，将条件转化为：

- $rk_i < rk_{m - (i + 2k - 1)}$。
- $\operatorname{lcp}(i, m - (i + 2k - 1)) < k$。

这个 $\operatorname{lcp}$ 会让人有一种上后缀树的冲动，但是别急。

考虑当第二个条件不满足时会发生啥，此时 $[i, i + 2k - 1]$ 是一个以 $i + k - \frac{1}{2}$ 为回文中心的回文串。

进一步地，我们发现这时两个后缀第一个不同的地方一定位于 $(i + k) + \operatorname{range}_{i + k}, m - (i + k) + \operatorname{range}_{i + k} + 1$，其中 $\operatorname{range}_i$ 表示以 $i - \frac{1}{2}$ 为回文中心的最长回文半径。

于是我们容斥一下，两次二维数点即可。时间复杂度为 $O(\sum (n \log n + q (\log n + \log q))$。

代码：
```cpp
#include <algorithm>
#include <cstdio>

using namespace std;

typedef struct Query1_tag {
	int id;
	int rk;
	int l;
	int r;
	Query1_tag(){}
	Query1_tag(int id_, int rk_, int l_, int r_){
		id = id_;
		rk = rk_;
		l = l_;
		r = r_;
	}
} Query1;

typedef struct {
	int tree[400007];
	
	inline void init(int n){
		for (register int i = 1; i <= n; i++){
			tree[i] = 0;
		}
	}
	
	inline int lowbit(int x){
		return x & (-x);
	}
	
	inline int get_sum(int x){
		int ans = 0;
		while (x > 0){
			ans += tree[x];
			x -= lowbit(x);
		}
		return ans;
	}
	
	inline int get_sum(int l, int r){
		return get_sum(r) - get_sum(l - 1);
	}
	
	inline void add(int n, int x, int k){
		while (x <= n){
			tree[x] += k;
			x += lowbit(x);
		}
	}
} BIT;

typedef struct Query2_tag {
	int id;
	int r1;
	int r2;
	int type;
	Query2_tag(){}
	Query2_tag(int id_, int r1_, int r2_, int type_){
		id = id_;
		r1 = r1_;
		r2 = r2_;
		type = type_;
	}
} Query2;

int id[37], rk[400007], sa[400007], cnt[400007], save[400007], range[400007], i[100007], r[100007], ans[100007];
char s[400007], temp[400007];
bool vis[37];
Query1 query1[100007];
BIT bit[7];
Query2 query2[200007];
pair<int, int> pr[400007];

bool operator <(const Query1 a, const Query1 b){
	return a.rk > b.rk;
}

bool operator <(const Query2 a, const Query2 b){
	return a.r1 < b.r1;
}

inline void init(int n){
	for (register int i = 0; i <= n; i++){
		cnt[i] = 0;
	}
}

inline int read(){
	int ans = 0;
	char ch = getchar();
	while (ch < '0' || ch > '9'){
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9'){
		ans = ans * 10 + (ch ^ 48);
		ch = getchar();
	}
	return ans;
}

inline void mysort(int n){
	init(n);
	for (register int i = 1; i <= n; i++){
		cnt[pr[i].second]++;
	}
	for (register int i = 1; i <= n; i++){
		cnt[i] += cnt[i - 1];
	}
	for (register int i = n; i >= 1; i--){
		save[cnt[pr[sa[i]].second]--] = sa[i];
	}
	for (register int i = 1; i <= n; i++){
		sa[i] = save[i];
	}
	init(n);
	for (register int i = 1; i <= n; i++){
		cnt[pr[i].first]++;
	}
	for (register int i = 1; i <= n; i++){
		cnt[i] += cnt[i - 1];
	}
	for (register int i = n; i >= 1; i--){
		save[cnt[pr[sa[i]].first]--] = sa[i];
	}
	for (register int i = 1; i <= n; i++){
		sa[i] = save[i];
	}
}

inline void build(char s[], int n){
	int cnt = 0;
	for (register int i = 1; i <= 28; i++){
		vis[i] = false;
	}
	for (register int i = 1; i <= n; i++){
		vis[s[i] - 'a' + 1] = true;
	}
	for (register int i = 1; i <= 28; i++){
		if (vis[i]) id[i] = ++cnt;
	}
	for (register int i = 1; i <= n; i++){
		rk[i] = id[s[i] - 'a' + 1];
		sa[i] = i;
	}
	for (register int i = 1; i < n; i <<= 1){
		for (register int j = 1; j <= n; j++){
			int t = j + i;
			pr[j] = make_pair(rk[j], t <= n ? rk[t] : 0);
		}
		mysort(n);
		for (register int j = 1; j <= n; j++){
			if (pr[sa[j]] == pr[sa[j - 1]]){
				rk[sa[j]] = rk[sa[j - 1]];
			} else {
				rk[sa[j]] = j;
			}
		}
	}
}

inline void manacher(char s[], int n){
	int m = 0, r = 0, pos;
	for (register int i = 1; i <= n; i++){
		temp[++m] = ' ';
		temp[++m] = s[i];
	}
	temp[++m] = ' ';
	for (register int i = 1; i <= m; i++){
		int t;
		if (i < r){
			range[i] = min(range[pos * 2 - i], r - i + 1);
		} else {
			range[i] = 1;
		}
		while (i - range[i] >= 1 && i + range[i] <= m && temp[i - range[i]] == temp[i + range[i]]) range[i]++;
		t = i + range[i] - 1;
		if (r < t){
			r = t;
			pos = i;
		}
	}
}

int main(){
	int c = read(), t = read();
	for (register int I = 1; I <= t; I++){
		int n = read(), q = read(), m = n, cnt = 0;
		scanf("%s", &s[1]);
		for (register int j = 1; j <= q; j++){
			i[j] = read();
			r[j] = read();
		}
		s[++m] = 'z' + 2;
		for (register int j = 1; j <= n; j++){
			s[++m] = s[n - j + 1];
		}
		s[++m] = 'z' + 1;
		build(s, m);
		for (register int j = 1; j <= q; j++){
			query1[j] = Query1(j, rk[i[j]], m - (i[j] + r[j] * 2 - 1), m - (i[j] + 1));
		}
		sort(query1 + 1, query1 + q + 1);
		bit[0].init(m);
		bit[1].init(m);
		for (register int j = m, k = 1; j >= 1; j--){
			while (k <= q && query1[k].rk == j){
				ans[query1[k].id] = bit[query1[k].l & 1].get_sum(query1[k].l, query1[k].r);
				k++;
			}
			bit[sa[j] & 1].add(m, sa[j], 1);
		}
		manacher(s, n);
		for (register int j = 1; j <= q; j++){
			query2[++cnt] = Query2(j, i[j] + r[j], i[j], -1);
			query2[++cnt] = Query2(j, i[j], i[j], 1);
		}
		sort(query2 + 1, query2 + cnt + 1);
		bit[0].init(n);
		for (register int j = 1, k = 1; j <= n; j++){
			int r = (range[j * 2 - 1] - 1) / 2;
			if (s[j + r] < s[m - j + r + 1]) bit[0].add(n, j - r, 1);
			while (k <= cnt && query2[k].r1 == j){
				ans[query2[k].id] += query2[k].type * bit[0].get_sum(query2[k].r2);
				k++;
			}
		}
		for (register int j = 1; j <= q; j++){
			printf("%d\n", ans[j]);
		}
	}
	return 0;
}
```
