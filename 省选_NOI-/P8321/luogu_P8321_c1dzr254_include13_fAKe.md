三年之前我打这场比赛时，因为忽略了 T1 的特殊还原情况直接爆零，被 [q1uple](https://www.luogu.com.cn/user/539133) $100+100+10+0=210$ 暴打了。

如今，我已突破重围，解出了 T4。

## 暴力做法

枚举 $B$ 的全排列，获得 $5$ 分。

Subtask 3 直接计算 $B$ 的乘积即可，共获得 $25$ 分。场上 $100+100+100+25$ 的选手也不占少数。

## 正解

因为是算相对较小的值的贡献，考虑将 $A,B$ 两个数组合并为 $C$ 数组，在 $C$ 数组内标记一个值原来在哪个数组，将 $C$ 数组按值从大到小排序。

考虑 **配对 dp**，设 $dp_{i,j}$ 表示在 $C$ 中的前 $i$ 个数配对了 $j$ 组的贡献总和。（要求所有的配对都必须一个来自 $A$ 一个来自 $B$）

考虑如何转移 $dp_{i,j}$。

首先因为是算乘积，所以 $dp_{0,0}=1$。（如果为 $0$ 就可能导致整个数组都为 $0$ 了）

任意 $dp_{i,0}$ 均为 $1$。

对于一个 $i$，设 $col_i$ 为其本身的颜色，$col1_i$ 表示在 $[1,i-1]$ 范围内与其不同的颜色的值的数量。

因为要配对 $j$ 对，所以之前已经配对了 $j-1$ 对。相当于用掉了 $j-1$ 个数，还剩 $col1_i-(j-1)=col1_i-j+1$ 个数可用。也就是说，还可以用来配对的数用 $col1_i-j+1$ 个。以下令 $now=col1_i-j+1$。

相当于有 $now$ 种从 $dp_{i-1,j-1}$ 转移到 $dp_{i,j}$ 的方案。转移方程式即为 

$$dp_{i,j}=dp_{i-1,j}+dp_{i-1,j-1}\times val_{i}\times now$$

其中 $val_i$ 表示当前寻到的值。注意取模的问题。时间复杂度 $O(n^2)$。

个人认为 Subtask 2 是留给判断了 $A,B$ 段各剩多少个数的算法的。

## 代码


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int mod=998244353;
int n;
int a[3*2025],b[3*2025];
int dp[5*2025][3*2025];
int frac1=1;
struct node{
	int val;
	int col;
}sum[5*2025];
int ptr=0; 
int col_[3];
bool cmp(node a,node b){
	return a.val>b.val;
}
int qpow(int x,int y){
	if(y==0)	return 1;
	if(y==1)	return x;
	int ret=qpow(x,y/2);
	ret=ret*ret%mod;
	if(y&1)	ret=ret*x%mod;
	return ret;
}
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		sum[++ptr]=(node){a[i],1};
		frac1=frac1*i%mod;
	}
	for(int i=1;i<=n;i++){
		cin>>b[i];
		sum[++ptr]=(node){b[i],2};
	}
	sort(sum+1,sum+ptr+1,cmp);
	dp[0][0]=1;
	for(int i=1;i<=2*n;i++){
		for(int j=0;j<=n;j++){
			dp[i][j]=dp[i-1][j];
			if(j!=0){
				int col1=col_[1],col2=col_[2];
				if(sum[i].col==1){
					int now=col2-j+1;
					if(now>0){
						dp[i][j]=dp[i][j]+dp[i-1][j-1]*sum[i].val%mod*now%mod;
						dp[i][j]%=mod;
					}
				}
				else{
					int now=col1-j+1;
					if(now>0){
						dp[i][j]=dp[i][j]+dp[i-1][j-1]*sum[i].val%mod*now%mod;
						dp[i][j]%=mod;
					}
				}
			}
//			cout<<dp[i][j]<<' ';
		} 
//		cout<<endl;
		col_[sum[i].col]++;
	}
	cout<<dp[2*n][n]*qpow(frac1,mod-2)%mod<<endl;
	return 0;
}//你说你会哭 不是因为在乎  
```
