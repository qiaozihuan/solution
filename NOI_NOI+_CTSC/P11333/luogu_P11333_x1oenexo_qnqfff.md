### 思路

$O(n^2)$ 的 dp 是简单的，$dp_i=\min(dp_j+(n-j)\cdot\max\limits_{k=j+1}^{i}T_k)$。

这个 $\max$ 很烦，想办法把它去掉，容易发现如果 $\max\limits_{k=j+1}^{i}T_k\ge T_{i+1}$ 把 $i+1$ 加入这一段一定不劣，于是有用的点只有前缀 $\max$，把这些点拉出来重新标号，并设 $cnt_i$ 表示原本序列中 $T_i$ 后面有几个小于等于它的数，在对 $cnt$ 做边前缀和可得到转移方程 $dp_i=\min(dp_j+(sum_n-sum_j)\cdot T_i$，这个东西显然可以斜率优化，然后做完了。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){char c=getchar();int p=0,flg=1;while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,a[1000010],sum[1000010],mx[1000010],dp[1000010],q[1000010];
int X(int i){return sum[i];}int Y(int i){return dp[i];}
double slope(int i,int j){return 1.*(Y(i)-Y(j))/(X(i)-X(j));}
signed main(){
	n=read();for(int i=1;i<=n;i++) a[i]=read();int cnt=0;for(int i=1;i<=n;i++){if(a[i]>mx[cnt]) mx[++cnt]=a[i],sum[cnt]=sum[cnt-1]+1;else sum[cnt]++;}
	for(int i=1,l=1,r=1;i<=cnt;i++){
		while(l<r&&slope(q[l],q[l+1])<mx[i]) l++;dp[i]=dp[q[l]]+(sum[cnt]-sum[q[l]])*mx[i];
		while(l<r&&slope(q[r-1],q[r])>slope(q[r],i)) r--;q[++r]=i;
	}cout<<dp[cnt];
	return 0;
}
```
