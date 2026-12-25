状压 dp 典题。

### Solution

可以将这样的 $1  \times 2$ 矩形组成的状态表示为 $0$ 和 $1$，也就是说对于每一个位置只有 $0$ 和 $1$ 两种取值。

我们可以自己设定一个每个位置取 $0$ 或 $1$ 的规则。例如这种规则：

- 对于每一个纵向摆放的 $1  \times 2$ 矩形，将其上面的位置取 $1$。

- 其余的纵向摆放的 $1  \times 2$ 矩形的下面、横向摆放的 $1  \times 2$ 矩形的左边、横向摆放的 $1  \times 2$ 矩形的右边，均取 $0$。

这样做的好处是若这个位置没有继续向下延伸（不是纵向摆放的 $1  \times 2$ 矩形上面的位置），其对以后的行的状态是没有任何影响的，所以我们接下来就可以使用状压 dp，将每一行的状态压成一个数。

$dp_{i,j}$ 表示枚举到第 $i$ 行，且第 $i$ 行的状态为 $j$ 的方案数。状态转移很显然，下面我们认为已经枚举了有效状态 $j$ 和 $k$，分别表示第 $i$ 行和第 $i-1$ 行的状态。

$$dp_{i,j}=\sum_{i=1}^n dp_{i-1,k}$$

注意在枚举状态的过程中，有一些状态是不可取的。由于我们的规则，发现对于两个相邻的行的状态，同一列的两个位置不可能同时为 $1$。而且不可能有连续奇数个位置两行都为 $0$，因为如果是纵向摆放的矩形，那么它的上面一定是 $1$，已经被排除，横向摆放的连续矩形的长度加起来一定是偶数。显然，这可以预处理出来。

### Code


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
bool vis[4005];
int n,m,dp[15][4005];
int read(){
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){
		if(ch=='-') f=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	return x*f;
}
bool check(int x){
	int now=0;
	for(int i=0;i<m;i++){
		if(x>>i&1){
			if(now&1) return false;
			now=0;
		}
		else now++;
	}
	if(now&1) return false;
	return true;
}
signed main(){
	while(true){
		n=read(); m=read();
		if(!n&&!m) break;
		for(int i=0;i<(1<<m);i++) vis[i]=check(i);
		memset(dp,0,sizeof(dp));
		dp[0][0]=1;
		for(int i=1;i<=n;i++){
			for(int qwq=0;qwq<(1<<m);qwq++){
				for(int qaq=0;qaq<(1<<m);qaq++){
					if(qwq&qaq) continue;
					if(!vis[qwq|qaq]) continue;
					dp[i][qwq]+=dp[i-1][qaq];
				}
			}
		}
		printf("%lld\n",dp[n][0]);
	}
	return 0;
}
```
