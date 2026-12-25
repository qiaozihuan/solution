首先我们注意到一个性质，就是的每一段选择的颜色一定会在段的首和尾都出现。

其实很好证明，如果我们选择的颜色 $s_0$ 没有出现在这一段的首或尾，那么我们可以把这一段的开头没出现 $s_0$ 的部分割下来给前面的段，结尾没出现 $s_0$ 的部分割下来给后面的段，这样这一段的答案不会减少。前后段的答案还有可能增大。

所以我们维护一个 $sum_i$，表示从 $1$ 到 $i$ 中 $s_i$ 这种颜色的出现次数。然后我们可以得到下面的公式。

$$dp_i=\max_{1\le j\le i,s_j=s_i} \{f_{j-1}+(sum_i-sum_j+1)^2\}$$

接下来我们就可以写出暴力代码了。

```cpp
R(n);
for(int i=1;i<=n;++i){
	R(s[i]);
	sum[i]=sum[lst[s[i]]]+1;
	lst[s[i]]=i;
}
for(int i=1;i<=n;++i){
	for(int j=1;j<=i;++j){
		if(s[i]==s[j]){
			dp[i]=max(dp[i],dp[j-1]+s[i]*(sum[i]-sum[j]+1)*(sum[i]-sum[j]+1));
		}
	}
}
cout<<dp[n];
```
这样做复杂度为 $\Theta(n^2)$，我们考虑使用斜率优化。不会斜率优化的也可以看[我的博客](https://www.luogu.me/article/keovo605)。

首先我们把式子拆开，假设 $i$ 要从 $j$ 转移。

这里注意 $s_i$ 和 $s_j$ 是相等的。

$$dp_i-s_i(sum_i+1)^2+2s_isum_isum_j=dp_{j-1}+s_jsum_j(sum_j-2)$$

然后这就可以看做是一条直线，其中 $y=dp_{j-1}+s_jsum_j(sum_j-2)$，$x=sum_j$，$k=2s_isum_i$，$b=dp_i-s_i(sum_i+1)^2$。

每一个 $j$ 都可以变成一个点 $(sum_j,dp_{j-1}+s_jsum_j(sum_j-2))$，然后尝试让这条直线过每一个点，截距最大时，$dp_i$ 取最大值。

这道题让我们求最大值，我们需要维护一个上凸壳，简单画一下图就可以知道上凸壳下面的点永远不会用到。

![](https://cdn.luogu.com.cn/upload/image_hosting/dj8qedui.png)

黄、绿、紫三种颜色的线分别代表以图中两条浅蓝色线的斜率为分界，不同范围内的斜率。

可以发现下面的红色点都不会成为最优决策点。

我们通常斜率优化是使用单调队列，因为要去除前面不优的点。但这道题使用上凸壳，所以我们需要找到从后往前第一个斜率比询问斜率大的，然后因为斜率单增，后面的线就用不到了。所以使用单调栈即可。

代码如下。

```cpp
#define R(x) x=read()
#define int long long
const int N=100005,M=10005;
int n,s,sum[N],lst[M],dp[N];
vector<int>st[M];
int Y(int i){
	return dp[i-1]-2*s*sum[i]+s*sum[i]*sum[i];
}
double slope(int i,int j){
	return 1.0*(Y(i)-Y(j))/(sum[i]-sum[j]);
}
#define top st[s].size()-1
signed main() {
	R(n);
	for(int i=1;i<=n;++i){
		R(s);
		sum[i]=sum[lst[s]]+1;
		lst[s]=i;
		dp[i]=dp[i-1]+s;
		if(sum[i]==1){
			st[s].push_back(i);
			continue;
		}
		while(st[s].size()>=2&&slope(st[s][top],st[s][top-1])<=2*s*sum[i])st[s].pop_back();
		dp[i]=max(dp[i],dp[st[s][top]-1]+s*(sum[i]-sum[st[s][top]]+1)*(sum[i]-sum[st[s][top]]+1));
		while(st[s].size()>=2&&slope(st[s][top],st[s][top-1])<=slope(st[s][top],i))st[s].pop_back();
		st[s].push_back(i);
	}
	cout<<dp[n]<<"\n";
	return 0;
}
```
