### 思路
提供另一种动态 dp 做法

首先考虑线性递推式，我们设 $f_{i,0/1/2}$ 分别为 $a_{i-1}$ 和 $a_i$ 之间填的 $+/-/\times$ 的表达式总和。

容易得到以下式子

$$\begin{cases}f_{i,0} = f_{i-1,0}+f_{i-1,1}+f_{i-1,2}+a_i\times3^{i-2}\\f_{i,1} = f_{i-1,0}+f_{i-1,1}+f_{i-1,2}-a_i\times3^{i-2}\end{cases}$$

但是 $f_{i,2}$ 似乎因为乘法的优先级较高而难以处理，那我们先不考虑 $a_{i-2}$ 和 $a_{i-1}$ 之间为 $\times$，即连乘的情况，考虑 $a_{i-2}$ 和  $a_{i-1}$ 之间填的为 $+/-$，那么这时有 

$$f_{i,2} = f_{i-1,0}-a_{i-1}\times3^{i-2}+a_{i-1}\times a_i\times3^{i-2}+f_{i-1,1}+a_{i-1}\times3^{i-2}-a_{i-1}\times a_i\times3^{i-2}$$

发现后面的都消掉了，即 $f_{i,2} = f_{i-1,0}+f_{i-1,1}$ 。

现在考虑连乘的情况，设连乘的第一个乘号在第 j 位出现，即 $a_j\times a_{j+1}\times \dots\times a_i$，那么此时 $f_{i,2}$ 要加上 $f_{j-1,0}+f_{j-1,1}$，类比上面两个数相乘，后面那一坨连乘的贡献都能消掉，同时还有一种情况是从 $a_1$ 一直乘到 $a_i$，此时的贡献为 $\prod\limits_{j=1}^i a_i$，所以得出最终式子 
$$f_{i,2} = \sum\limits_{j = 2}^{i-1} f_{j,0}+f_{j,1} + \prod\limits_{j=1}^i a_i$$ 

这两个东西一个前缀和，一个前缀积，扫的时候同时计算出来就好，此时时间复杂度 $O(nq)$，50pts [代码](https://www.luogu.com.cn/record/147986766) 。

考虑给他弄成矩阵相乘，令 $s1  = \sum\limits_{j = 2}^{i-1} f_{j,0}+f_{j,1},s2 = \prod\limits_{j=1}^i a_i$，容易得到转移矩阵

$$\begin{bmatrix}f_{i-1,0}&f_{i-1,1}&f_{i-1,2}&s1&s2&3^{i-2}\end{bmatrix} \times \begin{bmatrix}1&1&0&2&0&0\\1&1&0&2&0&0\\1&1&0&2&0&0\\0&0&1&1&0&0\\0&0&a_i&0&a_i&0\\a_i&-a_i&0&0&0&3\end{bmatrix} = \begin{bmatrix}f_{i,0}&f_{i,1}&f_{i,2}&s1&s2&3^{i-1}\end{bmatrix}$$

值得注意

$$s1 = s1+f_{i,0}+f_{i,1} = s1+2\times(f_{i-1,0}+f_{i-1,1}+f_{i-1,2})$$

$$f_{i,2} = s1+s2\times a_i$$ 

最后用线段树维护矩阵乘积即可，甚至只用写单点修改。

### code

因为我们有着优秀的 $6^3$ 的常数，所以记得吸氧
```cpp
#include <bits/stdc++.h>
#define LL long long

using namespace std;

const int P = 1e9+7,N = 1e5+5;
int n;

struct squ
{
	LL a[6][6];
	squ(){memset(a,0,sizeof(a));}
	void set(){a[0][0] = a[0][1] = a[1][0] = a[1][1] = a[2][0] = a[2][1] = a[3][2] = a[3][3] = 1,a[0][3] = a[1][3] = a[2][3] = 2,a[5][5] = 3;}
	void build(int k){a[5][0] = a[4][2] = a[4][4] = k,a[5][1] = -k;}
	squ operator *(const squ &b) const
	{
		squ c;
		for (int k = 0;k < 6;k++)
			for (int i = 0;i < 6;i++)
				for (int j = 0;j < 6;j++)
					c.a[i][j] = (c.a[i][j]+a[i][k]*b.a[k][j])%P;
		return c;
	}
}a[N],E;

struct tree{int l,r;squ t;}tr[N<<2];

void build(int l,int r,int i)
{
	tr[i].l = l,tr[i].r = r;
	if (l == r) return void(tr[i].t = a[l]);
	int mid = (l+r)>>1;
	build(l,mid,i<<1),build(mid+1,r,i<<1|1);
	tr[i].t = tr[i<<1].t*tr[i<<1|1].t;
}

void M(int p,int k,int i)
{
	if (tr[i].l == tr[i].r) return void(tr[i].t.build(k));
	if (p <= tr[i<<1].r) M(p,k,i<<1);
	else M(p,k,i<<1|1);
	tr[i].t = tr[i<<1].t*tr[i<<1|1].t;
}

int main()
{
	ios::sync_with_stdio(0);
	int Q;cin >> n >> Q;
	E.a[0][5] = 1;
	for (int i = 1,k;i <= n;i++)
	{
		cin >> k;
		if (i == 1) E.a[0][0] = E.a[0][4] = k;
		else {a[i-1].set();a[i-1].build(k);}
	}
	build(1,n-1,1);
	while(Q--)
	{
		int t,v;cin >> t >> v;
		if (t == 1) E.a[0][0] = E.a[0][4] = v;
		else M(t-1,v,1);
		squ ans = E*tr[1].t;
		cout << ((ans.a[0][0]+ans.a[0][1]+ans.a[0][2])%P+P)%P << '\n';
	}
	return 0;
}
```

### Extra
如果你不想吸氧，[Link](https://www.luogu.com.cn/record/148037000)，采用了[这篇博客](https://www.luogu.com.cn/blog/188286/solution-p4340)中的小优化。
