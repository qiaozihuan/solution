将所有数减去平均数，变成分成最多的连通块使得每块和为 $0$。

记 $s_{i,j}$ 为第 $i$ 行的前缀和数组, $i\in \{0,1\}$。

考虑如何统计连通块。

+ 对于全都在第 $i$ 行的连通块，$(l_j,r_j]$，有 $s_{i,l_j}=s_{i,r_j}$。
+ 对于跨越 $2$ 行的连通块，考虑每一行最右侧的位置 $r0_j,r1_j$，有 $s_{0,r0_j}+s_{1,r1_j}=0$。

记 $f_{i,j}$ 表示 **$a_{i,j}$ 是已经划分完了的最右侧的位置**的最优答案，其中另一行可能存在跨越 $2$ 行的连通块。

考虑转移。

+ 记 $u$ 为 $\lt j$ 的最大的满足 $s_{i,j}=s_{i,u}$ 的位置，划分一个单行的连通块 $(u,j]$，$f_{i,u}+1 \rightarrow f_{i,j}$。

+ 记 $v$ 为 $\le j$ 的最大的满足 $s_{i,j}+s_{1-i,v}=0$ 的位置，划分一个跨越 $2$ 行的连通块 $j,v$，$f_{1-i,v}+1 \rightarrow f_{i,j}$。

+ 对于任意 $k\lt \max(u,v)$ 的位置，$f_{*,k}+1 \rightarrow f_{i,j}$，这里小于是要保证之前没划分完的位置不被截断，$\max$ 是 $2$ 种划分都行。

时间复杂度 $O(n\log n)$，瓶颈在离散化。

参考代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=4e5+5;
int n,m,p[2],hd[2][N],f[2][N],g[N];
ll a[2][N],w,b[N];
int main(){
	scanf("%d",&n);
	for(int i=0;i<2;++i)for(int j=1;j<=n;++j)scanf("%lld",&a[i][j]),w+=a[i][j];
	for(int i=0;i<2;++i)for(int j=1;j<=n;++j)a[i][j]=a[i][j-1]+2ll*n*a[i][j]-w;
	for(int i=0;i<2;++i)for(int j=0;j<=n;++j)b[++m]=a[i][j];
	sort(b+1,b+m+1);
	m=unique(b+1,b+m+1)-b-1;
	memset(hd,-1,sizeof(hd));
	int u=lower_bound(b+1,b+m+1,0)-b;
	hd[0][u]=hd[1][u]=0;
	for(int j=1;j<=n;++j){
		for(int i=0;i<2;++i){
			int o=i^1,i1=lower_bound(b+1,b+m+1,a[i][j])-b,i2=lower_bound(b+1,b+m+1,-a[i][j])-b;
			if(b[i2]!=-a[i][j])i2=0;
			int u1=hd[i][i1],u2=hd[o][i2];
			if(~u2)f[i][j]=max(f[i][j],f[o][u2]+1);
			if(~u1)f[i][j]=max(f[i][j],f[i][u1]+1);
			if(max(u1,u2)>0)f[i][j]=max(f[i][j],g[max(u1,u2)-1]+1);
			hd[i][i1]=j;
		}
		g[j]=max(g[j-1],max(f[0][j],f[1][j]));
	}
	printf("%d\n",g[n]);
	return 0;
}
```
