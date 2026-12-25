模拟赛考了这题，感觉很厉害啊！

由于 $S$ 的每一个子串都有可能进入剪贴板然后进行粘贴，所以我们只单纯地设一维状态显然是不好解决的。于是我们考虑区间 DP，设 $f_{l, r}$ 表示想要拼出 $S[l \sim r]$ 子串所需要的最少代价。很显然有转移 $f_{l, r} + A \rightarrow f_{l, r + 1}$，同理，我们也可以在前端进行插入字符的操作（相当于在后面的操作之前先进行一个插入字符操作），所以有转移 $f_{l, r} + A \rightarrow f_{l - 1, r}$。

我们发现这个时候我们 $A$ 操作的转移已经刻画完了，因此考虑刻画 $B, C$ 操作的转移。

可以观察到，如果我们选择使用 $B, C$ 操作，那么我们一定会尽可能多地粘贴，这样一定更优，因此我们最后拼出来的字符串形如 ```...Y..YY..YYY.Y..``` 的形式，中间进行一些粘贴然后空位用 $A$ 操作补全。由于我们已经有了在两端进行 $A$ 操作的转移，所以现在如果状态 $f_{l, r}$ 可以通过 $B, C$ 操作转移到 $f_{x, y}$，我们可以强制令 $S[x \sim x + r - l] = S[y - r + l \sim y] = S[l \sim r]$，并且 $x + r - l < y - r + l$，相当于钦定 $S[x \sim y]$ 两端都出现了一个 $S[l \sim r]$，这样不会影响我们的转移正确性，因为往两边加零散字符的情况会被 $A$ 操作的转移考虑到。我们也可以同时钦定如果一个字符串中间有粘贴 $Y$ 的操作，那么一定是剪切它的最右边的那个 $Y$ 进行粘贴。有如上两个条件，我们的 $f_{l, r}$ 只需要转移到 $f_{i, r} (i < l)$ 即可，这样我们就不需要枚举右端点了。

接下来我们考虑每个 $f_{l, r}$ 具体会转移到哪些 $f_{i, r}$，并且怎么转移。由上面的钦定可知，$i$ 必须满足 $S[l \sim r]$ 子串在 $S$ 中有一个起始位置是 $i$，并且 $i + r - l < l$。有了这个条件，我们就可以 $O(n^3)$ 转移了：设 $i$ 到 $r$ 中最多能选出 $cc$ 个不交的起始位置，那转移就是 $f_{l, r} + B + cc \times C + (r - i + 1 - cc \times (r - l + 1)) \rightarrow f_{i, r}$（应该挺显然）。

但是这个复杂度依然不能接受。这个时候我们可以作出一个重要观察：若存在 $i, j(i < j)$ 满足 $i, j$ 都满足上面的条件，并且 $i + r - l > j$，那么只需要在选择 $f_{j, r}$ 转移即可。形象化的说，如果有两个左端点对应的串有交，那么这两个左端点只需要选更大的那个即可。这也是很好理解的，因为有交，所以两个位置必然只能粘贴一个，而剩下的零散字符个数是相等的所以代价是相同的，那选择最靠近右端点的显然最优。有了这个条件，我们的转移就能够做到 $O(n^2 \log n)$，因为每个右端点的总枚举量是调和级数级别的。然后这个时候我们还需要处理出每一个子串在某个前缀中最靠后的起始位置。这个东西显然可以直接 SAM 加线段树合并求一求，但是鉴于我不是很会写 SAM，于是我选择使用哈希，给所有子串重标号然后用 vector 存起始位置，查的时候用 ``lower_bound()`` 查前驱就行。时间复杂度是 $O(n^2 \log^2 n)$。但是呢，这个题模数开小了很容易被卡，于是只能找一个 $10^{12}$ 级别的大质数来当模数，然后里面的运算用 ```__int128```。结果这就搞的常数巨大，最后几乎是卡线过的。

Upd：好像其实并不是卡了哈希，而是我写法太劣了。如果你使用 ```unsigned long long``` 自然溢出并且使用 ```unordered_map``` 来存位置的话，可以做到基本上严格的 $O(n^2 \log n)$，而且常数超小，只用跑 $270ms$。代码作了更新。

```cpp
#include<bits/stdc++.h>
#define pb push_back
#define ll long long
#define ull unsigned long long

using namespace std;

const int N = 2511;
const ll inf = 1e17;

int n;
string S;
ll f[N][N];
ll A, B, C;
int pre[N][N]; 
ull p = 131;
ull H[N], ppow[N];
int tot = 0, tk;
unordered_map<ull, int> Ma;

void prework() {
	ppow[0] = 1;
	for(int i = 1; i <= N - 5; ++i) ppow[i] = ppow[i - 1] * p;
	for(int i = 1; i <= n; ++i) H[i] = (H[i - 1] * p + (S[i - 1] - 'a' + 1));
	return;
}

inline ull getHsh(int l, int r) {
	return (H[r] - H[l - 1] * ppow[r - l + 1]);
}

int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n >> S;
	cin >> A >> B >> C;
	for(int i = 0; i <= n; ++i) {
		for(int j = 0; j <= n; ++j) f[i][j] = inf;
	}
	prework();
	for(int len = 1; len <= n; ++len) { 
        Ma.clear();
        for(int r = len; r <= n; ++r) {
            int l = r - len + 1;
            if(l - len >= 1) Ma[getHsh(l - len, l - 1)] = l - len;
            pre[l][r] = Ma[getHsh(l, r)];
        } 
    }
	for(int i = 1; i <= n; ++i) f[i][i] = A;
	for(int len = 1; len <= n - 1; ++len) {
		for(int r = len; r <= n; ++r) {
			int l = r - len + 1; 
			f[l - 1][r] = min(f[l - 1][r], f[l][r] + A);
			f[l][r + 1] = min(f[l][r + 1], f[l][r] + A);
			ll cc = 1; int t = pre[l][r];
			while(t) {
				cc++; 
				f[t][r] = min(f[t][r], f[l][r] + B + cc * C + (r - t + 1 - cc * len) * A); 
                t = pre[t][t + len - 1];
			}
		}
	}
	cout << f[1][n] << '\n';
	return 0;
}
```
