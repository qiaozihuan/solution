设 $H=\max h_i$。

某模拟赛把此题加强到了 $n=2000$，所以这是一篇时间复杂度为 $O\left(\dfrac{n^2H^2}w\right)$ 的题解。

注意到，一个位置的存水量等于前缀最大值与后缀最大值的最小值减当前位置的高度，这启发我们按照 $h_i$ 从大向小 DP，但是此时要向两边 DP，考虑能不能变成向一边 DP。

找到整个序列的最高点，若其不在最左侧，找到其左侧不能存水的最近位置，将其交换，容易发现这不影响存水量，因此可以设最高点一定在最左侧。

然后就可以设 DP 状态：$f_{i,k,j}$ 表示考虑了前 $i$ 大的 $h_i$，当前存水量为 $j$，当前空余位置有 $k$ 个位置若安放柱子会对存水量造成影响（即后缀单调不升的最后一个位置）是否可行，下文用 $1$ 代表可行用 $0$ 代表不可行。

初始状态为 $f_{1,0,0}=1$。

转移，可将第 $i+1$ 个柱子放在 $k$ 个位置中，即 $f_{i,k,j}\to f_{i+1,k-1,j-h_{i+1}}$。

也可将第 $i+1$ 个柱子放在与最后一个柱子间有 $l$ 单位的位置，此时 $f_{i,k,j}\to f_{i+1,k+l,j+l\cdot h_{i+1}}$。

此时直接 DP 的时间复杂度为 $O(n^4H)$，注意到状态只有 0/1，考虑用 bitset 压掉最后一维，时间复杂度为 $O\left(\dfrac{n^4H}w\right)$，观察复杂度瓶颈的代码：

```cpp
bitset < V > f[2][N]; // 滚动数组
...
for (int k = 0; k + i <= n; k++) {
    for (int l = 0; i + 1 + k + l <= n; l++) {
        f[1][k + l] |= f[0][k] << (l * h[i + 1]);
    }
}
```

可以用扫描线的思路优化：

```cpp
bitset < V > f[2][N], g;
...
g.reset();
for (int sum = 0; i + 1 + sum <= n; sum++) {
    g <<= h[i + 1];
    g |= f[0][sum];
    f[1][sum] |= g;
}
```

此时时间复杂度降为 $O\left(\dfrac{n^3H}w\right)$，已经可以通过此题。

考虑进一步优化，注意到 $h_i\le50$，考虑将 $h_i$ 相同的 DP 转移压缩成一步，即可做到 $O\left(\dfrac{n^2H^2}w\right)$。

```cpp
#include <cstdio>
#include <bitset>
#include <algorithm>
using namespace std;
const int N = 2005, V = 100005;
int h[N], cnt[55];
bitset < V > f[2][N], g;
int main() {
	int n;
	scanf("%d", &n);
	for (int i = 1; i <= n; i++) {
		scanf("%d", &h[i]);
	}
	sort(h + 1, h + n + 1);
	reverse(h + 1, h + n + 1);
	for (int i = 2; i <= n; i++) {
		cnt[h[i]]++;
	}
	f[0][0][0] = true;
	int now = 1;
	for (int i = 50; i >= 1; i--) {
		if (cnt[i] == 0) {
			continue;
		}
		for (int j = 0; j <= n; j++) {
			f[1][j].reset();
		}
		now += cnt[i];
		g.reset();
		for (int j = 0; j <= cnt[i]; j++) {
			g |= f[0][j] >> (i * j);
		}
		for (int sum = 0; ; sum++) {
			f[1][sum] = g;
			if (now + sum == n) {
				break;
			}
			g <<= i;
			g |= f[0][sum + 1 + cnt[i]] >> (i * cnt[i]);
		}
		for (int j = 0; j <= n - now; j++) {
			f[0][j] = f[1][j];
		}
	}
	for (int i = 0; i <= n * 50; i++) {
		if (f[0][0][i]) {
			printf("%d ", i);
		}
	}
	return 0;
}
```
