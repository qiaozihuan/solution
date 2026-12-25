考虑 dp，设 $dp_{i,j,k,0/1/2}$ 表示前 $i+j+k$ 个字符中，有 $i$ 个为 `R`，有 $j$ 个为 `Y`，有 $k$ 个为 `G`，且最后一个为 `R`/`Y`/`G` 的最小步数。

考虑如何转移，不妨设下一个选择的字符为 `R`，显然是将第 $i+1$ 个 `R` 移动到第 $i+j+k+1$ 位，即用 $\min(dp_{i,j,k,1},dp_{i,j,k,2})+w$，其中 $w$ 为转移的贡献。

计算贡献是简单的，手玩一下发现在一个字符之后的情况是不会影响该字符的答案。所以 $w$ 即为原字符串在该字符之前且没有确定位置的字符数量。形式化的，设当前字符前有 $a$ 个 `R`，$b$ 个 `Y`，$c$ 个 `G`，则上述转移方程的 $w=\max(0,a-i)+\max(0,b-j)+\max(0,c-k)$，注意到若当前字符为 `R`，第一项的值为 $0$，可以省略，其他也同理。

最后考虑初值，$dp_{0,0,0,0},dp_{0,0,0,1},dp_{0,0,0,2}$ 都为 $0$，其他都为 $\inf$。

于是就做完了，时空复杂度均为 $O(n^3)$，空间复杂度好像可以优化到 $O(n^2)$。

### 代码


```cpp
#include<bits/stdc++.h>
#define ll long long
#define re register
using namespace std;
inline ll read(){
	ll res=0ll,f=1;
	char c;
	for(;(c=getchar())<'0'||c>'9';c=='-'?f=-f:0);
	while(c>='0' && c<='9') res=(res<<1) + (res<<3) + c-'0',c=getchar();
	return res*f;
}
inline ll Max(re ll x,re ll y){return x>y?x:y;}
inline ll Min(re ll x,re ll y){return x<y?x:y;}
inline void cmax(re auto &x,re auto y){x=Max(x,y);}
inline void cmin(re auto &x,re auto y){x=Min(x,y);}
/*-----------------*/
const int N=410;
const int inf=1e9;
int n,dp[N][N][N][3];char s[N];
int x,a[N][3],y,b[N][3],z,c[N][3];
int main(){
	n=read();scanf("%s",s+1);
	for(re int i=1;i<=n;i++)
		if(s[i]=='R')
			a[++x][0]=i,a[x][1]=y,a[x][2]=z;
		else if(s[i]=='Y')
			b[++y][0]=i,b[y][1]=x,b[y][2]=z;
		else
			c[++z][0]=i,c[z][1]=x,c[z][2]=y;
	/*
	dp[i][j][k][0/1/2]
		选了 i 个 R，j 个 Y，k 个 G，最后一个是 R/Y/G 的最少步数
	*/
	for(re int i=0;i<=x;i++)
	for(re int j=0;j<=y;j++)
	for(re int k=0;k<=z;k++)
		dp[i][j][k][0]=dp[i][j][k][1]=dp[i][j][k][2]=inf;
	dp[0][0][0][0]=dp[0][0][0][1]=dp[0][0][0][2]=0;
	for(re int i=0;i<=x;i++)
	for(re int j=0;j<=y;j++)
	for(re int k=0;k<=z;k++)
		cmin(dp[i+1][j][k][0],dp[i][j][k][1]+Max(0,a[i+1][1]-j)+Max(0,a[i+1][2]-k)),
		cmin(dp[i+1][j][k][0],dp[i][j][k][2]+Max(0,a[i+1][1]-j)+Max(0,a[i+1][2]-k)),
		cmin(dp[i][j+1][k][1],dp[i][j][k][0]+Max(0,b[j+1][1]-i)+Max(0,b[j+1][2]-k)),
		cmin(dp[i][j+1][k][1],dp[i][j][k][2]+Max(0,b[j+1][1]-i)+Max(0,b[j+1][2]-k)),
		cmin(dp[i][j][k+1][2],dp[i][j][k][0]+Max(0,c[k+1][1]-i)+Max(0,c[k+1][2]-j)),
		cmin(dp[i][j][k+1][2],dp[i][j][k][1]+Max(0,c[k+1][1]-i)+Max(0,c[k+1][2]-j));
	int ans=Min(dp[x][y][z][0],Min(dp[x][y][z][1],dp[x][y][z][2]));
	return !printf("%d\n",ans==inf?-1:ans);
}
```
