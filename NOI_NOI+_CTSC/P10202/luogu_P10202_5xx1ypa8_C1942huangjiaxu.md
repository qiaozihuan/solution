题目要求的就是有多少种不同的删数方案。

考虑每个删数区间左右端点在**原序列**中的下标 $[l,r]$，可以发现每种删数方案的区间只有包含关系。

那么考虑对区间的包含关系建树，为了方便加入区间 $[0,n+1]$，因为要考虑区间的相对顺序，所以每种树对答案的贡献就是树的拓扑序数。

对于节点个数为 $n$ 的树 $T$，拓扑序数为 $\dfrac{n!}{\prod _{x\in T}sz_x}$，$sz_x$ 表示以 $x$ 根的子树大小。

于是就可以 DP 了，记 $f_{l,r,j}$ 表示以区间 $[l,r]$ 为根的大小为 $j$ 的子树对答案的贡献，需要满足 $a_l=a_r$。

还需要记录数组 $g$ 来转移，记 $g_{l,r,j}$ 表示以区间 $[l,*]$ 为根，考虑了 $[l+1,r]$ 中的子树，子树大小和为 $j$ 的贡献。

转移分 $2$ 类。

+ 若 $a_l=a_r$ 则可以将 $a_r$ 放入区间 $[l,*]$ 删除，$g_{l,r-1,j}\rightarrow g_{l,r,j}$。
+ 加入以区间 $[i,r]$ 为根的大小为 $k$ 的子树，$g_{l,i-1,j}\times f_{i,r,k}\rightarrow g_{l,r,j+k}$。

转移时间复杂度 $O(n^5)$。

求出 $g$ 后，有 $f_{l,r,j}=\dfrac{g_{l,r-1,j-1}}{j}$。

最后答案即为 $\sum_i f_{0,n+1,i}\times i!$。

参考代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=55,P=1e9+7;
int n,a[N],f[N][N][N],fac[N],inv[N],g[N][N][N],ans;
inline void Add(int &x,int y){
	if((x+=y)>=P)x-=P;
}
int main(){
	scanf("%d",&n);
	fac[0]=fac[1]=inv[0]=inv[1]=1;
	for(int i=2;i<N;++i)fac[i]=1ll*fac[i-1]*i%P,inv[i]=1ll*(P-P/i)*inv[P%i]%P;
	for(int i=1;i<=n;++i)scanf("%d",&a[i]);
	for(int i=0;i<=n+1;++i)f[i][i][1]=g[i][i][0]=1;
	for(int l=n;~l;--l)for(int r=l+1;r<=n+1;++r){
		int ln=r-l;
		for(int i=l+1;i<=r;++i)if(a[i]==a[r])
			for(int j=0;j<=ln;++j)if(g[l][i-1][j])
				for(int k=1;j+k<=ln;++k)if(f[i][r][k])Add(g[l][r][j+k],1ll*g[l][i-1][j]*f[i][r][k]%P);
		if(a[l]!=a[r])continue;
		for(int j=0;j<=ln;++j)Add(g[l][r][j],g[l][r-1][j]);
		for(int j=0;j<ln;++j)f[l][r][j+1]=1ll*inv[j+1]*g[l][r-1][j]%P;
	}
	for(int i=1;i<=n+1;++i)ans=(ans+1ll*f[0][n+1][i]*fac[i])%P;
	printf("%d\n",ans);
	return 0;
}
```
