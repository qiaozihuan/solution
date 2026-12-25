**一：首先我们需要证明贪心**：

因为只能拿一个，且选了不能换。所以，明显如果我从 $v_i$中最小的开始拿明显小恶只要不用魔法，你则并不是最大化收益。所以我们要 $v_i$ 升序排列。

**二：我们要写出 DP 状态**：

我们设 $dp[i][j]$ 为前 $1$ 到 $i$ 件宝箱，小恶用了 $j$ 次魔法中最大化收益。

**三： DP 的转移**：

**若小恶不用魔法**则 $dp[i][j]=\max(dp[i-1][j],v[i]-c[i])$

明显若第 $i$ 件物品是最优的则 $dp[i][j]=v[i]-c[i]$ 

反之则 $dp[i][j]=dp[i-1][j]$ 。

**若小恶使用魔法**则 $dp[i][j]=dp[i-1][j-1]-c[i]$ ，表示上一天的最大化收益减今天的花费。

**所以**转移式为 $dp[i][j]=\max(dp[i-1][j],\min(dp[i-1][j-1]-c[i],v[i]-c[i])$

**四：边界**:

明显当 $j$ 为 $0$ 时 $dp[i][j]=\max(dp[i-1][j],v[i]-c[i])$ 。

以下是代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int  long long
#define kg putchar(' ')
#define endl puts("")
inline int read(){
	int vis=1,ans=0;
	char x=getchar();
	while(x<'0'||x>'9'){
		if(x=='-')vis=-1;
		x=getchar();
	}
	while(x>='0'&&x<='9'){
		ans=ans*10+x-'0';
		x=getchar();
	}
	return vis*ans;
}
inline void print(int x){
	if(x<0)putchar('-'),x=-x;
	if(x>9)print(x/10);
	putchar(x%10+'0');
}
int T=read(),n,k;
const int N=2*1e5+9,K=10;
struct node{
	int v,c;
}a[N];
bool cmp(node a,node b){
	return a.v>b.v;//为了下标方便使用降序 
}
int dp[N][K];
signed main(){
	while(T--){
		n=read(),k=read();
		memset(dp,0,sizeof(dp));
		for(int i=1;i<=n;i++)a[i].v=read(),a[i].c=read();
		sort(a+1,a+n+1,cmp);
		for(int i=1;i<=n;i++)dp[i][0]=max(dp[i-1][0],a[i].v-a[i].c);//边界 
		for(int i=1;i<=n;i++){
			for(int j=1;j<=k;j++){
				dp[i][j]=max(dp[i-1][j],min(a[i].v-a[i].c,dp[i-1][j-1]-a[i].c));//转移 
			}
		}
		print(dp[n][k]),endl;
	}
	return 0;
}

```
**五:解释贪心**：

![](https://cdn.luogu.com.cn/upload/image_hosting/zpg03fbg.png?x-oss-process=image/resize,m_lfit,h_1700,w_2025)
如果你先选第一个，则小鬼不用魔法，你失败了。此时价值为 $2$ ，但最大价值为 $8$。
