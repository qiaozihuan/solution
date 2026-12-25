### 题意

给出每个区间内众字母的出现次数，求全串众字母的位置。

### 分析

首先可以求出出现字母 `B` 的区间 $[l,r]$，显然在这个区间内做比较轻松。

考虑枚举 $l+1\sim r-1$，逐位确定。设当前枚举到 $i$，显然 $l\sim i-1$ 位已经确定了，记前面的 `B` 数量为 $cnt$。

+ `B` 是 $[l,i-1]$ 的严格众字母。即 $h_{l+1,i-1}=cnt-1$，则有 $h_{l+1,i}=h_{l+1,i-1}+1\Leftrightarrow s_i=B$。
+ `B` 是 $[i+1,r]$ 的严格众字母，即 $h_{i,r-1}=h_{1,n}-cnt-1$，则有 $h_{i,r_1}=h_{i+1,r-1}+1\Leftrightarrow s_i=B$
+ 如果以上都不是，由于 `B` 是全串的众字母，则 $[l,i-1]$ 与 $[i,r]$ 中的众字母分别是 `O` 与 `I`，即$[l+1,i-1]$ 与 $[i+1,r-1]$ 中的众字母分别是 `O` 与 `I`。类似的，我们也可以判断这一位是不是 `O` 或 `I`。当且仅当 $h_{l+1,i-1}=h_{l+1,i-1}$ 且 $h_{i,r-1}=h{i+1,r-1}$ 时，这一位可以是 `B`。

### 代码

::::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
int id,t;
int n;
int h[2010][2010];
int main(){
		scanf("%d",&n);
		for(int i=1;i<=n;i++)
			for(int j=i;j<=n;j++)
				scanf("%d",&h[i][j]);
		int l=1,r=n;
		for(int i=1;i<=n;i++){
			if(h[i][n]!=h[1][n])
				break;
			l=i;
		}
		for(int i=n;i;i--){
			if(h[1][i]!=h[1][n])
				break;
			r=i;
		}
		if(l!=r)printf("%d ",l);
		int now=1;
		for(int i=l+1;i<=r-1;i++){
			if(h[l+1][i-1]==now-1&&h[l][i-1]==now){
				if(h[l][i]==h[l][i-1]+1){
					printf("%d ",i);
					now++;
				}
				continue;
			}
			else if(h[i][r]==h[l][r]-now&&h[i][r-1]==h[l][r]-now-1){
				if(h[i][r]==h[i+1][r]+1){
					printf("%d ",i);
					now++;
				}
				continue;
			}
			else if(h[i+1][r-1]==h[i][r]&&h[l+1][i]==h[l][i-1]){
				printf("%d ",i);
				now++;
			}
		}
		printf("%d\n",r);
	return 0;
}
```
::::
