做的很快乐。

首先一眼的随机化。肯定枚举每个串，关键在于如何快速而不失正确性的判断。

# 做法1

我们首先就有一个很显然的 $O(\frac{n^3}{w})$ 的做法。考虑给每个串搞出 $4$ 个 bitset。分别表示该位是否为 ```A``` 或 ```G``` 或 ```C``` 或 ```T```。简单异或即可。

可惜数据范围大了点。进行一个简单的随机打乱序列即可轻松拿到 $94$ 分。没通过一是因为非了点，二是因为字符集大小太小很容易卡掉。

复杂度最坏 $O(\frac{n^3}{w})$。

```cpp
const char ch[] = "ATGC";

int n, m, k, seq[N + 5];
char s[N + 5];
bitset<N> b[N + 5][4];
bool ok[N + 5];

int main()
{
	srand(time(NULL));
	rd(n, m, k);
	for (int i = 1; i <= n; ++i) {
		scanf("%s", s);
		seq[i] = i;
		for (int j = 0; j < m; ++j) {
			for (int o = 0; o < 4; ++o) {
				b[i][o][j] = s[j] == ch[o];
			}
		}
	}
	random_shuffle(seq + 1, seq + 1 + n);
	
	for (int i = 1; i <= n; ++i) {
		if (ok[seq[i]]) {
			continue;
		}
		for (int j = 1; j <= n; ++j) {
			if (i == j) {
				continue;
			}
			int res = 0;
			for (int o = 0; o < 4; ++o) {
				res += (b[seq[i]][o] ^ b[seq[j]][o]).count();
			}
			if ((res >> 1) != k) {
				ok[seq[i]] = ok[seq[j]] = true;
				break;
			}
		}
		if (!ok[seq[i]]) {
			printf("%d\n", seq[i]);
			return 0;
		}
	}
    return 0;
}
```

# 做法2

想一下它的必要条件。发现差异的和是很容易统计的。

是不是一定有差异的和为 $(n-1)k$。

但是这也是很容易卡掉的。怎么办？随机分成 $B$ 组，每组分别判断。$B=30$ 即可通过此题。

复杂度 $O(Bn^2)$。$B$ 当然越大越正确性越高。

还有一种方法是随机赋权，不再赘述。

```cpp
const char ch[] = "ATGC";

int n, m, k, sz[T + 5], cnt[T + 5][N + 5][4], b[N + 5];
int str[N + 5][N + 5];
char s[N + 5];
bool ok[N + 5];

int main()
{
	srand(time(NULL));
	rd(n, m, k);
	for (int i = 1; i <= n; ++i) {
		scanf("%s", s);
		b[i] = rand() % T;
		++sz[b[i]];
		for (int j = 0; j < m; ++j) {
			for (int o = 0; o < 4; ++o) {
				if (ch[o] == s[j]) {
					++cnt[b[i]][j][o];
					str[i][j] = o;
					break;
				}
			}
		}
	}
	for (int i = 1; i <= n; ++i) {
		bool flag = true;
		for (int o = 0; o < T; ++o) {
			int t = (m - k) * sz[o];
			if (b[i] == o) {
				t += k;
			}
			for (int j = 0; j < m; ++j) {
				t -= cnt[o][j][str[i][j]];
			}
			if (t) {
				flag = false;
				break;
			}
		}
		if (flag) {
			printf("%d\n", i);
			return 0;
		}
	}
    return 0;
}
```
