很明显，我们可以按顺序枚举每一个格子放什么字母，也可以按顺序枚举每一个字母放什么格子，但都会超时。

我们考虑优化上面的第二个暴力。注意到因为是按顺序填的字母，所以填好了的字母的上面和左边的肯定填了字母，也就是说填了的字母都在一个连通块内，并且第一行填了的数量肯定不少于第二行填了的数量，以此类推。

根据上面这个性质，我们可以 dp。令 $dp_{a, b, c, d, e}$ 表示第一行填了 $a$ 个，第二行填了 $b$ 个，第三行填了 $c$ 个，第四行填了 $d$ 个，第五行填了 $e$ 个的合法矩阵数。在记忆化搜索的过程中，要保证 $a \ge b \ge c \ge d \ge e$。这样我们就可以求出在一定限制下的矩阵数了。

接下来是最后一步。怎么用矩阵数来求出字符串或编号呢？我们可以用逼近法。拿给字符串求编号举例。设这个字符串为 $s_0 s_1 \cdots s_{24}$。我们在第 $i$ 位依次填上比 $s_i$ 小的字母，用答案去累加。这样我们就能求出这个字符串 $s$ 前有多少个字符串了。给编号求字符串同理，每一位上枚举每一个字母，找到满足条件的最大字母即可。

```cpp
#include <bits/stdc++.h>
#define ft first
#define sd second
#define endl '\n'
#define pb push_back
#define md make_pair
#define gc() getchar()
#define pc(ch) putchar(ch)
#define umap unordered_map
#define pque priority_queue
using namespace std;
typedef double db;
typedef long long ll;
typedef unsigned long long ull;
typedef __int128 bint;
typedef pair<int, int> pii;
typedef pair<pii, int> pi1;
typedef pair<pii, pii> pi2;
const ll INF = 0x3f3f3f3f;
inline ll read()
{
	ll res = 0, f = 1;
	char ch = gc();
	while (ch < '0' || ch > '9') f = (ch == '-' ? -1 : f), ch = gc();
	while (ch >= '0' && ch <= '9') res = (res << 1) + (res << 3) + (ch ^ 48), ch = gc();
	return res * f;
}
inline void write(ll x)
{
	if (x < 0) x = -x, pc('-');
	if (x > 9) write(x / 10);
	pc(x % 10 + '0');
}
inline void writech(ll x, char ch) { write(x), pc(ch); }
char task;
int n;
string ed;
bool vis[26];
int cnt;
int dp[6][6][6][6][6];
int s[26];
bool check(int pos, int ch) { return s[pos] == -1 || s[pos] == ch; }
int dfs(int step, int a, int b, int c, int d, int e)
{
	if (step == 25) return 1;
	if (dp[a][b][c][d][e]) return dp[a][b][c][d][e];
	int res = 0;
	if (a < 5 && check(a, step)) res += dfs(step + 1, a + 1, b, c, d, e);
	if (b < a && check(b + 5, step)) res += dfs(step + 1, a, b + 1, c, d, e);
	if (c < b && check(c + 10, step)) res += dfs(step + 1, a, b, c + 1, d, e);
	if (d < c && check(d + 15, step)) res += dfs(step + 1, a, b, c, d + 1, e);
	if (e < d && check(e + 20, step)) res += dfs(step + 1, a, b, c, d, e + 1);
	return dp[a][b][c][d][e] = res;
}
int main()
{
	memset(s, -1, sizeof(s));
	cin >> task;
	if (task == 'N')
	{
		n = read();
		int sum = 0;
		for (int i = 0; i < 25; i++)
		{
			for (s[i] = 0; ; s[i]++)
			{
                memset(dp, 0, sizeof(dp));
				int res = dfs(0, 0, 0, 0, 0, 0);
				if (sum + res >= n) break;
				sum += res; 
			}
		}
		for (int i = 0; i < 25; i++) pc(s[i] + 'A');
	}
	else
	{
		cin >> ed;
		int sum = 0;
		for (int i = 0; i < 25; i++)
		{
			for (s[i] = 0; s[i] < ed[i] - 'A'; s[i]++)
			{
				memset(dp, 0, sizeof(dp));
				sum += dfs(0, 0, 0, 0, 0, 0);
			}
		}
		write(sum + 1);
	}
	return 0;
}
```
