## 暴力解法

观察到每个城市的航班起始时间都不相同，很难用枚举城市来计算时间，因此考虑枚举每个航班。

先把航班进行标号，记为 $1 \sim cnt$，记 $i$ 号航班开始时间为 $st_i$，结束时间为 $en_i$。

对于航班 $x$，使用倍增，预处理 $f_{x,i}$ 表示从 $x$ 航班走 $2^i$ 步的最小时间，为了方便处理，可以多记一个最优情况下的结束时间 $g_{x,0}$。

当 $i=0$ 时，显然 $f_{x,0} = en_x - st_x, g_{x,0} = en_x$。

当 $i>0$ 时，$f_{x,i}$ 会由 $f_{x,i-1}$ 和 $x+2^i$ 处开始的任意航班 $p$ 的 $f_{p,i-1}$ 进行拼接。即当 $st_p \ge g_{x,i-1}$ 时（题目中说可以在 $x$ 立即换乘，可以取等），$f_{x,i} = f_{x,i-1}+st_p-g_{x,i-1}+f_{p,i-1}$；当 $st_p < g_{x,i-1}$ 时，此时会到下一天乘坐，$f_{x,i} = f_{x,i-1}+st_p+T-g_{x,i-1}+f_{p,i-1}$。

由于题目中给了 $\sum_{i=1}^n{m_i} \le 10^5$，而预处理时间复杂度为 $O(cnt \log n)$，可以接受。

询问时枚举 $x$ 处的航班，对于每个航班进行一次查询，单次询问复杂度至少为 $O(m_x \log n)$（还要加上拼接两段的复杂度），可以得到 $54$ 分。

---

## 正解

发现暴力瓶颈在于枚举每个航班，拼接的时间复杂度最高，考虑能否进行优化。

当乘坐某个航班到达 $x$，此时结束时间为 $t$，此时我们可以贪心的选择 $x$ 处开始时间 $\ge t$ 中结束时间最小的航班进行乘坐，这个可以对 $x$ 处开始的航班进行排序预处理后缀结束时间最小值，将这个跳到的航班记为 $nxt_x$。查询时直接二分，单次拼接复杂度为 $O(\log n)$，单次询问复杂度优化到 $O(m_x \log n)$。

现在考虑优化枚举航班的时间，由于 $\sum_{i=1}^n m_i \le 10^5$ 这个条件，很容易想到平衡规划（根号分治）。

对于 $x$ 开始的航班数量小于等于 $B$ 的点，直接暴力倍增询问，单次复杂度 $O(B \log n)$，总复杂度 $O(q B \log n)$。

对于 $x$ 开始的航班数量大于 $B$ 的点，最多只有 $\frac{n}{B}$ 个，考虑提前预处理以这些点开始的时间。

设 $f_{i}$ 表示从 $x$ 点开始到 $i$ 航班结束的时间，进行递推。

$r$ 点可以对开始时间大于等于 $en_r$ 的结束时间和小于 $en_r$（第二天）的所有航班作出贡献，但是最优的是对 $nxt_r$ 做出贡献，那么我们就只转移到 $nxt_r$，因为如果 $x$ 开始处的航班是最优的，那么就越可能使下一个位置转移到的航班是最优的。假如把 $x$ 处的航班替换成 $p$ 航班了，那么结束时间 $en_p$ 一定大于等于 $en_{nxt_r}$，当下一个位置存在一个开始时间在 $[en_{nxt_r}, en_p)$ 之间时，$p$ 对其做贡献会额外加上 $T$，不优于选 $nxt_r$。

那么我们就可以列出转移 $f_{nxt_i}=\min(f_{nxt_i},f_i+en_{nxt_i}-en_i)+[st_{nxt_i}<en_i]T$，需要初始化所有以 $x$ 开始的航班 $p$，$f_p=en_p-st_p$。

然后设 $g_{i}$ 表示以 $x$ 开始，$i$ 结束的最小时间，只需要枚举 $i$ 处的所有航班 $p$，$g_i=\min(g_i,f_p)$。

单次时间复杂度为 $O(n+cnt)$，总复杂度为 $O(\frac{n}{B}(n+cnt))$。

$B$ 最优取 $\sqrt{\frac{n(n+cnt)}{q \log n}}$。

---

