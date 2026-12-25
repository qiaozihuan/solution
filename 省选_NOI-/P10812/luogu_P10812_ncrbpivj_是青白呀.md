当我们在一个点 $x$ 时，我们有 $3$ 种可行方案：

- 直接跳到某个因子处；
- 往 $1$ 方向走若干步，走到 $1$ 或在中间的某个位置跳因子；
- 往 $n$ 的方向走若干步，然后跳因子。这种情况由于前面走过一些位置，所以往回走的步数是有限制的，并且只能跳到 $<x$ 的因子处。

三个操作都有“跳因子”的步骤，不妨先设 $f_{i,j}$ 表示下一步是从 $i$ 开始跳因子，且跳到 $1\sim j$ 的方案数。对于答案，可以设 $dp_{i,j}$ 表示现在在 $i$，往回走最多走到 $j$ 的方案数。对于 $f_{i,j}$，有 $i>j$；对于 $dp_{i,j}$，有 $i\leq j$。

两者可以互相转移：

- $f_{i,j}=\sum_{k\leq j,i\bmod x=0}dp_{k,j}$；


- $dp_{i,j}=\sum_{k=2}^{i-1}f_{k,k-1}+\sum_{k=i}^jf_{k,i-1}+1$，其中前一部分表示向 $1$ 方向走；后一个部分表示向 $n$ 方向走或直接跳因子，最后一个 $+1$ 是直接走回到 $1$ 而不跳因子的方案。

可以先枚举 $j$，再枚举 $i$，逐个转移，复杂度是 $O(n^3)$。

可以用 $sum1_i=\sum_{j=2}^if_{j,j-1}$ 和 $sum2_{i,j}=\sum_{k=j+1}^if_{k,j}$ 两个前缀和数组辅助转移，使得 $dp$ 能够 $O(1)$ 转移；对于 $f$ 数组，用调和级数的复杂度暴力枚举即可。

总复杂度为 $O(n^2\log n)$，不难通过。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) x*2
#define rs(x) x*2+1
#define lowbit(x) x&(-x)
#define pii pair<int,int>
#define mp make_pair
#define fir first
#define sec second
#define qingbai 666
using namespace std;
typedef long long ll;
const int N=5005,M=3e5+5,mo=1e9+7,inf=1e9+7,bs=19491001;
const double eps=1e-8;
inline void read(int &p){
	int x=0,w=1;
	char ch=getchar();
	while(!isdigit(ch)){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
int n,p;
int dp[N][N],f[N][N],sum1[N],sum2[N][N];
signed main(){
	read(n),read(p);
	rep(i,1,n){
		dp[1][i]=1;
		rep(j,1,i-1){
			f[i][j]=1;
			if(i==j+1)sum1[i]=(sum1[i-1]+f[i][j])%p;
			sum2[i][j]=(sum2[i-1][j]+f[i][j])%p;
		}
	}
	rep(j,1,n){
		rep(i,2,n){
			if(i>j){//此处的 f 合法且更新完毕 
				if(i==j+1)sum1[i]=(sum1[i-1]+f[i][j])%p;
				sum2[i][j]=(sum2[i-1][j]+f[i][j])%p;
			}
			else{//此处的 dpi,j 合法 
				dp[i][j]=(sum1[i-1]+sum2[j][i-1]+1)%p;
				for(int k=i*2;k<=n;k+=i)
				    if(k>j)f[k][j]+=dp[i][j],f[k][j]%=p;
			}
		}
	}
	printf("%d\n",dp[n][n]);
	return 0;
}
```
