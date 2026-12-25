题目大意请见官方题解。

## 思路

### 最大化策略

不难想到，一定是从下到上再从上到下，这样“之”字的路径一定最优，注意起点终点的限制。

我们可以把两个数组合并到一个数组 $x$，排序后 $x_n$ 即为中间值，上下跑即可。

### 公式

记 $S_1 = \sum_{i=1}^n x_i$，$S_2 = \sum_{i=n+1}^{2n} x_i$，则基础时间（不考虑约束的最大值）为：

$$
\text{ans} = 2(S_2 - S_1)
$$

当上下半层的类型影响是否能直接跨越，需要调整。

调整项 $mx$ 根据它们分别是起点还是终点计算。

我们可以分为两种情况：

1. 上半层有起点：我们可以遍历终点那么调整项贡献不变，为 $f_i$，直接 `mx=max(mx,f[i])`，否则 $x_n$ 以后贡献跑满了 `mx=max(mx,(x[n]<<1)-f[i])`。

2. 上半层没有起点，那么我们就必须舍弃一些贡献，先判断 $x_n,x_{n+1}$ 是否分别为，起点和终点：如果是，那么终点 $x_{n+1}$ 为最优，直接调整 `mx=(x[n]<<1)-x[n+1]` 即可；否则我们可以分为 $3$ 种情况：

- 走 $n-1$，终点不变 `mx=(x[n-1]<<1)-x[n+1]`；
- 走 $n$ 终点变为 $n+2$，`mx=(x[n]<<1)-x[n+2]`；
- 不走“之”字，去找下一个起点，`mx=(x[n]<<2)-(x[n+1]<<1)-x[n+1]`；

然后调整项为这三种情况的最大值。

### 步骤

1. 排序得 $x_1 \dots x_{2n}$。
2. 计算 $\text{ans} = \sum_{i=1}^n (x_{i+n} - x_i) \times 2$。
3. 分类讨论，计算调整项 $mx$。
4. 输出 $\text{ans} + mx$。

时间复杂度 $O(n \log n)$ 可以通过。

:::info[code]
```
#include<bits/stdc++.h>
#define int long long

using namespace std;
const int N=2e5+10;
int T;
int n;
int ans,mx;
int s[N],f[N],x[N];
inline bool cmp(int a,int b){
	return a>b;
}
map<int,int>mp;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--){
		bool op=0;
		ans=-1,mx=-0x7f7f7f7f7f7f7f7f;
		cin>>n;
		
		for(int i=1;i<=n;i++){
			cin>>s[i]>>f[i];
			mp[s[i]]=-i;mp[f[i]]=i;
			x[i]=s[i];x[i+n]=f[i];
		}
		
		if(n==1){
			cout<<s[1]-1+abs(f[1]-s[1])<<'\n';
			continue;
		}
		
		sort(x+1,x+((n<<1)|1));
		
		for(int i=1;i<=n;i++) ans+=((x[i+n]-x[i])<<1);
		
		for(int i=n+1;i<=(n<<1);i++){
			if(mp[x[i]]<0){
				op=1;
				break;
			}
		}
		
		if(op){
			for(int i=1;i<=n;i++){
				if(f[i]<=x[n])mx=max(mx,f[i]);
				else mx=max(mx,(x[n]<<1)-f[i]);
			}
		}else{
			if(mp[x[n]]!=-mp[x[n+1]]) mx=(x[n]<<1)-x[n+1];
			else mx=max({(x[n-1]<<1)-x[n+1],(x[n]<<1)-x[n+2],(x[n]<<2)-(x[n+1]<<1)-x[n+1]});
		}
		cout<<ans+mx<<'\n';
	}
	return 0;
}
```
:::
