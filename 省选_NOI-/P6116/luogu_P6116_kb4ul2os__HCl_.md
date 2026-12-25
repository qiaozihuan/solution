# P6116 题解

**题意简述**

给定一个由三个字母组成的字符串，每次操作可以交换相邻两项，询问最小的操作次数，使得字符串任意相邻的两项都不相同。

**思路引导**

首先注意到，如果我们想要将一个元素移动到另一个位置上，可以对它进行若干次交换，交换的次数就等于移动的距离。

接下来考虑 DP。设 $f_{i,j,k,R/G/Y}$ 表示前 $i$ 项已经合法，有 $j$ 个 R，$k$ 个 G，$i-j-k$ 个 Y（下文中记作 $l$）并且第 $i$ 项是 R/G/Y。不难列出转移方程（以第 $i$ 项为 R 为例，其它同理）：

$$
f_{i,j,k,R}=\min(f_{i-1,j-1,k,B},f_{i-1,j-1,k,Y})+d
$$

这里 $d$ 代表移动的距离。那么怎么计算 $d$ 呢？我们可以先计算当前状态下要被移过来的 R 的位置 $w$，这样就有 $d=w-i$。

考虑计算 $w$。首先，要被移动过来的这个 R 就是字符串中的第 $j$ 项。我们可以容易地计算出在原字符串中第 $j$ 个 $R$ 的位置 $pos$，然后考虑原本在这个 R 之后的 G 和 Y 被移动到这个 R 之前，会把这个 R 向后推，推的距离就是这些 G 和 Y 的个数。综上，设 $sum_{i,G}$ 和 $sum_{i,Y}$ 分别表示 $1$ 到 $i$ 项中 G 和 Y 的个数，可以列出：

$$
w=pos+\max(0,k-sum_{pos,G})+\max(0,l-sum_{pos,Y})
$$

另外，$f$ 的第一维可以进行滚动优化。

**代码**

代码写的比较答辩，仅供参考。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=401;
int n;
string str;
int sum[N][3],pos[N][3];
int f[2][N][N][3];
int main(){
	cin>>n;
	cin>>str;str=" "+str;
	for(int i=1;i<=n;++i){
		sum[i][0]=sum[i-1][0];
		sum[i][1]=sum[i-1][1];
		sum[i][2]=sum[i-1][2];
		if(str[i]=='R')sum[i][0]++,pos[sum[i][0]][0]=i;
		else if(str[i]=='G')sum[i][1]++,pos[sum[i][1]][1]=i;
		else sum[i][2]++,pos[sum[i][2]][2]=i;
	}
	memset(f,0x3f,sizeof(f));
	f[1][1][0][0]=pos[1][0]-1;
	f[1][0][1][1]=pos[1][1]-1;
	f[1][0][0][2]=pos[1][2]-1;
	for(int i=2;i<=n;++i){
		int c=i&1;
		for(int j=0;j<=sum[n][0];++j){
			for(int k=0;k<=sum[n][1];++k){
				int l=i-j-k;
				if(l>sum[n][2])continue;
				if(j){
					int w=pos[j][0]+max(k-sum[pos[j][0]][1],0)+max(l-sum[pos[j][0]][2],0);
					f[c][j][k][0]=min(f[c^1][j-1][k][1],f[c^1][j-1][k][2])+w-i;
				}
				if(k){
					int w=pos[k][1]+max(j-sum[pos[k][1]][0],0)+max(l-sum[pos[k][1]][2],0);
					f[c][j][k][1]=min(f[c^1][j][k-1][0],f[c^1][j][k-1][2])+w-i;
				}
				if(l>0){//注意l有可能是负数
					int w=pos[l][2]+max(j-sum[pos[l][2]][0],0)+max(k-sum[pos[l][2]][1],0);
					f[c][j][k][2]=min(f[c^1][j][k][0],f[c^1][j][k][1])+w-i;
				}
			}
		}
		memset(f[c^1],0x3f,sizeof(f[c^1]));
	}
	int ans=min(f[n&1][sum[n][0]][sum[n][1]][0],min(f[n&1][sum[n][0]][sum[n][1]][1],f[n&1][sum[n][0]][sum[n][1]][2]));
	if(ans>=1e9)cout<<"-1";
	else cout<<ans;
	return 0;
}
```
