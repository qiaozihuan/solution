### - Knowledge Review

二项式反演：

$$
f_n = \sum_{i = 0}^n{\binom{n}{i}g_i} \Longleftrightarrow g_n = \sum_{i = 0}^n{\binom{n}{i}(-1)^{n - i}f_i}
\\
f_k = \sum_{i = k}^n{\binom{i}{k}g_i} \Longleftrightarrow g_k = \sum_{i = k}^n{\binom{i}{k}(-1)^{i - k}f_i}
$$

### - Solution



首先推式子，等式右边的式子，用二项式定理展开，然后交换求和顺序一大堆操作：

$$
\begin{aligned}
	\sum_{k = 0}^n{b_k(x - t)^k}&=\sum_{k = 0}^n{b_k\sum_{i = 0}^k{\binom{k}{i}x^i (-t)^{k - i}}}\\
    &= \sum_{i = 0}^n{x^i\sum_{k = i}^n{b_k\binom{k}{i}(-t)^{k - i}}}
\end{aligned}
$$

然后又因为题目中：

$$
\sum_{k = 0}^n{a_k x^k} = \sum_{k = 0}^n{b_k(x - t)^k}
$$

所以：

$$
\sum_{k = 0}^n{a_k x^k} = \sum_{i = 0}^n{a_i x^i} = \sum_{i = 0}^n{x^i\sum_{k = i}^n{b_k\binom{k}{i}(-t)^{k - i}}}
$$

由此，可知：

$$
a_i = \sum_{k = i}^n{b_k\binom{k}{i}(-t)^{k - i}}
$$

但我们要求的是 $b_m$ 啊，那么我们可以用二项式反演搞一下：

$$
b_k = \sum_{i = k}^n{\binom{i}{k}t^{i- k}a_i}
$$

然后发现 $0 \le n - m \le 5$，那就暴算。

问题是求 $a_k$ 了，发现这个 $a_k$ 是有个循环节的，所以直接暴算即可。

注意要用高精度。

### - AC Code

