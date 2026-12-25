# P10975题解
~~看了这题数据规模，嗯就像状态压缩的动态规划题~~

## 题目分析
- 我们看对于每一行如果有竖着的长方形的上一半，那么下一行这个地方就必须补全。
- 对于不是竖着的就必须满足连续偶数个来放横着的长方形。

那我们考虑状态压缩，我们可以用二进制表示这一行的状态，即，我们用 $1$ 表示竖着长方形上边的一半， $0$ 则表示其他状态。

$f_{i,j}$ 表示第 $i$ 行的状态为 $j$。

如果 $i-1$ 行的状态 $j$ 可以转移到 $i$ 行状态 $k$：

1. $k$ 和 $j$ 按位与结果为 $0$。
2. $k$ 和 $j$ 按位或每段连续的 $0$ 为偶数个。

为了优化时间复杂度，我们可以将一行中按位或每段连续的 $0$ 为偶数个的情况预处理出来。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

int n,m;
long long f[12][1<<11];
bool c[1<<11];

int main(){
	while(cin>>n>>m&&n){
		memset(f,0,sizeof(f));
		memset(c,0,sizeof(c));
		for(int i=0;i<1<<m;i++){
			bool cnt=0,hs=0;
			for(int j=0;j<m;j++){
				if(i>>j&1)hs|=cnt,cnt=0;
				else cnt^=1;
			}
			c[i]=hs|cnt?0:1;
		}
		f[0][0]=1;
		for(int i=1;i<=n;i++){
			for(int j=0;j<1<<m;j++){
				f[i][j]=0;
				for(int k=0;k<1<<m;k++){
					if((j&k)==0&&c[j|k])
						f[i][j]+=f[i-1][k];
				}
			}
		}
		printf("%lld\n",f[n][0]);
	} 
	return 0;
} 
```
