$2025.10.4.$ upd：修改了错误的复杂度，所以还请管理大大过一下，谢谢。

---


终于……

### 解法

从题目描述中我们可以发现：若 $i$ 这个位置能被攻击，那么区间 $[l,i]$ 中比 $a_i$ 小的元素不多于 $k-1$ 个（加上 $i$ 本身就是 $k$ 个了）。于是问题就被我们转化成为了：对于区间 $[l,r]$，求满足以下条件的 $i$ 的个数：

- $l\le i\le r$，
- 区间 $[l,i]$ 中比 $a_i$ 小的元素不多于 $k-1$ 个。

所以直接上一个树状数组，$5$ 分就到手了。

#### 优化

如果直接遍历整个区间，那速度比蜗牛还慢，所以要考虑优化。容易发现，当区间左端点 $l$ 在向右扩展时，区间 $[l,i]$ 的长度在不断变小。那么对应的，比 $a_i$ 小的元素也在不断变少。所以对于每一个 $i$，我们一定能够找到其对应的最小的左端点 $l'$，使得当 $l'\ge l$ 时，区间 $[l,i]$ 中比 $a_i$ 小的元素不多于 $k-1$ 个；当 $l'<l$ 时，区间 $[l,i]$ 中比 $a_i$ 小的元素大于 $k-1$ 个。于是我们可以记录下它们所对应的最小左端点是哪一个，记为 $ML_i$。于是题目就又变成了：求满足 $i\in[l,r]$ 并且 $l\ge ML_i$ 的 $i$ 的数量。

那我们怎么算 $ML_i$ 呢？由于 $a$ 是一个排列，所以我们可以用一个 $pos$ 数组来记录下 $a_i$ 在序列中的位置。容易证明 $pos$ 数组中的元素两两不同。所以我们可以通过枚举 $1$ 到 $n$ 的危险度 $v$，逐个处理出 $ML_{pos_v}$，并将 $pos_v$ 塞到一个树状数组里。具体的：如果当前比 $v$ 小的元素个数 $cnt$ 没有超过 $k$ 个，那么 $ML_{pos_v}=1$，反之，我们就需要先扔掉前 $cnt-(k-1)$ 个元素，确保剩余元素小于等于 $k-1$ 个，然后二分去找第 $cnt-k+1$ 小 的元素位置 $p$，之后令 $ML_{pos_v}=p+1$。

由于 $ML_i$ 无法在线维护，再加上这个题不带修，所以我们将询问离线。因为我们要保证 $i\le r$，那么我们可以将询问先按照右端点从小到大排序，使询问的右端点递增，以便处理。然后我们开一个新的树状数组统计答案。接着我们就像莫队那样，用一个指针 $p$ 表示当前处理到位置 $p$，然后不断靠近每个询问的右端点，然后给 $ML_p$ 在新的树状数组的对应位置加上一，相应的 $p+1$ 的位置就要减去一（毕竟是差分）。最后统计答案的时候就看询问左端点被覆盖了几次，即满足 $i\le r$ 且 $ML_i\le l$ 且 $i\ge l$ 的 $i$ 的个数就行了。

时间复杂度 $O(n\log^2 n+q\log n)$。

于是我们获得了 $100$ 分。

### Code

```cpp
#include <bits/stdc++.h>
#define loop(i,a,b) for(int i=(a);~i;i=(b))
#define eb emplace_back
#define pb push_back
#define print(x,c) write(x),putchar(c),flush()
using namespace std;
typedef long long ll;
constexpr int N = 1e6 + 15;

namespace FAST_IO {
#define IOSIZE (1<<20)
    char ibuf[IOSIZE], obuf[IOSIZE], *p1 = ibuf, *p2 = ibuf, *p3 = obuf;
#define getchar() ((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
#define putchar(x) ((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
#define isdigit(ch) (ch>47&&ch<58)
#define isspace(ch) (ch<33)
    template <typename T> inline void read (T &x) {	x = 0; T f = 1;char ch = getchar ();while (!isdigit (ch)) {if (ch == '-') f = -1; ch = getchar ();}while (isdigit (ch)) {x = (x << 1) + (x << 3) + (ch ^ '0'); ch = getchar ();} x *= f;}
	template <> inline void read (double &x) { x = 0; int f = 1;char ch = getchar ();while (!isdigit (ch)) { if (ch == '-') f = -1; ch = getchar ();} while (isdigit (ch)) x = x * 10 + (ch - '0'), ch = getchar ();if (ch == '.') {ch = getchar (); for (double t = 0.1; isdigit (ch); t *= 0.1) x += t * (ch - '0'), ch = getchar ();}x *= f;}
	inline bool read(char *s) { char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) *s++ = ch, ch = getchar(); *s = '\000'; return true; }
	template <typename T, typename ...Args> inline void read (T &x, Args &...args) {read(x); read(args...);}
	template <typename T> inline void write (T x) {	if (x < 0) putchar ('-'), x = -x; if (x > 9) write (x / 10); putchar (x % 10 + 48);}
	inline void write(char *x) { while (*x) putchar(*x++); }
	inline void write(const char *x) { while (*x) putchar(*x++); }
	inline void flush() { if (p3 != obuf) { fwrite(obuf, 1, p3 - obuf, stdout);p3 = obuf;}}
}
using namespace FAST_IO;//大快读（但好像没多快）

int n, k, Q;
int a[N], pos[N];
ll tr[N];
int ML[N];
ll ans[N];
struct question {
	int l, r, id;
}q[N];

int lowbit (int x) {
	return x & -x;
}

void add (int x, int k) {
	for (; x <= n; x += lowbit (x)) tr[x] += k;
}

ll sum (int x) {
	ll ans = 0;
	for (; x; x -= lowbit (x)) {
		ans += tr[x];
	}
	return ans;
}//树状数组

bool cmp (question a, question b) {
	return a.r < b.r;
}

int main () {
	read (n, k, Q);
	for (int i = 1; i <= n; ++ i) read (a[i]), pos[a[i]] = i;
	for (int i = 1; i <= n; ++ i) {
		int x = pos[i];
		int cnt = sum (x - 1);
		if (cnt < k) ML[x] = 1;
		else if (cnt >= k) {
			int l = 1, r = x - 1;
			int p = 0;
			while (l <= r) {
				int mid = l + r >> 1;
				if (sum (mid) >= cnt - k + 1) {
					p = mid;
					r = mid - 1;
				} else l = mid + 1;
			}
			ML[x] = p + 1;
		}
		add (x, 1);
	}//求 ML
	memset (tr, 0, sizeof tr);//这里复用了原来的树状数组
	for (int i = 1; i <= Q; ++ i) {
		read (q[i].l, q[i].r);
		q[i].id = i;
	}
	sort (q + 1, q + Q + 1, cmp);
	int p = 1;
	for (int i = 1; i <= Q; ++ i) {
		while (p <= q[i].r) {
			add (ML[p], 1);
			add (p + 1, -1);
			++ p;
		}
		ans[q[i].id] = sum (q[i].l);
	}//统计答案
	for (int i = 1; i <= Q; ++ i) print (ans[i], '\n');
	return 0;
}
```
终于是成了啊……

::::info[AI 使用说明]
本文在完成后使用豆包调整了部分用语，使文义更准确。
::::
