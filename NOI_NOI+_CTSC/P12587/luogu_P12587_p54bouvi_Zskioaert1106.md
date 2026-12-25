题目传送门：[P12587 「KTSC 2019 R2」外星仙人掌](https://www.luogu.com.cn/problem/P12587)

[紫题](https://www.luogu.com.cn/problem/P16702)的 $16$ 分还是[紫题](https://www.luogu.com.cn/problem/P12587)这一块。

### 题目分析

题目所求等于每个位置的前缀 $\max$ 加后缀 $\max$ 减全局 $\max$ 减全局和，后两者容易维护。

由于不带修，所以用单调栈求出每个位置向左向右第一个大于它的位置 $L_i,R_i$。这样 $(L_i,i]$ 的后缀 $\max$ 都是 $a_i$，另一侧同理。

倍增维护 $k$ 阶 $L,R$ 及其贡献和，时间复杂度 $O\left( (n+q) \log n \right)$。

### 代码实现

:::info[单调栈倍增数组预处理]
处理 ST 表维护区间 $\max$，前缀和维护区间和。

对于前后缀 $\max$，我们计算每个管辖段的贡献（区间长度个 $a_i$），然后处理其倍增数组以便高效求和。

```cpp
{
  for(int i=1;i<=n;i++)st[0][i]=a[i],sum[i]=sum[i-1]+a[i];
  stack<int>t;
  for(int i=n;i;i--){
    while(!t.empty()&&a[t.top()]<a[i]){
      L[0][t.top()]=i;
      Lmx[0][t.top()]=a[t.top()]*(t.top()-i);
      t.pop();
    }
    t.push(i);
  }
  while(!t.empty()){
    Lmx[0][t.top()]=a[t.top()]*(t.top());
    t.pop();
  }
  for(int i=1;i<=n;i++){
    while(!t.empty()&&a[t.top()]<a[i]){
      R[0][t.top()]=i;
      Rmx[0][t.top()]=a[t.top()]*(i-t.top());
      t.pop();
    }
    t.push(i);
  }
  while(!t.empty()){
    R[0][t.top()]=n+1;
    Rmx[0][t.top()]=a[t.top()]*(n+1-t.top());
    t.pop();
  }
  for(int i=0;i<=lg[n];i++)R[i][n+1]=n+1;
  for(int i=1;i<=lg[n];i++)
    for(int j=1;j<=n;j++){
      st[i][j]=max(st[i-1][j],st[i-1][j+(1<<i-1)]);
      L[i][j]=L[i-1][L[i-1][j]],R[i][j]=R[i-1][R[i-1][j]];
      Lmx[i][j]=Lmx[i-1][j]+Lmx[i-1][L[i-1][j]],Rmx[i][j]=Rmx[i-1][j]+Rmx[i-1][R[i-1][j]];
    }
}
```
:::

:::info[回答询问]
对于未超过端点的 $L,R$，我们直接调用预处理的贡献和；对于超过端点的最大值，我们的贡献截至 $l,r$ 本身，因此单独计算即可。

```cpp
long long query(int l,int r){
	long long ans=sum[l-1]-sum[r]-get(l,r)*(r-l+1);
	{
		int x=l;
		for(int i=lg[n];i>=0;i--)
			if(R[i][x]<=r){
				ans+=Rmx[i][x];
				x=R[i][x];
			}
		ans+=a[x]*(r-x+1);
	}
	{
		int x=r;
		for(int i=lg[n];i>=0;i--)
			if(L[i][x]>=l){
				ans+=Lmx[i][x];
				x=L[i][x];
			}
		ans+=a[x]*(x-l+1);
	}
	return ans;
}
```
:::

[AC 记录](https://www.luogu.com.cn/record/311326009)。
