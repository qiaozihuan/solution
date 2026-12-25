[题目链接](https://www.luogu.com.cn/problem/P9258)

容斥做法对我这种退役多时，脑子有点不太好使的老年选手有点太过超前了，怎么办呢？

我们可以来点不需要脑子的简单做法。

## 基本思想

首先考虑暴力。每次把所求的两个串拼接到一起，直接 dp。根据本质不同子序列类题目的通用做法，设 $dp_{j,0/1,k}$ 表示 dp 处理到第 $j$ 个字符，最后一个字符是 L 或者 P，目前 L 的个数减去 P 的个数是 $k$ 的方案数。

由于要求本质不同，所以我们对于每一种子序列，在它出现的最靠后的位置统计它。规定每次只能从目前的最后一个 L 和最后一个 P 转移。就能保证统计到所有子序列。每个串的 dp 复杂度是 $O(|S|^2)$ 的，总复杂度 $O(n^2|S|^2)$，无法通过本题。

注意到可以滚动数组，空间复杂度可以做到 $O(|S|)$ 。

```cpp
for(int j = 1; j <= len[i]; j++) {
	memset(tmp, 0, sizeof tmp);
	for(int k = 0; k < N - 1; k++) {
		int w = Add(dp[i][0][k], dp[i][1][k]);
		if(arr[i][j] == 'L') {
			tmp[0][k + 1] = w; 
			tmp[1][k] = dp[i][1][k];
		}
		else {
			if(k) {
				tmp[1][k - 1] = w;
			}
			tmp[0][k] = dp[i][0][k];
		}
	}
	if(arr[i][j] == 'L') {
		Inc(tmp[0][1], 1);
	}
	memcpy(dp[i], tmp, sizeof tmp);
}
```

我们思考这个做法为什么很浪费时间。对于一个拼接的串，它的第一部分其实每次的 dp 都一样。并且如果把第一部分运行结束后的的 dp 数组视为 $2|S|$ 个变量，在第一部分变化时，第二部分可以视为 **对这些变量执行了相同的线性变换**，我们要做的就是根据这个思想分别处理两个部分，然后简单合并即可。

## 具体实现

显然我们只用求出最后的 $dp_{|S|,1,0}$。那么我们就把 $dp_{|S|,1,0}$ 写成 $k_1x_1 + k_2x_2 + \cdots + k_nx_n + b$ 的形式。初始化 $f_{|S|,1,0}$ 为1，把第一次 dp 的贡献方式完全倒转过来，逆推 $k_1\sim k_n$ 。每一次逆推的复杂度是 $O(|S|^2)$ 的。

注意到其实我们不用单独求出 $b$，因为根据我们的 dp 过程，b 的本质是 **起点不在第一部分的所有串的数量**，那么就是第二部分单独的 $dp_{|S|,1,0}$。所以其实 $k_1x_1 + k_2x_2 + \cdots + k_nx_n$ 是求出了 **起点在第一部分的所有串的数量**。

最后枚举两个部分，用 $f_{|S_2|,0/1,k}$ 乘上 $dp_{|S_1|,0/1,k}$ 累加即可。

复杂度 $O(n^2|S| + n|S|^2)$。

## code:

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int P = 1e9+7;
const int N = 605;
template<typename T>inline void read(T &a)
{
	a = 0;
	int f = 1;
	char c = getchar();
	while(!isdigit(c))
	{
		if(c == '-')	f = -1;
		c = getchar();
	}
	while(isdigit(c))
		a = a * 10 + c - 48,c = getchar();
	a *= f;
}

template<typename T,typename ...L> inline void read(T &a,L &...l)
{
	read(a),read(l...);
}

inline int Mul(int a, int b) {
	return (long long)a * b % P;
} 

inline int Add(int a, int b) {
	return a + b >= P ? a + b - P : a + b;
}

inline void Inc(int &a, int b) {
	a = Add(a, b);
}

int n, dp[N][2][N], f[N][2][N], tmp[2][N], ans[N][N], len[N];
char arr[N][N];

int main() {
	read(n);
	for(int i = 1; i <= n; i++) {
		scanf("%s", arr[i] + 1);
		len[i] = strlen(arr[i] + 1);
	}
	
	for(int i = 1; i <= n; i++) {
		for(int j = 1; j <= len[i]; j++) {
			memset(tmp, 0, sizeof tmp);
			for(int k = 0; k < N - 1; k++) {
				int w = Add(dp[i][0][k], dp[i][1][k]);
				if(arr[i][j] == 'L') {
					tmp[0][k + 1] = w; 
					tmp[1][k] = dp[i][1][k];
				}
				else {
					if(k) {
						tmp[1][k - 1] = w;
					}
					tmp[0][k] = dp[i][0][k];
				}
			}
			if(arr[i][j] == 'L') {
				Inc(tmp[0][1], 1);
			}
			memcpy(dp[i], tmp, sizeof tmp);
		}
	}
	
	//计算最后每个位置贡献到ans的系数。
	
	for(int i = 1; i <= n; i++) {
		f[i][0][0] = f[i][1][0] = 1;
		for(int j = len[i]; j >= 1; j--) {
			memset(tmp, 0, sizeof tmp);
			for(int k = 0; k < N - 1; k++) {
				if(arr[i][j] == 'L') {
					if(k) {
						Inc(tmp[0][k - 1], f[i][0][k]); 
						Inc(tmp[1][k - 1], f[i][0][k]);
					}
					Inc(tmp[1][k], f[i][1][k]); 
				}
				else {
					Inc(tmp[0][k + 1], f[i][1][k]);
					Inc(tmp[1][k + 1], f[i][1][k]);
					Inc(tmp[0][k], f[i][0][k]);
				}
			}
			memcpy(f[i], tmp, sizeof tmp); 
		}
	} 
	
	for(int i = 1; i <= n; i++) {
		for(int j = 1; j <= n; j++) {
			for(int k = 0; k < N; k++) {
				Inc(ans[i][j], Add(Mul(dp[i][0][k], f[j][0][k]), Mul(dp[i][1][k], f[j][1][k])));
			}
			Inc(ans[i][j], dp[j][1][0]);//在右边已经出现过 
			printf("%d ", ans[i][j]);
		}
		puts("");
	}
}
```
