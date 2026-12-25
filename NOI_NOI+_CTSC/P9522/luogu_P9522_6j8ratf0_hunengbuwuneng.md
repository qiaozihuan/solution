## [P9522 [JOISC 2022] 错误拼写](https://www.luogu.com.cn/problem/P9522)

## 日志

2025.10.5 初稿。

## 前言

本篇题解耗费了蒟蒻不少时间，本题解讲述了具体的实现流程，可以辅助理解。

## 题意

略。

## 思路

我们分类讨论一下：

1. 若 $A_j\le B_j$，则表示对于所有 $l$，若第 $S_{A_j\sim l}$ 位相同，第 $l+1$ 位非严格递减。其中 $A_j\le l\le B_j$ 。
2. 若 $A_j\ge B_j$，则表示对于所有 $l$，若第 $S_{B_j\sim l}$ 位相同，第 $l+1$ 位非严格递增。其中 $B_j\le l\le A_j$ 。

欸我们发现：**只要较小值在指定部分的最长相同部分的后一位非严格递增 $/$ 递减即可满足条件**。

之后我们先统一讨论 $A_j\le B_j$ 的情况。

数据再大我们都还来得及枚举用哪个字母，所以不难想到二维 $dp$。

但是由于我们有一个**最长相同部分**，所有我们可以记一下是否还在与前一位相同。

$dp_{i,j,0/1}$ 表示前 $i-1$ 位考虑完时第 $i$ 位选 $j$ 的方案数,第三维表示是否**与前一位相同**。

那我们就很简单设置了，首先无论之前有没有延续，现在都可以延续：
$$
dp_{i,j,1}=dp_{i-1,j,0}+dp_{i-1,j,1}
$$
那么我们只需要讨论变化结果即可，首先考虑从字母 $k$ 转移过来，接着判断如此转移是否符合所有限制。

若不符合，则无法转移，如果可以，那还需找到一个转移位置。在转移位置之前的位置是可以不同的，所以从这个位置以这个字母转移过来即可，需要注意的是如果从 $0$ 转移过来的话就是直接 $+1$。
$$
dp_{i,j,0}=\sum{dp_{x,k,0}}\\
dp_{0,j,0}=1
$$
但此时复杂度过高，我们还需优化一下。

可以看到其实这里中间找转移位置的时间被大部分浪费了，不难发现每次转移都是一段区间，我们如果可以快速找到这段区间就能用前缀和来优化了。（注：这里使用二维前缀和，因为枚举转移字母 $k$ 的部分也是可以省掉的）

问题来了，如何快速找到一段相同区间呢？

我们首先可以找出前面最近控制当前位置的限制，判断他的类型，在此之前的值是可以随便值域的。

接下来我们要找出最远的相同类型位置，这一段都是被同类型限制的，再往后就不会产生贡献了。

这一段我们似乎可以 $RMQ$ 预处理出来**每种**限制的最远管辖区间，然后二分查找一下即可。

最后输出 $\sum_{j}{(dp_{n,j,0}+dp_{n,j,1})}$ 即可。

时间复杂度 $\mathcal{O}(26n+nlog(n))$

## 细节处理及实现

首先我们要处理一下限制，转换成我们的表述方式，若为 $0$ 则表示一号限制，反之。
```cpp
	rep(i,1,m){
		int u,v,id=0;
		cin>>u>>v;
		if(u>v){
			id=1;
			swap(u,v);
		}
		c[i]={u,v,id};
	}
```
然后我们要处理每个限制管辖区间的处理了，这里前面提到过，用 $RMQ$ 的方式，把每个起始点的最远右端点标记即可，注意对于两种不同类型的限制要分开处理。
```cpp
long long que(long long k,long long l,long long r){
	long long lg=log2(r-l+1);
	// cout<<k<<" "<<l<<" "<<r<<"="<<max(f[l][k][lg],f[r-(1<<lg)+1][k][lg])<<"\n";
	return max(f[l][k][lg],f[r-(1<<lg)+1][k][lg]);
}


	rep(i,1,m){
		f[c[i].l][c[i].id][0]=max(f[c[i].l][c[i].id][0],c[i].r);
	}
	rep(j,1,20){
		rep(i,1,n-(1<<(j-1))+1){
			rep(k,0,1){
				f[i][k][j]=max(f[i][k][j-1],f[i+(1<<(j-1))][k][j-1]);
			}
		}
	}
```
现在到了 $dp$ 的时候了，我们先预处理：
```cpp
	rep(i,1,26){
		dp[0][i][0]=1;
	}
```
然后我们需要二维前缀和来记录每个位置的非延续情况的 $dp$ 值，这里采用边 $dp$ 边维护的方式，因为前面的部分后面不会受影响，我们每次也只会用到前面的部分。
```cpp
	rep(j,1,26){
		s[0][j]=(dp[0][j][0]+s[0][j-1]+M)%M;
	}


		rep(j,1,26){
			s[i][j]=(dp[i][j][0]+s[i-1][j]+s[i][j-1]-s[i-1][j-1]+M)%M;
		}//i为枚举位置
```
我们先二分出两种类型的最远可控位置，当且仅当另外一种限制不会影响到 $i$ 的位置
```cpp

		long long l=0,r=i,s1,s2;
		while(l<r){
			long long mid=(l+r)/2;
			if(que(1,mid,i-1)<=i-1) r=mid;
			else l=mid+1;
		}
		s1=l;//一类型最远
		l=0,r=i;
		while(l<r){
			long long mid=(l+r)/2;
			if(que(0,mid,i-1)<=i-1) r=mid;
			else l=mid+1;
		}
		s2=l;//二类型最远
```
我们最后就要转移了，据上文可知延续的状态可以从非延续和延续两种转移：
```cpp
			dp[i][j][1]=(dp[i-1][j][0]+dp[i-1][j][1])%M;
```
而非延续的状态则是由一个不受控制的状态的 $k$ 号字母连续一段转移，这里我们用二维前缀和来实现符合条件的 $k$ 和其可能位置：
```cpp
if(i!=1) dp[i][j][0]=(S(s1,1,i-1,j-1)+S(s2,j+1,i-1,26))%M;//if判越界
```
最后愉快的输出答案：
```cpp
	rep(i,1,26){
		ans=(ans+dp[n][i][0]+dp[n][i][1])%M;
	}
	cout<<ans<<"\n";
```



