### 10pts

爆搜。

### 20pts/40pts

考虑一个 dp，$f_{i,j}$ 表示目前在 $i$，且前一步是从 $j$ 跳到 $i$ 的方案数。

我们分解一下跳一跳过程：

![](https://cdn.luogu.com.cn/upload/image_hosting/vex5dvqk.png)

其中直线表示向上走或向下走，曲线表示跳因子。

可以看做以下两个部分的组合：

![](https://cdn.luogu.com.cn/upload/image_hosting/rlb37q48.png)

因此我们可以得到以下 dp 转移方程式：

$$
f_{n,n+1}=1
$$

$$
f_{i,i+1}=\sum_{x=i+2}^nf_{i+1,x},2\le i<n
$$

$$
f_{i,j}=\sum_{k=i+1}^j \sum_{x=j}^n f_{k,x},1\le i<j\le n,i+2\le j
$$

$$
f_{1,2}=2\times\sum_{x=3}^nf_{2,x}
$$

(其中 $j$ 是 $i$ 的整数倍。)

答案为 $\sum_{x=2}^nf_{1,x}$。

### 65pts/100pts

考虑一个前缀和优化。

令 $s_{i,j}=\sum_{k=j}^nf_{i,k}$，可以得到：

$$
f_{n,n+1}=1
$$

$$
f_{i,i+1}=s_{i+1,i+2},2\le i<n
$$

$$
f_{i,j}=\sum_{k=i+1}^j s_{k,k+1},1\le i<j\le n,i+2\le j
$$

$$
f_{1,2}=2\times s_{2,3}
$$

答案为 $s_{1,2}$。

### std

```cpp
//code by muxi
#include<bits/stdc++.h>
using namespace std;

const int N=5005; 

int n,p,dp[N][N];

int read(){
	int f=1,k=0;
	char c=getchar();
	while(c<'0'||c>'9'){
		if(c=='-')f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9'){
		k=k*10+c-'0';
		c=getchar();
	}
	return f*k;
}

int main(){
	n=read();p=read();
	dp[n][n+1]=1;
	for(int i(n-1);i;--i){
		dp[i][i+1]=dp[i+1][i+2];
		for(int s(1);i*s<=n;++s){
			for(int j(i+1);j<=i*s;++j){
				dp[i][j]+=dp[j][i*s+1];
				if(dp[i][j]>=p)dp[i][j]-=p;
			}
		}
		for(int j(n-1);j>i;--j){
			dp[i][j]+=dp[i][j+1];
			if(dp[i][j]>=p)dp[i][j]-=p;
		}
	}
	printf("%d",dp[1][2]);
	return 0;
}
```
