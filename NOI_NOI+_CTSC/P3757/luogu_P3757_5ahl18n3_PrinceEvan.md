首先可以把序列建成一棵二叉树，然后对于这种排列计数问题，有个很经典的套路是先假设排列为空，然后往排列里不断加数，这样就可以结合组合数学计算。树上排列计数大概也是这样。

设 $f_{x,i}$ 表示以 $x$ 为根的子树中 $x$ 为 $i$，注意这是排列是 $1 \sim siz_x$。然后就是一个类似树形背包的问题，两个排列合并可以用查板法计算。

~~题解好像太短了，所以具体讲一下转移。~~ 假设 $y$ 为 $x$ 的儿子，合并前 $x$ 是 $i$，$y$ 是 $j$，合并后 $x$ 是 $k$。若 $x<y$，则 $k \in [i,i+j)$，转移就是把排列 $1 \sim siz_x$（$siz_x$ 是合并前的）和排列 $1 \sim siz_y$，合并，要求排列 $1 \sim siz_y$ 中 $<x$ 的有 $k-i$ 个数，转移：

$$f_{x,k} \leftarrow f_{x,i} \times f_{y,j} \times \binom{k-1}{i-1} \times \binom{siz_x+siz_y-k}{siz_x-1}$$

$x>y$ 时 $k \in [i+j,i+siz_y]$，其它完全一样。

时间复杂度 $O(n^3)$。

::::success[代码]

```cpp
#include <bits/stdc++.h>

using namespace std;

const int maxn = 105;
const int mod = 1e9 + 7;

int n, siz[maxn], C[maxn][maxn];
int f[maxn][maxn], g[maxn];
char s[maxn];

inline void getadd(int &a, int b) {
	a += b;
	if(a >= mod) a -= mod;
}

int main() {
	scanf("%d", &n);
	scanf("%s", s + 2);
	C[0][0] = 1;
	for(int i = 1; i <= n; i++) {
		f[i][1] = siz[i] = C[i][0] = 1;
		for(int j = 1; j <= i; j++) C[i][j] = (C[i - 1][j] + C[i - 1][j - 1]) % mod;
	}
	for(int y = n; y > 1; y--) {
		int x = (y >> 1);
		for(int i = 1; i <= siz[x]; i++) g[i] = f[x][i], f[x][i] = 0;
		for(int i = 1; i <= siz[x]; i++) {
			for(int j = 1; j <= siz[y]; j++) {
				int val = 1ll * g[i] * f[y][j] % mod;
				if(s[y] == '<') for(int k = i; k < i + j; k++)
					getadd(f[x][k], 1ll * val * C[k - 1][i - 1] % mod * C[siz[x] + siz[y] - k][siz[x] - i] % mod);
				else for(int k = i + j; k <= i + siz[y]; k++)
					getadd(f[x][k], 1ll * val * C[k - 1][i - 1] % mod * C[siz[x] + siz[y] - k][siz[x] - i] % mod);
			}
		}
		siz[x] += siz[y];
	}
	int res = 0;
	for(int i = 1; i <= n; i++) getadd(res, f[1][i]);
	printf("%d\n", res);
	return 0;
}
```

::::
