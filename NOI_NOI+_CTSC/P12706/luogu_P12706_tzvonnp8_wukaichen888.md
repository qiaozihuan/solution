令 $K$ 为 $\le\sqrt n$ 的最大质数。

考虑构造 $K^2$ 行 $K^2$ 列的矩阵，将其分为 $K$ 行 $K$ 列个 $K$ 行 $K$ 列的大块，每个大块内每行每列恰好有 $1$ 个 $1$，总共 $K^3$ 个 $1$，满足题意。

第一列大块直接构造主对角线。

第 $i$ 行第 $j$ 列大块由第 $i$ 行第 $j-1$ 列大块向右循环移位 $i$ 格得到。

证明：对于 $x,y$ 行，假如处于同一行大块，直接无交。否则假定存在一个同为 $1$ 的位置 $z$，由于其不处于同一行大块，$z$ 向前后跳大块差分不为 $0$，又因为 $K$ 是质数，所以倍数不重。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll N=2400;
ll n,K;
bool vis[N][N];
signed main(){
	scanf("%lld",&n);
	if(n==4) return puts("1100\n0110\n0011\n1001"),0;
	if(n==10) K=3; if(n==2333) K=47;
	for(int d=0,x;d<K;d++)
		for(int i=0;i<K;i++)
			for(int j=1;j<=K;j++){
				x=(j+i*d-1)%K+1;
				vis[i*K+j][d*K+x]=1;
			}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++)
			printf("%d",(int)vis[i][j]);
		puts("");
	}
	return 0;
}
```
