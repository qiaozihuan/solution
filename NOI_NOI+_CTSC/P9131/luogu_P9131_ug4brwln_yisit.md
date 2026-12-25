# P9131[USACO23FEB]Problem Setting P
~~题目说的很绕，意思就是所有**验题人都认为题目难度顺序单增**。~~

题目就不解释了，大家可以理解。
## 思路 1
大概是要做一个类似于半在线卷积的东西，只是在集合意义下。

考虑每次做完一层 popcount，然后再对这一层进行 FWT 之类的操作。

于是 $O(2^mm^2)$，~~然而我感觉 $O(3^m)$ 也可以~~通过了此题。
### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=2e6+10;
const int mod=1e9+7;
const int inf=1e9;
#define ll long long
#define pii pair<int,int>
#define fi first
#define se second
#define mkp make_pair
#define pb push_back
#define ppc(x) __builtin_popcount(x)
inline int read(){
	int x=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9'){x=(x<<1)+(x<<3)+c-'0';c=getchar();}
	return x*f;
}
int n,m,a[maxn],c[maxn],v[maxn],dp[21][1<<20];
int fac[maxn],inv[maxn],ifc[maxn],ans;
inline void add(int &x,int y){x=(x+y>=mod?x+y-mod:x+y);}
inline void FMT(int *f,int len){
	for(int i=2;i<=len;i<<=1)
		for(int j=0,p=i/2;j<len;j+=i)
			for(int k=j;k<j+p;k++)add(f[k+p],f[k]);
}
int main(){
	n=read(),m=read();
	for(int i=0;i<m;i++){
		for(int j=1;j<=n;j++){
			char ch=getchar();
			if(ch=='H')a[j]|=(1<<i);
		}getchar();
	}for(int i=1;i<=n;i++)c[a[i]]++;v[1]=1;
	for(int i=2;i<=n;i++)v[i]=1ll*(1+v[i-1])*i%mod;
	for(int i=0;i<=m;i++){
		for(int j=0;j<(1<<m);j++)if(ppc(j)==i){
			int sum=1;
			for(int k=0;k<i;k++)add(sum,dp[k][j]);
			dp[i][j]=1ll*sum*v[c[j]]%mod;
			add(ans,dp[i][j]);
		}FMT(dp[i],(1<<m));
	}printf("%d\n",ans);
	return 0;
}

```

### 代码解释

变量以及宏定义就不多解释了。

但是数组稍微解释一下：

-  `fac`,`inv`,`ifc` ：分别存储阶乘、逆元和阶乘逆元的数组。

-  `add` ：将 $y$ 加到 $x$ 上，并对 $mod$ 取模。

-   `FMT` ：快速沃尔什变换（Fast Walsh-Hadamard Transform），用于优化某些本题类型的动态规划问题.

-   使用二维数组 `dp` 进行动态规划，其中 $dp_{i,j}$ 表示选择 $i$ 个状态且状态集合为 $j$ 的方案数。

最后累加得出答案即可。
## 思路 2
把这一列题在审核的过程抽象化，每个时刻个裁判都处在两个状态之一：

则我们可以把这些裁判的状态压缩成一个的二进制数。

每次加入一个新题，新的题目对应的状态必定是原先状态的超集。

那么把维持集合不变的都压成一步，状压 `dp` 即可。

思路 2 只是稍微扩充一下大家的思路，代码就不放了。
