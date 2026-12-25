# 任务安排

安利一下我的博客，里面是从斜率优化基础讲起的：[斜率优化 dp](https://www.luogu.com.cn/article/k2ytji6i)。

## 题目链接

### [P2365 任务安排 1](https://www.luogu.com.cn/problem/P2365)

### [P10979 任务安排 2](https://www.luogu.com.cn/problem/P10979)

### [P5785 任务安排 3（[SDOI2012] 任务安排 ）](https://www.luogu.com.cn/problem/P5785)

## 前言

这三个题只在数据范围略有不同，~~我是不会告诉你第三题的代码能过所有的~~，根据不同的数据范围我们要选择合适的做法。

## 分析

先设 $dp[i]$ 表示已经完成了前 $i$ 个任务的花费。你会发现，题目中的 $s$ 难以进行处理，这里用到一个很典的思路，统计当前对后面的影响（后面难以统计前面的贡献，那么就在前面对后面有贡献的时候直接累加在前面的值上），状态的定义就这样略有变化。

再前缀和优化一下，$st[i]=\sum_{j=1}^{i} t_j,sc[i]=\sum_{j=1}^{i} c_j$。

这样一来状态转移就相当简单了：

$$dp[i]=\min_{j=1}^{i-1}(dp[j]+st[i] \times (sc[i]-sc[j])+s \times (sc[n]-sc[j]))$$

表示在 $j$ 和 $j+1$ 之间分开，第 $i$ 件物品做完，不计算 $s$ 的截止时间 $st[i]$ 乘上每个物品的花费。同时完成 $j+1$ 到 $n$ 的总时长都要在 $st$ 数组的基础上再加上这一次启动机器的时间 $s$，还要再额外花费 $s \times (sc[n]-sc[j])$。

这样的时间复杂度是 $O(n^2)$ 的，你会发现可以过掉[P2365 任务安排 1](https://www.luogu.com.cn/problem/P2365)。

注意：$0$ 和 $1$ 之间可以进行分割，$j$ 从 $0$
开始枚举。

### code of [P2365 任务安排 1](https://www.luogu.com.cn/problem/P2365)
```cpp
#include<bits/stdc++.h>
using namespace std;
int n;
long long M;
long long c[300005],t[300005];
long long sc[300005],st[300005];
long long dp[300005];
int main(){
	memset(dp,0x3f,sizeof dp);
	cin>>n>>M;
	for(int i=1;i<=n;i++){
		cin>>t[i]>>c[i];
		st[i]=st[i-1]+t[i];
		sc[i]=sc[i-1]+c[i];
	}
	dp[0]=0;
	for(int i=1;i<=n;i++){
		for(int j=0;j<i;j++){
			dp[i]=min(dp[i],dp[j]+st[i]*(sc[i]-sc[j])+M*(sc[n]-sc[j]));
		}
	}
	cout<<dp[n]<<"\n";
	return 0;
}
```
## 进一步地分析

状态转移方程中有含 $i$ 项与含 $j$ 项的乘积，斜率优化没跑了。

把 $\min$ 去掉并拆括号得：

$$dp[i]=dp[j]+st[i] \times sc[i]-st[i] \times sc[j]+s \times sc[n]-s \times sc[j]$$

移项得：

$$dp[j]=(st[i]+s) \times sc[j]+dp[i]-st[i] \times sc[i]-s \times sc[n]$$

令 $y=dp[j],k=st[i]+s,x=sc[j],b=dp[i]-st[i] \times sc[i]-s \times sc[n]$，一定要保证 $b$ 中不含关于 $j$ 的项，因为这样才能将问题转化为最小化 $b$。

如果将 $j$ 在平面直角坐标系中对应的点设为 $(x,y)$。问题就转化成了拿斜率为 $k$ 的线去卡每个点，最小化截距 $b$。

易知最优决策点是下凸包上最后一个斜率小于等于 $k$ 的右端点。

在[P10979 任务安排 2](https://www.luogu.com.cn/problem/P10979)中，$t_i \geq 1$，所以 $st[i]$ 单调递增，进而 $k=st[i]+s$ 单调递增，如果下凸包上某两个点构成的直线的斜率已经不是 $i$ 前面最大的小于等于 $st[i]+s$ 的斜率，由于 $st[i+1]+s>st[i]$，所以该直线的右端点也不可能作为 $i+1$ 的最优决策点。这种特性使得本题可以使用单调队列在维护下凸包的同时维护 $i$ 的最优决策点，时间复杂度 $O(n)$。

注意：

- 单调队列中维护凸包上的点对应的 $j$。
- 维护的点不应存在三点共线，而应当只维护两端点，二分的时候你就知道为啥了。
- 单调队列中应保证至少有两个点再求斜率，deque 难以实现且常数大，建议使用手写队列。
- 维护凸包比较斜率时建议不要使用除法，容易被卡精度，交叉相乘是更好的选择。

### code of [P10979 任务安排 2](https://www.luogu.com.cn/problem/P10979)
```cpp
#include<bits/stdc++.h>
using namespace std;
int n;
long long M;
long long c[300005],t[300005];
long long sc[300005],st[300005];
long long dp[300005];
int q[300005];
long long X(int j){
	return sc[j];
}
long long Y(int j){
	return dp[j];
}
long long up(int i,int j){
	return Y(j)-Y(i);
}
long long down(int i,int j){
	return X(j)-X(i);
}
int main(){
	cin>>n>>M;
	for(int i=1;i<=n;i++){
		cin>>t[i]>>c[i];
		st[i]=st[i-1]+t[i];
		sc[i]=sc[i-1]+c[i];
	}
	int h=0,t=0;
	q[t]=0;
	for(int i=1;i<=n;i++){
		while(h<t&&down(q[h],q[h+1])*(st[i]+M)>=up(q[h],q[h+1])) h++;
		dp[i]=dp[q[h]]+st[i]*(sc[i]-sc[q[h]])+M*(sc[n]-sc[q[h]]);
		while(h<t&&up(q[t],i)*down(q[t-1],q[t])<=up(q[t-1],q[t])*down(q[t],i)){
			t--;
		} 
		q[++t]=i;
	}
	cout<<dp[n]<<"\n";
	return 0;
}
```

而在[P5785 任务安排 3（[SDOI2012] 任务安排 ）](https://www.luogu.com.cn/problem/P5785)中，$t_i$ 可能为负，所以 $st[i]+s$ 不具有单调性。我们就需要记下来 $i$ 前面的点的下凸包上的所有点，再根据下凸包上斜率单调递增的特性进行二分,时间复杂度 $O(n \log n)$。

### code of [P5785 任务安排 3（[SDOI2012] 任务安排 ）](https://www.luogu.com.cn/problem/P5785)
```cpp
#include<bits/stdc++.h>
using namespace std;
int n;
long long M;
long long c[300005],t[300005];
long long sc[300005],st[300005];
long long dp[300005];
int q[300005];
long long X(int j){
	return sc[j];
}
long long Y(int j){
	return dp[j];
}
long long up(int i,int j){
	return Y(j)-Y(i);
}
long long down(int i,int j){
	return X(j)-X(i);
}
int binary_search(int l,int r,long long k){
	int mid=0;
	while(l<r){
		mid=(l+r)>>1;
		if(up(q[mid],q[mid+1])<=down(q[mid],q[mid+1])*k){
			l=mid+1;
		}else{
			r=mid;
		}
	}
	return q[l];
}
int main(){
	cin>>n>>M;
	for(int i=1;i<=n;i++){
		cin>>t[i]>>c[i];
		st[i]=st[i-1]+t[i];
		sc[i]=sc[i-1]+c[i];
	}
	int top=1;
	q[top]=0;
	for(int i=1;i<=n;i++){
		int j=binary_search(1,top,M+st[i]);
		dp[i]=dp[j]+st[i]*(sc[i]-sc[j])+M*(sc[n]-sc[j]);
		while(top>1&&up(q[top],i)*down(q[top-1],q[top])<=up(q[top-1],q[top])*down(q[top],i)){
			top--;
		} 
		q[++top]=i;
	}
	cout<<dp[n]<<"\n";
	return 0;
}
```
