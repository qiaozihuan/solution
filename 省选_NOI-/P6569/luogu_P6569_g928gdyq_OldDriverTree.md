怎么题解区大部分都是人类智慧啊/jk。

本文讲解 `bitset` 优化做法。

# Solution
可以发现 $f_{x,k}$ 就等于从 $x$ 开始走恰好 $k$ 步能到的点（不同路径到同一个点算多个点）的异或和。

那么对于每个询问，只需要求出 $1$ 到每个点恰好走 $a_i$ 步的方案数，再把方案数为奇数的异或起来就是答案。

这个就和 [AT_dp_r](https://www.luogu.com.cn/problem/AT_dp_r) 做法一样，矩阵加速即可，时间复杂度为 $O(qn^3\log a)$，这个时间复杂度显然过不了，考虑优化。

可以发现答案只和方案数的 **奇偶性** 有关，考虑把矩阵改成存方案数的奇偶性。

考虑矩阵乘法式子的变化，可以发现加法得到的的奇偶性就和 $\operatorname{xor}$ 相同，乘法得到的奇偶性就和 $\operatorname{and}$ 相同。

那么式子就变成了 $C_{x,y}=\operatorname{xor}_{z=1}^n A_{x,z}\operatorname{and} B_{z,y}$。

考虑 `bitset` 优化矩阵乘法：把矩阵的存储改成 $n$ 个 `bitset`。

由于矩阵的第二维是 `bitset`，能快速处理，那么就枚举两个矩阵的第一维。

考虑枚举 $x$ 和 $z$，式子就变成了如果 $A_{x,z}=1$，那么就把 $C_x$ 的每一位异或上 $B_z$ 对应的位置。

时间复杂度为 $O(q\dfrac{n^3}w\log a)$，可以通过。

# Code
```c++
#include<bits/stdc++.h>
#define int unsigned
using namespace std;
const int N=101;
int n,m,q,a[N];

int read() {
	int x=0; char c=0; while (!isdigit(c) ) c=getchar();
	while (isdigit(c) ) x=(x<<3)+(x<<1)+(c&15),c=getchar(); 
	return x;
}
struct Matrix
{
	bitset<N> a[N];
	Matrix() { for (int i=1;i<=n;i++) a[i].reset(); }
	void I() { for (int i=1;i<=n;i++) a[i][i]=1; }
	Matrix friend operator *(Matrix a,Matrix b)
	{
		Matrix c;
		for (int i=1;i<=n;i++)
			for (int k=1;k<=n;k++)
				if (a.a[i][k]) c.a[i]^=b.a[k];
		return c;
	}
	Matrix friend operator ^(Matrix a,int b)
	{
		Matrix ans; ans.I();
		while (b) {
			if (b&1) ans=ans*a;
			a=a*a,b>>=1;
		}
		return ans;
	}
}ans,base;

main()
{
	n=read(),m=read(),q=read();
	for (int i=1;i<=n;i++) a[i]=read();
	while (m--) {
		int x=read(),y=read();
		base.a[x][y]=base.a[y][x]=1;
	}
	while (q--) {
		ans=base^read(); int res=0;
		for (int i=1;i<=n;i++) if (ans.a[1][i]) res^=a[i];
		printf("%u\n",res);
	}
	return 0;
}
```
