### 思路

这题和仓库选址差不多，只是多了一个修建仓库数量的限制，所以我们要多设一维。设 $f_{i,j}$ 表示在 $i$ 处建一个集会，一共建了 $j$ 个集会的最小开销。则转移方程为：

$$f_{i,j}=\min\limits_{k<i}{f_{k,j-1}+d_i \times \displaystyle\sum_{p=k+1}^i{t_p}-\displaystyle\sum_{p=k+1}^i}{d_p\times t_p}$$

其中两个求和可以通过前缀和算出来。

接下来化简。设 $T_i=\displaystyle\sum_{j=1}^i{t_j},D_i=\displaystyle\sum_{j=1}^i{t_j\times d_j}$，则式子变成：

$$ f_{i,j}=\min\limits_{k<i}{f_{k,j-1}+d_i \times (T_i-T_k)-(D_i-D_k)}$$

把 $\min$ 去掉，并化简成斜率优化的样子。     

$$ \begin{aligned}f_{i,j}=f_{k,j-1}+d_i\times T_i-d_i\times T_k-D_i+D_k \\  f_{i,j}-d_i\times T_i+D_i+d_i\times T_k=f_{k,j-1}+D_k\end{aligned}$$

则

$$ \begin{aligned}y&=f_{k,j-1}+D_k\\k&=d_i\\x&=T_k\\b&=f_{i,j}-d_i\times T_i+D_i\end{aligned}$$

因为在 $L$ 位置必须建一个集会，所以我们新建一个点，把 $L$ 当成一个人数为 $0$ 的点，$f_{n+1,4}$ 即为所求。

题目要求最小值，所以截距要最小，维护下凸即可。

---
### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long LL;
typedef double DB;
const int N=1e5+5;
int n,L;
LL d[N],t[N];
LL sd[N],st[N],f[N][5];
int q[N],l,r;
DB X(int j) {return 1.0*st[j];}
DB Y(int j,int k) {return 1.0*(f[j][k]+sd[j]);}
DB slop(int i,int j,int k) {
	if(X(i)==X(j)) return 1e18;
	return (Y(j,k)-Y(i,k))/(X(j)-X(i));
}
int main() {
	scanf("%d%d",&n,&L);
	for(int i=1;i<=n;i++) {
		scanf("%lld%lld",&d[i],&t[i]);
		st[i]=st[i-1]+t[i];
		sd[i]=sd[i-1]+t[i]*d[i];
	} 
	d[n+1]=L;t[n+1]=0;
	st[n+1]=st[n]+t[n+1];sd[n+1]=sd[n]+t[n+1]*d[n+1];
	memset(f,0x3f,sizeof(f));
	f[0][0]=0;
	for(int j=1;j<=4;j++) {
		l=r=1;q[l]=0;
		for(int i=1;i<=n+1;i++) {
			while(l<r&&slop(q[l],q[l+1],j-1)<=d[i]) l++;
			int k=q[l];
			f[i][j]=f[k][j-1]+d[i]*(st[i]-st[k])-(sd[i]-sd[k]);
			while(l<r&&slop(q[r-1],q[r],j-1)>=slop(q[r],i,j-1)) r--;
			q[++r]=i;
		}
	}
	printf("%lld",f[n+1][4]);
	return 0;
}
```
