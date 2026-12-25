结论：对于每个最终数组 $a_{1\cdots n}$（考虑顺序），出现概率是相同的。

**证明考虑转为方案数，然后组合意义拆贡献**：第一步将 $d$ 天分给 $n$ 个人，方案数为 $\frac{d!}{\prod(a_i-1)!}$。第二步考虑每个人内部，在第 $i$ 次增加 $1$ 时有 $i$ 种方案。方案数为 $(a_i-1)!$。最后每个 $a$ 都有 $d!$ 种方案。

将 $a_i-1$，现在要计算 $\sum a_i=d$ 的数组 $a$（考虑顺序），前 $k$ 大和的期望。

朴素背包 dp：不考虑顺序，从大往小往 $a$ 加入数，设 $f_{i,j,k}$：加入了 $[i,n]$，选了 $j$ 个数，$\sum a$ 为 $k$ 的期望答案。每次加入 $c_i$ 个 $i$（最后系数为 $\frac{n!}{\prod c_i!}$），在 $j\le r$ 的时候统计入答案。为了计算答案还需顺带 dp 概率。复杂度多了枚举 $i$ 的个数。

正解：枚举 $i=1\cdots n$，加入 $a\ge i$ 的个数 $s_i$。前 $r$ 大和可以自然地写作 $\sum\min(s_i,r)$，又可发现 $s_i$ 只需保证递减，到底是哪个 $i$ 没有关系。

设 $f_{j,k}$：上个 $s_i=j$，$\sum s$ 为 $k$ 的答案。转移时枚举 $s_{i+1}=j_0\le j$，系数为 $\binom j{j_0}$。还要维护 $g_{j,k}$ 代表概率。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define rep(i,a,b) for(int i = (a);i <= (b);++i)
#define Rep(i,a,b) for(int i = (a);i >= (b);--i)

using ld = double;

const int N = 505;

int n,d,r;
ld C[N][N],f[N][N],g[N][N],F,G;

int main(){
	scanf("%d%d%d",&n,&d,&r);
	rep(i,0,N - 1) rep(j,0,i) C[i][j] = j ? C[i - 1][j] + C[i - 1][j - 1] : 1;
	f[0][n] = 1;
	rep(i,0,d - 1) rep(j,1,n) rep(k,1,j){
		f[i + k][k] += f[i][j] * C[j][k];
		g[i + k][k] += g[i][j] * C[j][k] + min(k,r) * f[i][j] * C[j][k];
	}
	rep(i,1,n) F += f[d][i],G += g[d][i];
	printf("%.8lf\n",G / F + r);
	return 0;
}
```
