### 题意

对于一个 $n$ 位三进制数 $a$（可以有前导零），设 $a_i$ 表示 $a$ 的第 $i$ 位（$a_1$ 表示 $a$ 的个位，以此类推）。令：
$$f(a)=\sum_{i=1}^{n}\sum_{j=i}^{n}3^{j-i}\times a_j$$

不难发现，$f(a)$ 表示路径终点点权为 $a$ 时，路径的点权和。

题意即求有多少个 $a$，满足 $f(a)$ 的三进制形如给定字符串。

### 思路

先对 $f(a)$ 变形，得：
$$f(a)=\sum_{i=1}^{n}(3^{i-1}\times \sum_{j=i}^n a_j)$$

于是，在不考虑 $f(a)$ 的进位的情况下，$f(a)$ 的第 $i$ 位就是 $a_i+a_{i+1}+\dots+a_n$。

由此，$f(a)$ 的某一位不仅受更低位产生的进位影响，也受更高位之和影响，这启发我们设计 DP 状态同时考虑这两个影响。

设 $f_{i,j,k}$ 表示 $a_{1\dots i}$ 已经确定，还未确定的部分数位和为 $j$，且相比于 $a_{1\dots i}$ 全部为零，$f(a)$ 的第 $i$ 位又额外向第 $i+1$ 位进了 $k$ 个数时的状态。

因为 $a_{1\dots i}$ 对 $f(a)$ 的贡献大小至多为这些位均为 $2$ 时的贡献，则：
$$S_{max}=\sum_{t=1}^{i}(3^t-1)<\frac{3^{i+1}-1}{2}<2\times 3^i$$
所以就算加上高位之和进位后的残留，$a_{1\dots i}$ 产生的进位至多为 $2$，即 $k\in\{0,1,2\}$，状态数为 $O(n^2)$。

还有一个问题，就是如何计算高位的和 $j$ 下放到低 $i$ 位对于 $f(a)$ 的第 $i+1$ 位原本能产生的进位。这是可以用等比数列求和公式在 $O(1)$ 时间内计算的，此处略去不表。代码中用 `calc` 函数表示这一结果。

状态转移方程见代码。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const int mod = 1e9+7,N = 2003;
int n, f[N][N*2][3];
char s[N];

int calc(int S,int w) {
	if(w>16) return int(S/2.0-0.1);
	return int(S/2.0-S/(2.0*pow(3,w)));
}

int main() {
	
	scanf("%d%s",&n,s+1);
	reverse(s+1,s+1+n);
	
	register int i,j,k,t,nx;
	for(i=0;i<=n*2;i++)
		f[0][i][0] = 1;
	
	for(i=0;i<n;i++) for(j=0;j<=2*(n-i);j++)
		for(k=0;k<=2;k++) if(f[i][j][k]) {
			for( t=0; t<=2 && t<=j; t++ ) {
				nx = k+(i?calc(j,i):0)+j;//表示f(a)的第i+1位的结果
				if( s[i+1]=='?' || (nx%3)==(s[i+1]-'0') )
					( f[i+1][j-t][nx/3-calc(j-t,i+1)]
						+= f[i][j][k] ) %= mod;
			}
		}
				
	printf("%d",f[n][0][0]);
	return 0;
}
```
