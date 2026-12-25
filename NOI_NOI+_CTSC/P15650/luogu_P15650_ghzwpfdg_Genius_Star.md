场上挂了个大的分。

### 思路：

首先你只要不瞎猜答案形式（像第一篇猜对了另说），想到可以 dp 就是可以做的。

你考虑如何刻画一个 $t$ 在后面添加 $0/1$ 后比 $s$ 小的子串数量，容易发现比 $s$ 小的子串 $h$ 有两种情况：

- $h$ 是 $s$ 的一个**真前缀**。

- $h$ 的形式为：存在一个 $s$ 的前缀 $s[1 : i] = h[1 : i]$ 且 $s_i = 1, h_i = 0$，后面字符随意。

那么在 $t$ 后面添加字符时，考虑一定是其后缀与 $s$ 前缀的匹配，于是想到 kmp，维护当前匹配位置 $i$，同时考虑第二种情况的子串，还需要维护一个 $j$ 表示前面第二种情况的触发的次数（那么每次往后面添加字符一定会至少添加 $j$ 个子串比 $s$ 小），还有一个 $k$ 表示当前总共有多少个比 $s$ 小的子串，最后维护个 $0/1$ 表示 $s$ 是否在 $t$ 出现过即可。

于是 $dp_{i, j, k, 0/1}$ 的状态就定义好了，考虑转移：

- 若添加 $0$：递归 $i$ 的 $nxt_i$ 使得 $s_{i + 1} = 0$ 即可；同理，还需要计算添加 $0$ 后第二种情况新的触发次数，也是递归 $i$ 的 $nxt_i$ 求有多少个 $i$ 满足 $s_{i + 1} = 1$；以及第一种情况的数量，显然是当前匹配位置 $i'$ 的深度。

$$dp(p0_i, j + num_i, k + (j + num_i) + dep_{p0_i}, 0 / 1) \gets dp(i, j, k, 0/1) + 1$$

- 若添加 $1$：递归 $i$ 的 $nxt_i$ 使得 $s_{i + 1} = 1$ 即可；第二种情况不会触发；只有第一种情况的数量，也是当前匹配位置 $i'$ 的深度。

$$dp(p1_i, j, k + j + dep_{p1_i}, 0 / 1) \gets dp(i, j, k, 0/1) + 1$$

里面 $0/1$ 是好判断的，就不说了。

乍一看状态都是 $O(nk^2)$，但是实际上你发现第二种情况若触发 $n$ 次，那么给第三维的贡献至少是 $\frac{n(n + 1)}{2}$，于是可以降到 $O(nk \sqrt k)$，可以通过。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define fi first
#define se second
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const int N = 205, M = 85, K = 3030;
inline ll read(){
	ll x = 0, f = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		if(c == '-')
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
struct Node{
	short now, num, sum;
	short pre;
	bool flag;
}pre[N][M][K][2];
short c, T, n, kk;
string s;
bool vis[N][M][K][2];
int nxt[N], num[N], dep[N], p0[N], p1[N];
inline void solve(){
	memset(vis, 0, sizeof(vis));
	n = read(), kk = read();
	cin >> s;
	s = " " + s;
	for(int i = 2; i <= n; ++i){
		int x = nxt[i - 1];
		while(x && s[x + 1] != s[i])
		  x = nxt[x];
		if(s[x + 1] == s[i])
		  nxt[i] = x + 1;
		else
		  nxt[i] = 0;
	}
	num[0] = (s[1] == '1');
	for(int i = 1; i <= n; ++i){
		num[i] = num[nxt[i]] + (i < n && s[i + 1] == '1');
		dep[i] = dep[nxt[i]] + (i < n);		
	}
	p0[0] = p1[0] = 0;
	for(int i = 0; i <= n; ++i){
		p0[i] = (i < n && s[i + 1] == '0') ? (i + 1) : p0[nxt[i]];
		p1[i] = (i < n && s[i + 1] == '1') ? (i + 1) : p1[nxt[i]];
	}
	bool is = 0;
	Node st;
	queue<Node> Q;
	vis[0][0][0][0] = 1;
	Q.push({0, 0, 0, 0, 0});
	while(!Q.empty()){
		auto t = Q.front();
		Q.pop();
		short i = t.now, j = t.num, k = t.sum;
//		assert(i <= n);
		bool flag = t.flag;
//		cerr << i << ' ' << j << ' ' << k << ' ' << flag  << '\n';
		if(flag && k == kk){
			is = 1;
			st = {i, j, k, 0, flag};
			break;
		}
		short ni = p0[i], nj = j + num[i], nk = k + dep[ni] + nj;
		bool nflag = flag | (ni == n);
//		cerr << "add0: " << ni << ' ' << nj << ' ' << nk << ' ' << nflag << '\n';
		if(!vis[ni][nj][nk][nflag] && nk <= kk){
			vis[ni][nj][nk][nflag] = 1;
			pre[ni][nj][nk][nflag] = {i, j, k, 0, flag};
			Q.push({ni, nj, nk, 0, nflag});
		}
		ni = p1[i], nj = j, nk = k + dep[ni] + nj;
		nflag = flag | (ni == n);
//		cerr << "add1: " << ni << ' ' << nj << ' ' << nk << ' ' << nflag << '\n';
		if(!vis[ni][nj][nk][nflag] && nk <= kk){
			vis[ni][nj][nk][nflag] = 1;
			pre[ni][nj][nk][nflag] = {i, j, k, 1, flag};
			Q.push({ni, nj, nk, 1, nflag});
		}		
	}
	if(!is){
		puts("Impossible");
		return ;
	}
	short i = st.now, j = st.num, k = st.sum;
	bool flag = st.flag;
	string ans;
	while(i || j || k || flag){
//		cerr << i << ' ' << j << ' ' << k << ' ' << flag << '\n';
		auto t = pre[i][j][k][flag];
		ans.push_back(char(t.pre + '0'));
		i = t.now, j = t.num, k = t.sum;
		flag = t.flag;
//		cerr << i << '\n';
	}
	reverse(ans.begin(), ans.end());
	printf("%s\n", ans.c_str());
}
int main(){
//	freopen("string.in", "r", stdin);
//	freopen("string.out", "w", stdout);
//	string s = " 12345";
//	cerr << ((string)"10" < (string)"101") << '\n';
	c = read(), T = read();
	while(T--)
		solve();
	return 0;
}
```
