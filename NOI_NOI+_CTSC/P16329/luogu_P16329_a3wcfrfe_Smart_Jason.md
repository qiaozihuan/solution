#### [bloom](https://www.luogu.com.cn/problem/P16329)

题目大意太难简述了，点击链接去看吧。

首先发现一个性质最靠左的活下来的 $1$ 一定比最靠右的活下来的 $0$ 靠右，也就是前面一段只有 $0$ 类型的 $p_i$ 能贡献，后面一段只有 $1$ 类型能贡献。

考虑对这个暴力计数，我们设计 $f_{i,j,0/1}$ 表示现在是考虑第 $i$ 个数，前面的 $a$ 之和为 $j$，现在是 $0/1$ 在贡献。但是发现转移时要考虑这个人是否会被前面的 $1$ 给操作掉，或者被后面的 $0$ 给挡住，导致最后其实是没有贡献的，但被我们计算了。所以我们多开 $1$ 维，$f_{i,j,k,0/1}$，当类型是 $0$ 时，表示前面有多少 $1$ 会要减，类型是 $1$ 时表示还有多少 $1$ 留给后面消耗，于是我们考虑转移。

这一位是 $0$，他被前面的 $1$ 冲死了 $f_{i-1,j,k,0}\to f_{i,j+a_i,k-a_i,0},k\ge a_i$。

这一位是 $0$，他被前面的 $1$ 冲死了 $f_{i-1,j,k,1}\to f_{i,j+a_i,k-a_i,1},k\ge a_i$。

这一位是 $0$，前面的 $1$ 冲不死他，他造成了贡献 $f_{i-1,j,k,0}\times p_i\to f_{i,j+a_i,0},a_i>k$。

这一位是 $1$，他要去冲后面的 $0$ $f_{i-1,j,k,0}\to f_{i,j+a_i,k+a_i,0}$。

这一位是 $1$，他要去冲后面的 $0$ $f_{i-1,j,k,1}\to f_{i-1,j+a_i,k+a_i,1}$。

这一位是 $1$，后面的 $0$ 挡不住他，他会造成贡献 $f_{i-1,j,k,1}\times p_i\to f_{i,j+a_i,a_i-1,1}$。

这一位是 $1$，后面的 $0$ 挡不住他，且他是第一个开始造成贡献的 $1$，$f_{i-1,j,k,0}\times p_i\to f_{i,j+a_i,a_i-1,1}$。

感觉是对完了，然后我们惊鸿一睹，发现这个我要求他最后被 $0$ 挡住的 $1$ 要是太过强硬，活下来了怎么办？我们考虑容斥掉，我们直接要求他活了下来，贡献 $-1$ 的系数就好了，也就是 $f_{i-1,j,k,1}\times(-1)\to f_{i,j+a_i,a_i-1}$。这就真的对完了，但是因为如果那个位置的 $a_i$ 是 $0$ 我们要枚举 $a_i$ 是 $O(n^4)$ 的，不够优秀，但是转移的位置都很好看，所以直接对着转移式优化即可，略微有点 dirty？最后做到了 $O(n^3)$。

~~这种推出来多条计数转移的 dp 做起来很爽有没有？~~

::::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=505,mod=998244353;
int n,m,a[N],p[N],f[2][N][N],g[2][N][N],sum[N<<1];
void mo(int &x){ x=x>=mod?x-mod:x; }
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++) scanf("%d",&a[i]);
	for(int i=1;i<=n;i++) scanf("%d",&p[i]);
	f[0][0][0]=1;
	for(int i=0;i<n;i++){
		int o=i&1;
		if(a[i+1]){
			for(int j=0;j<=m;j++){
				for(int k=0;k<=j;k++){
					int x=a[i+1];
					if(x<=k&&j+x<=m) mo(f[o^1][j+x][k-x]+=f[o][j][k]);
					if(x<=k&&j+x<=m) mo(g[o^1][j+x][k-x]+=g[o][j][k]);
					if(k<x&&j+x<=m) mo(f[o^1][j+x][0]+=1ll*p[i+1]*f[o][j][k]%mod);
					if(j+x<=m) mo(f[o^1][j+x][k+x]+=f[o][j][k]);
					if(j+x<=m) mo(g[o^1][j+x][k+x]+=g[o][j][k]),mo(g[o^1][j+x][x-1]+=mod-g[o][j][k]);
					if(j+x<=m) mo(g[o^1][j+x][x-1]+=1ll*g[o][j][k]*p[i+1]%mod);
					if(j+x<=m&&!k) mo(g[o^1][j+x][x-1]+=1ll*f[o][j][0]*p[i+1]%mod);
				}
			}
		}else{
			for(int j=0;j<=m;j++) sum[j]=0;
			for(int j=0;j<=m;j++)
				for(int k=0;k<=j;k++)
					mo(sum[j-k]+=f[o][j][k]),mo(f[o^1][j+1][k+1]+=sum[j-k]);
			for(int j=0;j<=m;j++) sum[j]=0;
			for(int j=0;j<=m;j++)
				for(int k=0;k<=j;k++)
					mo(sum[j-k]+=g[o][j][k]),mo(g[o^1][j+1][k+1]+=sum[j-k]);
			for(int j=0;j<=(m<<1);j++) sum[j]=0;
			for(int j=0;j<=m;j++)
				for(int k=0;k<=j;k++)
					mo(f[o^1][j][k]+=sum[j+k]),mo(sum[j+k]+=f[o][j][k]);
			for(int j=0;j<=(m<<1);j++) sum[j]=0;
			for(int j=0;j<=m;j++)
				for(int k=0;k<=j;k++)
					mo(g[o^1][j][k]+=sum[j+k]),mo(sum[j+k]+=g[o][j][k]);
			for(int j=0;j<=m;j++){
				sum[0]=f[o][j][0];
				for(int k=1;k<=m;k++) mo(sum[k]=sum[k-1]+f[o][j][k]);
				for(int x=1;x<=m;x++) if(j+x<=m) mo(f[o^1][j+x][0]+=1ll*p[i+1]*sum[x-1]%mod);
				sum[0]=g[o][j][0];
				for(int k=1;k<=m;k++) mo(sum[k]=sum[k-1]+g[o][j][k]);
				for(int x=1;x<=m;x++) if(j+x<=m) mo(g[o^1][j+x][x-1]+=mod-sum[m]),mo(g[o^1][j+x][x-1]+=1ll*sum[m]*p[i+1]%mod);
				for(int x=1;x<=m;x++) if(j+x<=m) mo(g[o^1][j+x][x-1]+=1ll*f[o][j][0]*p[i+1]%mod);
			}
		}
		for(int j=0;j<=m;j++) for(int k=0;k<=j;k++) f[o][j][k]=g[o][j][k]=0;
	}
	int ans=f[n&1][m][0];
	for(int k=0;k<=m;k++) mo(ans+=g[n&1][m][k]);
	printf("%d\n",ans);
}
```

::::
