## 思路分析：
首先由于 $2^i$ 单调递增，如果到 $i$ 时不为 $2^i$ 的倍数显然不优。我们定义 $dp_{i,j}$ 表示到 $i$ 为止，有了 $j\times 2^i$ 个钻石的最小时间。
$$dp_{i,j}=\min^{k\le j}dp_{i-1,2k}+(j-k)\times a_i+\frac{(j-k)\times(j-k-1)}{2}\times b_i$$
接下来考虑 $j$ 的范围。由于答案有上界 $a_n$，所以当我们全用同一个 $i$ 生成 $k$ 次是优的时，有 $k\times a_i+\frac{k\times(k-1)}{2}b_i\le a_n$，又有 $a_i,b_i\ge1$，则有 $\frac{k^2}{2}\le\frac{k\times(k+1)}{2}\le a_n$，即 $k\le\sqrt{2a_n}$。故 $j$ 的范围为 $0\sim\sqrt{2a_n}$。

此时时间复杂度 $O(n\times a_n)$，依然不够优，注意到可以斜率优化为 $O(n\sqrt{a_n})$。如果从 $u$ 转移比 $v$ 优，有：
$$\frac{dp_{i-1,2u}-dp_{i-1,2v}-(u-v)\times a_i+\frac{u\times(u+1)-v\times(v+1)}{2}\times b_i}{u-v}>j\times b_i$$
$j\times b_i$ 单调增，单调队列维护下凸壳即可。
## AC Code:
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=4500;
int n,m,a[N],b[N],dp[N][N],q[N];
long double K(int i,int u,int v){
	return (dp[i-1][2*u]-dp[i-1][2*v]-(u-v)*a[i]+(u*(u+1)-v*(v+1))/2*b[i])*1.0/(u-v);
}
signed main(){
    cin>>n;
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1;i<=n;i++)cin>>b[i];
    m=(int)sqrt(2*a[n]);
    for(int i=1;i<=m;i++)
		dp[1][i]=i*a[1]+i*(i-1)/2*b[1];
    for(int i=2;i<=n;i++){
    	int l=1,r=1;q[1]=0;
    	for(int j=1;j<=m;j++){
    		if(2*j<=m){
    			while(l<r&&K(i,q[r-1],q[r])>=K(i,q[r],j))r--;
    			q[++r]=j;
			}
			while(l<r&&K(i,q[l],q[l+1])<=j*b[i])l++;
			int k=j-q[l];
			dp[i][j]=dp[i-1][2*q[l]]+k*a[i]+k*(k-1)/2*b[i];
		}
	}
	cout<<dp[n][1];
	return 0;
}
```
完结撒花！！！
