设 $f_{i,j}$ 表示 $b_1$ 到 $b_i$ 已经确定，且 $\prod_{k=j+1}^n b_p\geq j$ 的前提下，$\prod_{k=1}^i\lfloor \frac{a_k}{b_k}\rfloor \times \frac{1}{a_k}$ 的最大值。

考虑通过枚举 $b_i$ 转移，令 $b_i=x$，有 $f_{i,\lceil \frac{j}{x} \rceil}\leftarrow f_{i-1,j}\times \lfloor \frac{a_i}{x} \rfloor\times \frac{1}{a_i}$。

边界条件：$f_{0,i}=1$，答案即为 $f_{n,1}\times k$，时间复杂度是 $O(nk)$ 的，所以考虑优化。

考虑将式子中的向上取整统一转为向下取整，有 $\lceil \frac{k}{a} \rceil=\lfloor \frac{k-1}{a}\rfloor+1$。

接下来就可以整除分块去掉无用状态，并给予状态编号减小空间复杂度，最后的时间复杂度据说是 $O(nk^{0.75})$，代码如下：

~~~cpp
#include<bits/stdc++.h>
using namespace std;
#define M 105
#define N 10000005
double dp[M][10005];
int n,k,cnt,a[M],rk[N],dy[N];
int main(){
	scanf("%d%d",&n,&k);
    for(int i=1;i<=n;i++)  scanf("%d",a+i);
	for(int i=1,j;i<k;i=j+1){
		rk[++cnt]=(k-1)/i;
		j=(k-1)/((k-1)/i);
	}
	rk[++cnt]=0,reverse(rk+1,rk+1+cnt),dp[0][cnt]=1;
	for(int i=1;i<=cnt;i++)  dy[rk[i]]=i;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=cnt;j++){
			if(!dp[i-1][j])  continue;
			for(int l=1,r;l<=rk[j];l=r+1){
				r=rk[j]/(rk[j]/l);
				dp[i][dy[rk[j]/l]]=max(dp[i-1][j]*(a[i]/l)/a[i],dp[i][dy[rk[j]/l]]);
			}
			dp[i][1]=max(dp[i][1],dp[i-1][j]*(a[i]/(rk[j]+1))/a[i]);
		}
	}
	printf("%.10lf\n",dp[n][1]*k);
}
~~~
