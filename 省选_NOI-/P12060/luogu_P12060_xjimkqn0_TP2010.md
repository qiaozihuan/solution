## 前言

\~\~线代好难！\~\~最近再练线性基的题，寻得一道好题，思如泉涌，~~一发上去取得 0 分的好成绩，蒻~~。

题解区 dalao 都言简意赅，不禁献上一片题解~~为了咕值~~。

## 题面 (简化版)

[P12060 \[THUPC 2025 决赛\] Now or Never](https://www.luogu.com.cn/problem/P12060)

给定 $n$ 个长度为 $m$ 的 01 串 $S_i$，有 $q$ 次询问：

每次询问给出一个长度为 $m$ 的 01 串 $T$, 求某个 $S$ 的子集与 $T$ 的异或和，得到的的 01 串 $U$，使得 $U$ 中 1 的位置组成的序列 $f$ 的字典序最小。

##### $1 \le n,m,q,\le 2000$。

## 思路

首先，拆解一下字典序最小这个条件，明确求解的方向。与二进制数的直接大小不同，字典序的相对大小取决于第一个不同位置的相对大小。

对于 $11001$ 和 $10101$ 这两个结果，明显前者更优。也就是说，在前缀部分相同的情况下，要让 1 尽可能靠前。然而，全 0 的后缀是一种特殊情况，比其他后缀都要优，那么应该先考虑是否可以让后缀全 0，如果可以则直接取到，否则，尽量使最靠前的位置为 1，这样可排掉其他更劣的情况，因为这一位如果不取 1，那么字典序中的这一位会被更大的位置替代，就不优了。

对于 $S$ 的子集，我们关注的只是它的异或和，并不关注它本身。为了得到它的异或和的全集，我们可以考虑建线性基。同时由于 $m$ 偏大，无法压缩到 32 位或者是 64 位整型变量中，我们需要使用 bitset 来存储线性基。

于是我们得到了一个直观的做法，枚举 $T$ 的每一位 $i$，先判断是否可以使 $T[i,m]$ 都为 0，如果可以，直接得到答案；否则，如果可以使第 $i$ 位为 1，则把第 $i$ 位异或成 1。

时间复杂度为 $O( \frac{nm^2+qm^3}{w})$。

::::info[暴力 Code:]

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=2005;
typedef bitset<N> bit;
int n,m,q,k;
char s[N];
bit a[N],p[N];
//a表示S集合，p表示线性基
void gauss()
{
	for (int i=1;i<=m;i++)
	{
		k++; 
		for (int j=k+1;j<=n;j++) 
			if (a[j][i]==1)
			{
				swap(a[k],a[j]);
				break;
			}
		if (a[k][i]==0) 
		{
			k--;
			continue; 
		}
		for (int j=1;j<=n;j++)
			if (j!=k&&a[j][i]==1) a[j]^=a[k]; 
		if (k==n) break;
	}

	for (int i=1;i<=k;i++)
	{
		int j=i;
		while (!a[i][j]) j++;
		p[j]=a[i];
	}

}//高斯消元建线性基
void print(bit x)
{
	for (int i=1;i<=m;i++) printf("%d",x[i]?1:0);
	printf("\n");
}//输出bitset
int main()
{
	scanf("%d%d%d",&n,&m,&q);
	for (int i=1;i<=n;i++)
	{
		scanf("%s",s+1);
		for (int j=1;j<=m;j++) a[i].set(j,s[j]-'0');
	}
	gauss();

//	for (int i=1;i<=k;i++)
//	{
//		printf("K%d: ",i);
//		for (int j=1;j<=m;j++) printf("%d",a[i][j]?1:0);
//		printf("\n");
//	}
//	printf("\n");

	while (q--)
	{
		bit b;
		bool vis=0;
		scanf("%s",s+1);
		for (int j=1;j<=m;j++) b.set(j,s[j]-'0');
		for (int i=1;i<=m&&!vis;i++)
		{
			bit x=b;
			bool flag=1;
			for (int j=i;j<=m&&flag;j++)
				if (x[j]==1) 
				{
					if (p[j][j]) x^=p[j];//尝试用线性基消去后缀中的1
					else flag=0;
				} 
			if (flag) print(x),vis=1;//若后缀可以全零，则直接输出
			else if (p[i][i]&&!b[i]) b^=p[i];//尽量使靠前位是1
		}
		if (!vis) print(b);
	}
	return 0;
}
```

::::

当我毫无希望的交上这份无脑的暴力时，惊奇地发现居然过了 35 个点，只有一个点 TLE，但看到捆绑的 [0 分](https://www.luogu.com.cn/record/231739998)，直接炸缸。

考虑优化，发现时间占比中查询占比较大，有 $O( \frac{qm^3}{w})$，尝试优化掉一个 $m$。

bitset 的 $\frac{m}{w}$ 优化不掉，外层循环枚举位数 $m$ 也是必要的，而内层循环不断判断后缀全零是否可行，注意到后缀之间都有重叠，极有可能被优化。

考虑 $O(1)$ 判断后缀全零。在循环之前，从最后一位往前得出最有可能的后缀 $hz_i$。我们直接在 $T$ 中为 $T_i=1$ 的位置用对应的线性基 p \[i] 把 $hz_i$ 中的第 $i$ 位放 1，如果为 0 显然是不可行的，因为每一位线性基都唯一，所以暴力程序所异或了的基和 $hz$ 中异或的相同，那么 $hz$ 其实就是唯一可行解，复杂度为 $O(\frac{m^2}{w})$。

因为线性基的性质，除了 $p[i]$，其他的基第 $i$ 位都是 0，所以后放的基不会影响之前指定放的 1，那么可以保证正确性。

有了 $hz$ 数组，就可以通过比对 $T$ 的后缀和 $hz$，$O(1)$ 判断，但是 $T$ 不是字符串，不方便得到后缀，要运用位运算的性质来做。$O(m)$ 预处理一个后缀全 1 串 $cut$，把 $T$ 按位与 $cut$ 就可以得到 $T$ 的后缀，同时减少 1 的数量，来缩减后缀。

时间复杂度优化到 $O( \frac{nm^2+qm^2}{w})$。

::::info[Code:]

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=2005;
typedef bitset<N> bit;
int n,m,q,k;
char s[N];
bit a[N],p[N],hz[N];
//hz为可行后缀
void gauss()
{
	for (int i=1;i<=m;i++)
	{
		k++; 
		for (int j=k+1;j<=n;j++) 
			if (a[j][i]==1)
			{
				swap(a[k],a[j]);
				break;
			}
		if (a[k][i]==0) 
		{
			k--;
			continue; 
		}
		for (int j=1;j<=n;j++)
			if (j!=k&&a[j][i]==1) a[j]^=a[k]; 
		if (k==n) break;
	}
	for (int i=1;i<=k;i++)
	{
		int j=i;
		while (!a[i][j]) j++;
		p[j]=a[i];
	}
}
void print(bit x)
{
	for (int i=1;i<=m;i++) printf("%d",x[i]?1:0);
	printf("\n");
}
int main()
{
	scanf("%d%d%d",&n,&m,&q);
	for (int i=1;i<=n;i++)
	{
		scanf("%s",s+1);
		for (int j=1;j<=m;j++) a[i].set(j,s[j]-'0');
	}
	gauss();
//	for (int i=1;i<=k;i++)
//	{
//		printf("K%d: ",i);
//		for (int j=1;j<=m;j++) printf("%d",a[i][j]?1:0);
//		printf("\n");
//	}
//	printf("\n");
	while (q--)
	{
		bit b,cut,x;
		scanf("%s",s+1);
		for (int j=1;j<=m;j++) b.set(j,s[j]-'0');
		for (int j=m;j>=1;j--)
		{
			hz[j]=hz[j+1];
			if (p[j][j]&&b[j]) hz[j]^=p[j];//Ti为1则需要置1
		}
		x=b;
		for (int j=1;j<=m;j++) cut.set(j,1);
		for (int i=0;i<=m;i++)
		{
			if (i)
			{
				if (!x[i]&&p[i][i]) x^=p[i];
			}
			if ((x&cut)==hz[i+1])//O(1)比对
			{
				x^=hz[i+1];
				break;
			}
			cut[i+1]=0;//缩减后缀
		}
		print(x);
	}
	return 0;
}
```
::::

用时 15ms , 内存 848.00KB。
