# Solution

先把所有牛和牛棚放一起按从小到大的顺序排序。

注意到未分配的牛棚一定都在未分配的牛的前面，考虑 $\texttt{DP}$。

设 $f_{i,j,0/1}$ 表示当前考虑到前 $i$ 个牛 / 牛棚，有 $j$ 个强制匹配的牛还未匹配，没有 / 有强制不匹配的牛。

考虑转移，如果第 $i$ 个是牛，对于状态 $f_{i,j,0}$，由于 $i$ 必须要匹配，$f_{i,j,0}=f_{i-1,j-1,0}$，对于状态 $f_{i,j,1}$，$i$ 可以匹配也可以不匹配，$f_{i,j,1}=f_{i-1,j,0}+f_{i-1,j,1}+f_{i-1,j-1,1}$。

如果第 $i$ 个是牛棚，对于状态 $f_{i,j,0}$，$i$ 可以和前面的牛匹配，也可以不匹配，匹配就可以选择和前面的 $j+1$ 头牛中的一头进行匹配，$f_{i,j,0}=f_{i-1,j,0}+(j+1)f_{i-1,j+1,0}$，对于状态 $f_{i,j,1}$，$i$ 必须和前面的牛匹配，$f_{i,j,1}=(j+1)f_{i-1,j+1,1}$。

答案为 $f_{2n,0,0}+f_{2n,0,1}$，时间复杂度 $O(n^2)$。

# Code
```c++
#include<bits/stdc++.h>
#define P pair<int,bool>
#define w first
#define o second
using namespace std;
const int N=3002,mod=1e9+7;
int n,f[N+N][N][2];
P a[N+N];

int read() {
	int x=0; char c=0; while (!isdigit(c) ) c=getchar();
	while (isdigit(c) ) x=(x<<3)+(x<<1)+(c&15),c=getchar();
	return x;
}
int main()
{
	n=read();
	for (int i=1;i<=n;i++) a[i]={read(),0};
	for (int i=1;i<=n;i++) a[n+i]={read(),1};
	sort(a+1,a+n+n+1),f[0][0][0]=1;
	for (int i=1;i<=n<<1;i++) for (int j=0;j<=n;j++)
	if (a[i].o) f[i][j][0]=(f[i-1][j][0]+1ll*(j+1)*f[i-1][j+1][0]%mod)%mod,f[i][j][1]=1ll*(j+1)*f[i-1][j+1][1]%mod;
	else f[i][j][0]=j?f[i-1][j-1][0]:0,f[i][j][1]=( (f[i-1][j][0]+f[i-1][j][1])%mod+(j?f[i-1][j-1][1]:0) )%mod;
	printf("%d",(f[n+n][0][0]+f[n+n][0][1])%mod);
	return 0;
}
```
