除夕快乐喵。

题意即问有多少个排列满足 LIS 长度为 $k$ 且其中一个 LIS 为 $a$。

先想一个弱化问题，有多少个排列 LIS 长度为 $k$？

考虑逐个插入数并维护 dp 数组。因为要求了其中一个序列，从 $1\sim n$ 插入每个数会方便很多。$dp_{m,i}$ 代表目前插入了 $1\sim m$，最后一个数下标**不超过** $i$ 的 LIS 长度。

如果把 $m+1$ 插入在第 $x$ 个数之后（从 $0$ 标号），则有转移式：

$$
dp_{m+1,i}=
\begin{cases}
dp_{m,i}, & i<x,\\
dp_{m,i-1}+1, & i=x, \\
\max\{dp_{m+1,x},dp_{m,i-1}\}, & i>x.
\end{cases}
$$

容易发现 $dp_m$ 的差分数组是 01 数组。在差分数组上刻画插入数的过程：

- 把 $dp_m$ 拆分成 $l=dp_{m,0\sim x-1}$ 和 $r=dp_{m,x\sim m-1}$ 两部分。
- 在 $l$ 后插入一个 $1$，删除 $r$ 的第一个 $1$。
- 再把 $l,r$ 重新拼起来。

于是可以用一个二进制数存储 $dp_m$。设 $f_{i,w}$ 表示插入了 $i$ 个数，$dp_i$ 的差分数组为 $w$ 的方案数。如上转移完记录 $\operatorname{popcount}=k$ 的答案即可解决弱化版问题。

要求其中一个 LIS 为 $a$，可以再开一个维度记录上一个在 $a$ 中的数的出现位置，即状态变为 $f_{i,j,w}$。转移是简单的。

状态数其实是 $O(n2^n)$ 的，转移 $O(n)$，总复杂度 $O(n^22^n)$ 可过。

::::info[完整代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define CKE if(CHECK)
#define FRE if(FIL)
using namespace std;
const int N=15;
const int CHECK=0,FIL=0;int read();
int n,m,ps[N+1],f[N+1][N+1][1<<N];
signed main(){
	n=read();m=read();
	for(int i=1;i<=m;i++)
		ps[read()]=i;
	f[1][0][1]=1;
	for(int t=1;t<n;t++){
		for(int i=0;i<t;i++){
			for(int w=1;w<(1<<t);w++){
				int ad=f[t][i][w];if(!ad) continue;
				for(int j=0;j<=t;j++){
					if(ps[t+1]>1 && j<=i) continue;
					int lw=w&((1<<j)-1);
					int rw=w>>j;rw-=(rw&-rw);
					int nw=lw+(1<<j)+(rw<<(j+1));
					f[t+1][ps[t+1]?j:(i+(j<=i))][nw]+=ad;
				}
			}
		}
	}
	int res=0;
	for(int i=0;i<n;i++) for(int j=1;j<(1<<n);j++)
		if(__builtin_popcount(j)==m) res+=f[n][i][j];
	printf("%lld\n",res);
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}
```
::::
