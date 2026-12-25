这里提供一种没有思维含量的，时间复杂度为 $O(KN^4)$ 的，不知道为啥能卡过的做法。
 

显而易见的，此题是一个区间 DP 题。我们设计状态 $f_{i,j,k,len}$ 表示可以通过 $f_{i,j,k,len}$ 次操作将  $[i,j]$ 消除为一个长度为 $len$，颜色为 $k$ 的序列。

我们考虑以下三种情况：

- 消除最右边的珠子。转移如下：

$$f_{i,j,k,len} = \begin{cases}
  f_{i,j-1,k,len-1} & a_j=k                \\
  \min\{f_{i,j-1,k,len-1},f_{i,j-1,k,len}\} & a_j=k \land len=K  
\end{cases}$$

代码如下：

```cpp
if(a[j]==k){
      f[i][j][k][len]=min(f[i][j][k][len],min(f[i][j-1][k][len-1],(len==K)?f[i][j-1][k][len]:inf));
}
```

- 消除最左边的珠子。转移同上。可见代码。

- 拼接两个区间。转移如下：

 
$$f_{i,j,k,len} =          
  \min_{mid=i}^{j-1}\{f_{i,mid,k,len}+f_{mid+1,j,k,0},f_{i,mid,k,0}+f_{mid+1,j,k,len}\} $$

代码如下：

```cpp

for(int mid=i;mid<j;mid++){
		f[i][j][k][len]=min(f[i][j][k][len],min(f[i][mid][k][len]+f[mid+1][j][k][0],f[i][mid][k][0]+f[mid+1][j][k][len]));
}
```
然后每计算完一个 $[i,j]$ 就考虑重新计算所有的 $f_{i,j,k,0}$。换言之，将所有 $f_{i,j,k,0}$ 替换为 $f_{i,j,k,K}$ 的最小值。

我们注意到这个做法十分劣。但是我们注意到区间 DP 中有很多减小常数的地方，比如区间个数实际约为 $n^2$ 的一半，复杂度瓶颈中枚举分割点的实际操作次数为 $\sum (j-i+1)$，约是 $n^3$ 的十分之一，再加上 $K\leq 5$ 的条件，卡进 1s 并非难事。


代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int inf=1e18;
const int N=105;
int f[N][N][N][6],a[N]; 
signed main(){
    int n,K;
    cin>>n>>K;
    for(int i=1;i<=n+1;i++){
    	if(i<=n)cin>>a[i];
    	for(int j=0;j<=n;j++){
    		for(int k=1;k<=100;k++){
    			for(int len=0;len<=5;len++){
    				if(i-1!=j||len!=0)f[i][j][k][len]=inf;
				}
			} 
		}
	}
	for(int l=1;l<=n;l++){
		for(int i=1;i+l-1<=n;i++){
			int j=i+l-1;
			for(int k=1;k<=100;k++){
				for(int len=1;len<=K;len++){
					if(a[j]==k){
						f[i][j][k][len]=min(f[i][j][k][len],
			min(f[i][j-1][k][len-1],(len==K)?f[i][j-1][k][len]:inf)); 
					}
					if(a[i]==k){
						f[i][j][k][len]=min(f[i][j][k][len],
			min(f[i+1][j][k][len-1],(len==K)?f[i+1][j][k][len]:inf)); 
					}
					for(int mid=i;mid<j;mid++){
						f[i][j][k][len]=min(f[i][j][k][len],
						min(f[i][mid][k][len]+f[mid+1][j][k][0],
						f[i][mid][k][0]+f[mid+1][j][k][len]));
					}
				}
			}
			int MN=inf;
			for(int k=1;k<=100;k++){
				for(int len=1;len<=K;len++){
					MN=min(MN,f[i][j][k][len]+K-len);	
				}
			}
			for(int k=1;k<=100;k++){
				f[i][j][k][0]=MN; 
			}
		} 
	}
	cout<<f[1][n][1][0];
    return 0;
}
```

## 附

实测极端情况下分割点枚举约 $8\times 10^7$ 次。