## 优化技巧

1. 将询问离线下来，标记询问中存在的点，处理 $m_x \ge B$ 的点会节省空间和时间。
2. 可以对航班进行剪枝，如果 $x$ 处存在航班 $p1,p2$，满足 $st_{p1} \le st_{p2}$ 且 $en_{p1} \ge en_{p2}$，那么 $p1$ 这个航班不优于 $p2$，可以舍去。
3. 观察到优化 $2$ 可以按 $st$ 或 $en$ 排序，但如果我们用 $st$ 进行排序，处理 $nxt$ 时就可以不用排序了。

---

:::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace rm{
	const int maxsize = 1 << 20, maxsize2 = 1 << 18;
	char inbuf[maxsize], outbuf[maxsize2], *p1 = inbuf, *p2 = inbuf, *p3 = outbuf;
	inline char gc(){
		if(p1 == p2){
			p2 = (p1 = inbuf) + fread(inbuf, 1, maxsize, stdin);
			if(p1 == p2) return EOF;
		}
		return *p1 ++;
	}
	inline int read(){
		char ch = gc();
		bool f = 0;
		int x = 0;
		while(ch < 48 || ch > 57) f |= ch == '-', ch = gc();
		while(ch >= 48 && ch <= 57){
			x = (x << 3) + (x << 1) + (ch ^ 48);
			ch = gc();
		}
		if(f) return -x;
		return x;
	}
	inline int u_read(){
		char ch = gc();
		int x = 0;
		while(ch < 48 || ch > 57) ch = gc();
		while(ch >= 48 && ch <= 57){
			x = (x << 3) + (x << 1) + (ch ^ 48);
			ch = gc();
		}
		return x;
	}
	inline void pc(char x){
		if(p3 == outbuf + maxsize2){
			fwrite(outbuf, 1, maxsize2, stdout);
			p3 = outbuf;
		}
		*p3 ++ = x;
	}
	inline void flush(){
		fwrite(outbuf, 1, p3 - outbuf, stdout);
		p3 = outbuf;
	}
	inline void write(int x){
		if(x < 0) pc('-'), x = -x;
		int stk[10], tp = 0;
		while(x){
			stk[tp ++] = x % 10;
			x /= 10;
		}
		if(!tp) pc(48);
		else while(tp --) pc(stk[tp] + 48); 
	}
	inline void write(long long x){
		if(x < 0) pc('-'), x = -x;
		int stk[20], tp = 0;
		while(x){
			stk[tp ++] = x % 10;
			x /= 10;
		}
		if(!tp) pc(48);
		else while(tp --) pc(stk[tp] + 48);
	}
}
using namespace rm;
const int N = 1e5 + 10, M = 3e5 + 10;
const long long inf = 1e18;
const int inf2 = 1e9;
int n, T, tot;
int l[N], r[N], ps[N];
struct node{
	int fr, en;
	node(int _fr = 0, int _en = 0) : fr(_fr), en(_en) {}
}a[N], b[N];
vector<int> v[N];
bool cmp(node p, node q){
	return p.fr == q.fr ? p.en < q.en : p.fr > q.fr;
} 
pair<long long, int> fr[N][18], fs[N][18];
int nxt[N][18], mx[N];
long long res[M], f[N], g[N];
pair<int, int> ux[N];
bool fl[N];
vector<pair<int, int>> qr[N];
int main(){
//	freopen("route.in", "r", stdin);
//	freopen("route.out", "w", stdout);
	n = u_read(), T = u_read();
	for(int i = 1; i < n; ++ i){
		l[i] = tot + 1;
		int t = u_read();
		for(int j = 1; j <= t; ++ j){
			b[j] = {u_read(), u_read()};
		}
		sort(b + 1, b + t + 1, cmp);
		int lst = T;
		for(int j = 1; j <= t; ++ j){
			if(b[j].en >= lst) continue;
			a[++ tot] = b[j];
			ps[tot] = i;
			lst = b[j].en;
		}
		r[i] = tot;
	}
	r[n] = tot;
	for(int i = 1; i < n; ++ i){
		for(int j = r[i]; j >= l[i]; -- j){
			v[i].emplace_back(j);
		}
	}
	for(int i = 2; i < n; ++ i){
		int t = r[i] - l[i] + 1;
		for(int j = t - 1; j >= 0; -- j){
			ux[j] = {a[v[i][j]].en, v[i][j]};
			if(j < t - 1 && ux[j + 1].first < ux[j].first){
				ux[j] = ux[j + 1];
			}
		}
		for(auto j : v[i - 1]){
			int x = 0, y = t - 1, s = t;
			while(x <= y){
				int mid = (x + y) >> 1;
				if(a[j].en <= a[v[i][mid]].fr){
					s = mid;
					y = mid - 1;
				}
				else{
					x = mid + 1;
				}
			}
			if(s == t){
				nxt[j][0] = ux[0].second;
			}
			else{
				nxt[j][0] = ux[s].second;
			}
		}
	}
	const int ln = log2(n);
	for(int i = 1; i <= ln; ++ i){
		for(int j = 1; j <= tot; ++ j){
			nxt[j][i] = nxt[nxt[j][i - 1]][i - 1];
		}
	}
	for(int i = 1; i <= tot; ++ i){
		fr[i][0] = {a[i].en - a[i].fr, a[i].en};
	}
	for(int i = 1; i <= ln; ++ i){
		if((1 << i) > n) break;
		const int rr = r[n - (1 << i) + 1];
		for(int j = 1; j <= rr; ++ j){
			pair<long long, int> t = fr[j][i - 1];
			int k = nxt[j][i - 1];
			if(t.second <= a[k].fr){
				long long r = t.first + a[k].fr - t.second + fr[k][i - 1].first;
				fr[j][i] = {r, fr[k][i - 1].second};
			}
			else{
				long long r = t.first + a[k].fr - t.second + T + fr[k][i - 1].first;
				fr[j][i] = {r, fr[k][i - 1].second};
			}
		}
		for(int j = rr + 1; j <= tot; ++ j){
			fr[j][i] = {inf, inf2};
		} 
	}
	const int bl = max(1, (int)sqrt(max(n, tot) / 25));
	int q = u_read();
	for(int i = 1; i <= q; ++ i){
		int x = u_read(), y = u_read();
		if(r[x] - l[x] + 1 <= bl){
			int t = y - x;
			long long ans = inf;
			for(int j = l[x]; j <= r[x]; ++ j){
				int nw = j;
				pair<long long, int> s;
				bool fl = 1; 
				for(int k = ln; k >= 0; -- k){
					if(t & (1 << k)){
						if(fl){
							s = fr[nw][k];
							nw = nxt[nw][k];
							fl = 0;
						}
						else{
							pair<long long, int> sr;
							if(s.second <= a[nw].fr){
								long long x = fr[nw][k].first + a[nw].fr - s.second + s.first;
								sr = {x, fr[nw][k].second};
							}
							else{
								long long x = fr[nw][k].first + a[nw].fr - s.second + T + s.first;
								sr = {x, fr[nw][k].second};
							}
							s = sr;
							nw = nxt[nw][k];
						}
					}
				}
				ans = min(ans, s.first);
			}
			res[i] = ans;
		}
		else{
			fl[x] = 1;
			qr[x].emplace_back(y, i);
			mx[x] = max(mx[x], y);
		}
	}
	for(int i = 1; i <= n; ++ i){
		if(fl[i]){
			int p = r[mx[i]];
			for(int j = p; j > r[i]; -- j) f[j] = inf; 
			for(int j = r[i]; j >= l[i]; -- j) f[j] = a[j].en - a[j].fr; 
			for(int j = l[i]; j <= p; ++ j){
				int t = nxt[j][0];
				if(a[j].en <= a[t].fr) f[nxt[j][0]] = min(f[nxt[j][0]], f[j] + a[t].en - a[j].en);
				else f[nxt[j][0]] = min(f[nxt[j][0]], f[j] + a[t].en - a[j].en + T);
			}
			for(int j = mx[i]; j > i; -- j) g[j] = inf;
			for(int j = p; j >= l[i]; -- j){
				g[ps[j] + 1] = min(g[ps[j] + 1], f[j]);
			}
			for(auto j : qr[i]){
				res[j.second] = g[j.first];
			}
		}
	}
	for(int i = 1; i <= q; ++ i){
		write(res[i]), pc('\n');
	}
	flush();
	return 0;
} 
```
:::
