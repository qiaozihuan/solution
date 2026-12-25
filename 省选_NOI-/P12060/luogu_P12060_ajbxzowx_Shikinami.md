线性基好题啊。来篇简明的。

题目要求最小化异或出来的 01 串 $u$ 中 $1$ 的下标组成的序列字典序最小，不难想到直接从前往后贪心。

思考一下下标序列字典序最小的意义。首先如果长度不足 $m$，在序列尾部补 $0$ 直到长度为 $m$。

发现是考虑到 $u_i$ 的贡献（向下标序列尾部插入的数）时，尽可能贡献 $0$。此时会结束整个下标序列，但需要满足 $u_{i+1}\dots u_m$ 均为 $0$。其次尽可能让 $u_i=1$，使得贡献尽可能小，即贡献一个 $i$。如果都不行则考虑下一位。

我们需要快速处理异或，使用 bitset 建线性基。按照上述策略贪，对于每个前缀暴力判断后缀能否全 $0$，能则输出。这样时间复杂度 $O(\frac{nm^2+qm^3}{\omega})$。

***

考虑优化，可以发现判断后缀处出现了重复计算。首先线性基要用高消建，满足行简化阶梯形矩阵（主元之间独立），这样前缀中的基才不会影响到后缀中的主元。

这样处理之后，可以发现如果要满足后缀全 $0$，必须满足对于每一个主元 $i$，当且仅当 $t_i=1$ 时要异或上对应的基。这样才保证每一个主元都是 $0$，否则由于高消性质无法通过其他基控制。

于是每个基是否异或就都确定了，只需从后往前处理即可判断后缀是否归零。时间复杂度 $O(\frac{nm^2+qm^2}{\omega})$。

```cpp
#include <bits/stdc++.h>

using std::cin;
typedef long long ll;
constexpr int N=2e3+114;
int n,m,q;
std::bitset<N> s[N],t,f[N];
int id[N];
inline void get(std::bitset<N>&x)
{
	std::string s;
	cin>>s;
	x.reset();
	for(int i=0;i<m;i++)if(s[i]=='1')x[i]=1;
}

int main()
{
	cin.tie(nullptr)->sync_with_stdio(false);
	cin>>n>>m>>q;
	for(int i=1;i<=n;i++)get(s[i]);
	int row=1;
	for(int col=0;col<m&&row<=n;col++)
	{
		for(int i=row;i<=n;i++)
		{
			if(s[i][col])
			{
				std::swap(s[i],s[row]);
				break;
			}
		}
		if(!s[row][col])continue;
		for(int i=1;i<=n;i++)
		{
			if(i==row)continue;
			if(s[i][col])s[i]^=s[row];
		}
		id[col]=row;
		row++;
	}
	// fprintf(stderr,"%d %d %d\n",id[0],id[1],id[2]);
	for(;q--;)
	{
		get(t);
		for(int i=m-1;~i;i--)
		{
			f[i]=f[i+1];
			if(t[i]&&id[i])f[i]^=s[id[i]];
		}
		std::bitset<N> u=t;
		for(int i=0;i<m;i++)
		{
			if(((u^f[i])>>i).none()){u^=f[i];break;}
			if(!t[i]&&id[i])u^=s[id[i]];
		}
		for(int i=0;i<m;i++)printf("%d",int(u[i]));
		puts("");
	}
	return 0;
}
```
