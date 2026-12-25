## 一.题目大意

给出一个序列 $A$，你可以花费 $1$ 的代价使序列中某一个数加 $1$ 或减 $1$，请求出最小的代价使得序列中每相邻两项差的绝对值 $\le h$。

## 二.思路概述

观察 subtask $1,2,6$ 的数据范围，我们可以很轻松的写出一个 $O(N\times H\times M)$ 的DP。（$M$ 表示 $\max\{S_i\}$）

我们设 $f_{i,j}$ 表示只考虑序列的前 $i$ 项，且第 $i$ 项值为 $j$ 的最小代价，则很明显有：

$$$dp_{i,j}=|S_i-j|+\min_{k=j-H}^{j+H} dp_{i-1,k}$$$

考虑 $dp_{i,j}$ 关于 $j$ 的图像，~~也许不难想到~~这个图像是下凸的。于是考虑 slope trick 优化 DP。

首先观察 $dp_i$ 的图像和 $dp_{i-1}$ 的图像有什么关系。容易发现，$\min_{k=j-H}^{j+H} dp_{i-1,k}$ 这一步相当于把图像从中间劈开，左半边函数向左平移 $H$ 格，右半边函数向右平移 $H$ 格，再用一条水平线段连接左右两边。而 $|S_i-j|$ 这一步则是加上一个以 $S$ 为顶点的 $V$ 形函数。

套路地用堆维护拐点。因为这个函数中间是水平的，所以想到左边开一个大根堆，右边开一个小根堆。接下来依旧分情况讨论：

1. $S_i$ 在水平线段上：此时 $S_i$ 成为了新的拐点，直接向两边的函数中各插入一个 $S_i$ 即可。
2. $S_i$ 在原函数的左边一段上：此时左边新插入了一个值，所以原来的顶堆会被弹到右边。为了维护斜率还需要在左边重复插入一个 $S_i$。
3. $S_i$ 在原函数的右边一段上：与左边同理。

然后就没了。

## 三.代码

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=2e5+10;

ll n,h,x,ans,tl,tr;
priority_queue<ll> ql;
priority_queue<ll,vector<ll>,greater<ll>> qr;

int main(){
	
	cin>>n>>h;
	for(int i=1;i<=n;i++){
		
		tl-=h,tr+=h;
		cin>>x;
		
		if(i==1){
			
			ql.push(x-tl),qr.push(x-tr);
			continue;
		}
		
		ll l=ql.top()+tl,r=qr.top()+tr;
		
		if(x>=l&&x<=r) ql.push(x-tl),qr.push(x-tr);
		else if(x<l){
			
			ans+=l-x;
			ql.push(x-tl),ql.push(x-tl);
			qr.push(ql.top()+tl-tr);
			ql.pop();
		}
		else if(x>r){
			
			ans+=x-r;
			qr.push(x-tr),qr.push(x-tr);
			ql.push(qr.top()+tr-tl);
			qr.pop();
		}
	}
	
	cout<<ans<<'\n';
	
	return 0;
}
```