```cpp
#include <bits/stdc++.h>
using namespace std;
#define x first
#define y second
#define mp(Tx, Ty) make_pair(Tx, Ty)
#define For(Ti, Ta, Tb) for(auto Ti = (Ta); Ti <= (Tb); Ti++)
#define Dec(Ti, Ta, Tb) for(auto Ti = (Ta); Ti >= (Tb); Ti--)
#define debug(...) fprintf(stderr, __VA_ARGS__)
#define range(Tx) begin(Tx),end(Tx)
const int N = 25020, B = 100000, W = 5;
long long temp[N];
struct node {
	int len;
	long long a[N];
	node operator + (const node &t) const {
		node ans;
		ans = t;
		For(i, 1, len + 1) ans.a[i] += a[i];
		long long last = 0;
		int w = max(t.len, len) + 5;
		ans.len = 1;
		For(i, 1, w) {
			ans.a[i] += last;
			last = ans.a[i] / B;
			ans.a[i] %= B;
			if (ans.a[i] != 0) ans.len = i;
		}
		return ans;
	}
	node operator - (const node &t) const {
		node ans;
		ans = t;
		For(i, 1, len + 1) ans.a[i] = a[i] - ans.a[i];
		long long last = 0;
		int w = max(t.len, len) + 5;
		ans.len = 1;
		For(i, 1, w) {
			ans.a[i] += last;
			last = 0;
			if (ans.a[i] < 0) last = -1, ans.a[i] += B;
			if (ans.a[i] != 0) ans.len = i;
		}
		return ans;
	}
	node operator * (const node &t) const {
		node ans;
		For(i, 0, N - 1) ans.a[i] = 0;
		int w = t.len + len + 10;
		For(i, 1, w) temp[i] = 0;
		For(i, 1, w) {
			For(j, 1, i) {
				if (j > t.len) break;
				if (i - j + 1 > len) continue;
				temp[i] += a[i - j + 1] * t.a[j];
			}
		}
		For(i, 1, w) ans.a[i] = temp[i];
		long long last = 0;
		ans.len = 1;
		For(i, 1, w) {
			ans.a[i] += last;
			last = ans.a[i] / B;
			ans.a[i] %= B;
			if (ans.a[i] != 0) ans.len = i;
		}
		return ans;
	}
	node operator / (const long long &t) const {
		long long last = 0;
		node ans;
		For(i, 0, N - 1) ans.a[i] = 0;
		ans.len = 1;
		Dec(i, len, 1) {
			ans.a[i] = (a[i] + last) / t;
			last = (a[i] + last) % t;
			last *= B;
		}
		ans.len = len;
		if (ans.a[len] == 0) ans.len--;
		ans.len = max(ans.len, 1);
		return ans;
	}
	long long operator % (const long long &t) const {
		long long last = 0;
		Dec(i, len, 1) {
			last *= B;
			last = (a[i] + last) % t;
		}
		return last;
	}
	node operator ^ (const long long &t) const {
		node ans;
		For(i, 0, N - 1) ans.a[i] = 0;
		For(i, 1, len) ans.a[i] = a[i] * t;
		long long last = 0;
		ans.len = 1;
		int w = len + 5;
		For(i, 1, w) {
			ans.a[i] += last;
			last = ans.a[i] / B;
			ans.a[i] %= B;
			if (ans.a[i] != 0) ans.len = i;
		}
		return ans;
	}
};
void sti(char s[], int n, node &a) {
	int len = 0;
	memset(temp, 0, sizeof(temp));
	for (int i = n; i > 0; i -= W) {
		len++;
		For(j, max(1, i - W + 1), i) {
			a.a[len] *= 10;
			a.a[len] += s[j] - '0';
		}
	}
	a.len = len;
}
int get(int x) {
	if (x == 0) return 1;
	int len = 0;
	while (x)  {
		len++;
		x /= 10; 
	}
	return len;
}
void print(node A) {
	cout << A.a[A.len];
	Dec(i, A.len - 1, 1) {
		int ll = get(A.a[i]);
		For(j, ll + 1, 5) cout << 0;
		cout << A.a[i];
	}
}
int fac[15];
node T[15], F[15], TT, NN, MM;
char tt[N], nn[N], mm[N];
long long a[N];
int geta(int x) {
	if (x == 0) return a[3388];
	return a[x];
}
int main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	long long t;
	cin >> nn + 1 >> t >> mm + 1;
	For(i, 0, N - 1) NN.a[i] = 0;
	For(i, 0, N - 1) MM.a[i] = 0;
	int ln = strlen(nn + 1), lm = strlen(mm + 1);
	sti(nn, ln, NN);
	sti(mm, lm, MM);
	node NmM = NN;
	NmM = NmM - MM;
	int k = NmM.a[1];
	fac[0] = 1;
	For(i, 1, 8) fac[i] = fac[i - 1] * i;
	For(i, 0, 8) For(j, 0, N - 1) T[i].a[j] = 0;
	T[0].a[1] = 1;
	T[0].len = 1;
	For(i, 1, 8) T[i] = T[i - 1] ^ t;
	For(i, 0, 8) {
		For(j, 0, N - 1) F[i].a[j] = 0;
	}
	F[0].a[1] = 1;
	F[0].len = 1;
	node one;
	For(i, 0, N - 1) one.a[i] = 0;
	one.len = 1;
	one.a[1] = 1;
	node MMM = MM + one;
	For(i, 1, k) {
		F[i] = MMM;
		node MMMM = MMM;
		For(j, 2, i) {
			MMMM = MMMM - one;
			F[i] = F[i] * MMMM; 
		}
		MMM = MMM + one;
	}
	For(i, 0, k) {
		F[i] = F[i] / fac[i];
		F[i] = F[i] * T[i]; 
	}
	a[0] = 1;
	For(i, 1, 3388) a[i] = (a[i - 1] * 1234 + 5678) % 3389;
	node ans;
	For(i, 0, N - 1) ans.a[i] = 0;
	ans.a[1] = 0;
	ans.len = 1;
	int lll = 3388;
	For(i, 0, k) {
		int y = MM % lll;
		node now = F[i] ^ geta(y);
		ans = ans + now;
		MM = MM + one; 
	}
	print(ans);
	return 0;
}
```

细节一堆。
