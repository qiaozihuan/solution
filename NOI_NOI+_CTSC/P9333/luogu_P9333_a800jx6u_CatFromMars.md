被 cornercase 杀爆了，特此写题解，警钟敲烂。

很容易发现到，对于 $i$ 为主席，去掉它的提案。剩下的提案次数 $> \lfloor{\dfrac{n}{2}}\rfloor$ 就肯定能选上，小于就肯定不行，因此有用的只有恰好等于 $\lfloor{\dfrac{n}{2}}\rfloor$ 的情况。~~所以这个看上去就很有性质的除以 2 骗哥们呢。~~

然后问题就化成很典的形式，我们令 $B_i$ 为每个人提案，$A_i$ 为其补集，令 $x$ 为主席，$S_x$ 为恰好等于 $\lfloor\dfrac{n}{2}\rfloor$ 的提案集合。则是要求出 $\max\{\operatorname{popcount}(S_x\&A_y), y\not=x\}$。这个 $y\not=x$ 可以通过记录最大值和次大值消掉这条约束，所以只需要求出 $\max\{\operatorname{popcount}(S_x\&A_y)\}$ 即可（次大值同理）。

这是一个很经典的高维前缀和形式，但是我对这个并不太熟悉，所以要详细的说下 qwq。接下来我们认为二进制数最低位为 1（这样就会有一个 $0$ 作为空位了）。$f(i, T)$ 代表 $1\sim i$ 位中，与 $T$ 的前 $1\sim i$ 位与的 $\operatorname{popcount}$ 最大值。$T$ 的后 $(i + 1)\sim m$ 位代表原始的 $A_i$。

转移的时候考虑 $T$ 的第 $i$ 是否为 $1$，再讨论 $A$ 的第 $i$ 位是否为 $1$。根据定义很容易写出转移，比如 $T$ 的第 $i$ 位和 $A$ 的第 $i$ 位均为 $1$，那么 $f[i, T]$ 可以用 $f[i - 1, T] + 1$ 转移。详见注释。

一个卡了我很久的 corner case：边界条件显然是 $f(0, A_i) = 0$。但是如果 $A_i$ 出现了两次及以上，那么次大值也要赋为 $0$！能犯这种错误我也是神人了。樂。

```cpp
#include <bits/stdc++.h>
#define popc __builtin_popcount
using namespace std;
const int L = 23;
const int N = 5e5;
const int inf = 1e5;
int f[2][(1 << L) + 3][2];
int n, m;
int B[N + 10], A[N + 10], cnt[L + 3];
void upd(int i, int j, int val) {
//f[i][j][0] 最大，f[i][j][1] 次大
	if(val >= f[i][j][0]) {
		f[i][j][1] = f[i][j][0];
		f[i][j][0] = val;
	}
	else if(val > f[i][j][1]) 
		f[i][j][1] = val;
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for(int i = 1; i <= n; i++) {
		int x = 0;
		for(int j = 0; j < m; j++) {
			cin >> x;
			B[i] |= (x * (1 << j));
			cnt[j] += x;
		}
		A[i] = (1 << m) - 1 - B[i];
	}

	memset(f, -0x3f, sizeof(f));
	for(int i = 1; i <= n; i++) {
		if(!f[0][A[i]][0]) f[0][A[i]][1] = 0;
//杀爆我的 corner case
		f[0][A[i]][0] = 0;
	}

	for(int i = 1; i <= m; i++) {
		for(int S = 0; S < (1 << m); S++)
			f[i % 2][S][0] = f[i % 2][S][1] = -inf;
		for(int S = 0; S < (1 << m); S++) {
			if((S >> (i - 1)) & 1) {
				upd(i % 2, S, f[(i - 1) % 2][S][0] + 1);//S 第 i 位 1，A 第 i 位 1
				upd(i % 2, S, f[(i - 1) % 2][S][1] + 1);
				upd(i % 2, S, f[(i - 1) % 2][S ^ (1 << (i - 1))][0]);//S 第 i 位 1，A 第 i 位 0
				upd(i % 2, S, f[(i - 1) % 2][S ^ (1 << (i - 1))][1]);
			}
			else {
				upd(i % 2, S, f[(i - 1) % 2][S ^ (1 << (i - 1))][0]);//S 第 i 位 0，A 第 i 位 1
				upd(i % 2, S, f[(i - 1) % 2][S ^ (1 << (i - 1))][1]);
				upd(i % 2, S, f[(i - 1) % 2][S][0]);//S 第 i 位 0，A 第 i 位 0
				upd(i % 2, S, f[(i - 1) % 2][S][1]);
			}
		}
	}
	for(int i = 1; i <= n; i++) {
		int re = 0, S = 0;
		for(int k = 0; k < m; k++) {
			int w = cnt[k] - ((B[i] >> k) & 1);
			if(w > n / 2) re++;
			else if(w == n / 2) S |= (1 << k);
		}

		int pc = popc(S & A[i]);
		int a = f[m % 2][S][0], b = f[m % 2][S][1];
		if(a == pc) a = b;
		cout << a + re << '\n';
	}
}
```
