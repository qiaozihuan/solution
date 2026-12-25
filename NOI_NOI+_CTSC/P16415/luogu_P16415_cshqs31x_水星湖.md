最终得到字符串的每个字符都对应 $S$ 的一个区间。随便写个暴力发现长度等于 $4$ 的 01 串都存在变成单个 0 或者单个 1 的方案。每次操作长度减少 $1$，所以长度 $\ge 4$ 的都存在变成单个 0 或者单个 1 的方案。

考虑怎么判定 $S$ 能否变成 $T$。设 $f_i$ 为最小的 $j$ 满足 $S[1,j]$ 可以变为 $T[1,i]$。贪心的匹配 $T$ 是错的，但是注意到长度为 $4$ 就一定合法了，最多只会多选两个。再记录两个 bool 表示 $S[1,f_{i}+1],S[1,f_i+2]$ 是否可以变成 $T[1,i]$ 即可。

类似 dp of dp 把这三个东西放到状态里面，由于不关心 $T$ 的长度，可以直接设 $g_{i,x,y}$ 表示最短的可以变成 $T$ 的前缀为 $S[1,i]$ 的 $T$ 有多少个，$x,y$ 为记录 $i+1,i+2$ 是否合法的两个 bool。

代码中在 $S$ 后面加 4 个 0 是为了防止 trans 越界，统计答案的时候限制了 $i$ 的范围所以不会影响答案。

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

#define int long long
const int N = 2e5 + 5, mod = 998244353;
string s;
int f[N][2][2], n;
void add(int &x, int y) {
	x += y;
	if(x >= mod) x -= mod;
}
string ban0[] = {"1", "00", "010"};
string ban1[] = {"0", "01", "10", "11", "000", "101", "111"};
bool ok(int l, int r, int o) {
	if(l > r) return 0;
	if(r - l + 1 >= 4) return 1;
	string t = s.substr(l, r - l + 1);
	if(o == 1) {
		for(auto &x : ban1) if(t == x) return 0;
	} else {
		for(auto &x : ban0) if(t == x) return 0;
	}
	return 1;
}
array<int, 3> trans(int x, int y, int z, int o) {
	int a, b, c;
	for(int i = x + 1; i <= x + 4; i++) {
		if(ok(x + 1, i, o) || (y && ok(x + 2, i, o)) || (z && ok(x + 3, i, o))) {
			a = i;
			break;
		}
	}
	b = (ok(x + 1, a + 1, o) || (y && ok(x + 2, a + 1, o)) || (z && ok(x + 3, a + 1, o)));
	c = (ok(x + 1, a + 2, o) || (y && ok(x + 2, a + 2, o)) || (z && ok(x + 3, a + 2, o)));
	return {a, b, c};
}
void solve() {
	int ans = 0;
	cin >> n;
	for(int i = 0; i <= n; i++)
		f[i][0][0] = f[i][0][1] = f[i][1][0] = f[i][1][1] = 0;
	cin >> s; s = " " + s + "0000";
	f[0][0][0] = 1;
	for(int i = 0; i <= n; i++) {
		for(int j = 0; j < 2; j++) {
			for(int k = 0; k < 2; k++) {
				for(int o = 0; o < 2; o++) {
					auto [x, y, z] = trans(i, j, k, o);
					add(f[x][y][z], f[i][j][k]);
				}
                if(i == 0) continue;
				if((i == n) || (i == n - 1 && j) || (i == n - 2 && k) || i < n - 2)
					add(ans, f[i][j][k]);
			}
		}
	}
	cout << ans << '\n';
}
void main() {

	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	int t; cin >> t;
	while(t--) solve();

}

#undef int

}


int main()
{
	z::main();
	return 0;
}

```