## 代码

```cpp
#include<bits/stdc++.h>
#define rep(i,a,b) for(int i=a;i<=b;++i)
#define debug(a) cout<<#a<<"="<<a<<"\n";
using namespace std;
const long long N=5e5+7,M=1e9+7;
long long n,m,dp[N][27][2],s[N][27],f[N][2][21],ans=0;
struct node{
	long long l,r,id;
};
node c[N];
long long que(long long k,long long l,long long r){
	long long lg=log2(r-l+1);
	// cout<<k<<" "<<l<<" "<<r<<"="<<max(f[l][k][lg],f[r-(1<<lg)+1][k][lg])<<"\n";
	return max(f[l][k][lg],f[r-(1<<lg)+1][k][lg]);
}
long long S(long long sx,long long sy,long long ex,long long ey){
	if(sx>ex||sy>ey) return 0;
	return (s[ex][ey]-(sx>0)*s[sx-1][ey]-s[ex][sy-1]+(sx>0)*s[sx-1][sy-1]+2*M)%M;
}
int main(){
	// freopen("misspelling.in","r",stdin);
	// freopen("misspelling.out","w",stdout);
	cin>>n>>m;
	rep(i,1,m){
		int u,v,id=0;
		cin>>u>>v;
		if(u>v){
			id=1;
			swap(u,v);
		}
		c[i]={u,v,id};
	}
	rep(i,1,m){
		f[c[i].l][c[i].id][0]=max(f[c[i].l][c[i].id][0],c[i].r);
	}
	rep(j,1,20){
		rep(i,1,n-(1<<(j-1))+1){
			rep(k,0,1){
				f[i][k][j]=max(f[i][k][j-1],f[i+(1<<(j-1))][k][j-1]);
			}
		}
	}
	rep(i,1,26){
		dp[0][i][0]=1;
	}
	rep(j,1,26){
		s[0][j]=(dp[0][j][0]+s[0][j-1]+M)%M;
	}
	rep(i,1,n){
		long long l=0,r=i,s1,s2;
		while(l<r){
			long long mid=(l+r)/2;
			if(que(1,mid,i-1)<=i-1) r=mid;
			else l=mid+1;
		}
		s1=l;
		l=0,r=i;
		while(l<r){
			long long mid=(l+r)/2;
			if(que(0,mid,i-1)<=i-1) r=mid;
			else l=mid+1;
		}
		s2=l;
		rep(j,1,26){
			dp[i][j][1]=(dp[i-1][j][0]+dp[i-1][j][1])%M;
			if(i!=1) dp[i][j][0]=(S(s1,1,i-1,j-1)+S(s2,j+1,i-1,26))%M;	
		}
		rep(j,1,26){
			s[i][j]=(dp[i][j][0]+s[i-1][j]+s[i][j-1]-s[i-1][j-1]+M)%M;
		}
		// rep(j,1,26){
		// 	cout<<i<<" "<<j<<"="<<dp[i][j][0]<<"/"<<dp[i][j][1]<<"\n";
		// }
	}
	rep(i,1,26){
		ans=(ans+dp[n][i][0]+dp[n][i][1])%M;
	}
	cout<<ans<<"\n";
    return 0;
}
```
