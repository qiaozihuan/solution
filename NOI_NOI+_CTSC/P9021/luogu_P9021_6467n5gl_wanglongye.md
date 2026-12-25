另一种 dp 状态。

:::info[题意]
节点有关闭/开启的 $0/1$ 状态，每次操作可以将节点状态反转，求一个最短（次数最少）操作序列，满足对于每个节点 $i$，都存在某一操作前缀，使得操作后节点状态 $j$ 为 $1$ 当且仅当 $j$ 在 $i$ 子树中（原题的“每一个顶点的子树，都有一个时刻，开启的顶点集合恰好是该子树中的节点”），并且最终节点状态全 $0$。输出最短长度。
:::
:::info[思路]
显然的策略是充分利用以某一个儿子为根的子树的状态。显然只有子树内节点全关闭/开启（后称为 $0/1$）时才能利用子树。

定义 $dp_{i,0/1,0/1}$ 表示以 $i$ 为根的子树，由全 $0/1$ 经过若干操作，使 $i$ 子树中的每个子树都经过“开启的节点集合恰好是该子树的节点”状态（后称为“使 $i$ 子树内所有子树满足要求”或省略，可根据 dp 状态确定初始和最终的子树状态），最终处于全 $0/1$ 的最小操作次数。

推转移式子（建议结合图片理解）：

### $dp_{i,0,0}$
能够想到两种利用方式：
#### 方式 1
先选一个儿子 $j$ 并将其子树节点处理为全 $1$（同时使 $j$ 子树内所有子树满足要求，操作次数为 $dp_{j,0,1}$）；  
然后将其他子树节点及点 $i$ 处理为全 $1$（使 $i$ 子树满足要求）（定义 $sz_i$ 表示 $i$ 子树大小，次数为 $sz_i-sz_j$）；  
然后选一个儿子 $k$ 并将 $k$ 子树外其他 $i$ 子树内点处理为全 $0$（次数 $sz_i-sz_k$）；  
再将 $k$ 子树节点处理为全 $0$（同时使 $k$ 子树内所有子树满足要求，次数为 $dp_{k,1,0}$）；  
最后将 $i$ 其他所有儿子的子树依次处理（定义 $son_i$ 表示 $i$ 儿子集合，次数为 $\sum_{l \in son_i,l\neq j,l \neq k} dp_{l,0,0}$，即其他所有儿子的子树的 $dp_{l,0,0}$ 之和）；

总次数为 $\min_{j,k \in son_i,j \neq k} (dp_{j,0,1}+2sz_i-sz_j-sz_k+dp_{k,1,0}+\sum_{l \in son_i,l \neq j,l \neq k} dp_{l,0,0})$。（注：所有图片中连了两条线的操作次数，如下图中的 $\sum dp_{l,0,0}$，均表示“这两步操作次数总和等于这个数”。）
![](https://cdn.luogu.com.cn/upload/image_hosting/rza52gix.webp)
#### 方式 2
先选一个儿子 $j$ 并将其子树节点处理为全 $1$；  
然后将其他子树节点及点 $i$ 处理为全 $1$ （使 $i$ 子树满足要求）再处理为全 $0$（次数 $2(sz_i-sz_j)$）；  
然后将 $j$ 子树节点处理为全 $0$（要求 $j$ 子树 $0 \to 1$ 和 $1 \to 0$ 两部分并起来使 $j$ 子树内所有子树满足要求，总次数 $dp_{j,0,0}$）；  
最后将其他子树处理（次数 $\sum_{k \in son_i,k \neq j} dp_{k,0,0}$）；

总次数为 $\min_{j \in son_i} (dp_{j,0,0}+2sz_i-2sz_j+\sum_{k \in son_i,k \neq j} dp_{k,0,0}) = (\sum_{j \in son_i} dp_{j,0,0})+2sz_i-\max_{j \in son_i}2sz_j$。
![](https://cdn.luogu.com.cn/upload/image_hosting/vmcrgxfc.webp)
#### 简单理解为什么这两种方式足够
我们无法想到利用多于两个（以某个儿子为根的）子树状态的方式（即使是利用一个子树的状态再给另一个子树一种状态，也只是方式 1，利用两个子树），而任何利用两个子树的方案不会优于方式 1，利用一个子树的方案不会优于方式 2。
### $dp_{i,0,1}$
这个比较简单，只有一种利用方式：  
选择某个儿子 $j$，先处理其他子树（次数 $\sum_{k \in son_i,k \neq j} dp_{k,0,0}$）；  
再处理子树 $j$（次数 $dp_{j,0,1}$）；  
最后使所有点变为 $1$，让子树 $i$ 满足要求（次数 $sz_i-sz_j$）；

总次数 $\min_{j \in son_i}((\sum_{k \in son_i,k \neq j} dp_{k,0,0})+sz_i-sz_j+dp_{j,0,1})$。
![](https://cdn.luogu.com.cn/upload/image_hosting/et3zlsla.webp)
### $dp_{i,1,0}$
类似于 $dp_{i,0,1}$ 步骤反过来，只不过 $dp_{j,0,1}$ 变为 $dp_{j,1,0}$（转移式自然也和 $dp_{i,0,1}$ 基本相同）。
![](https://cdn.luogu.com.cn/upload/image_hosting/hxz7liml.webp)
### $dp_{i,1,1}$
等等？前三个状态和答案没用到这个状态？那这个状态没有意义了。
### 其他
1. 可以使用归纳法证明 $dp_{i,0,1}=dp_{i,1,0}$，所以 dp 状态可以简化为 $dp_{i,0}$ 和 $dp_{i,1}$，其中 $dp_{i,0}$ 等于原 $dp_{i,0,0}$，即经过一系列操作，$i$ 子树内所有子树均满足过要求，最终状态与初始相同（都是全 $0$）的最小操作数，$dp_{i,1}$ 等于原 $dp_{i,0,1}$（$=dp_{i,1,0}$），即经过一系列操作，$i$ 子树内所有子树均满足过要求，最终状态与初始相反的最小操作数。最终的状态转移（如果 $i$ 儿子过少，可以忽略 $j,k$ （$k$ 仅指 $dp_{i,0}$ 转移式子中的 $k$）中的一个或两个，代码中通过 `mx0,mx1` 维护最大、次大值，并通过初值为 $0$ 处理这一点）：
   - $$\begin{aligned} dp_{i,0}&=\min(\min_{j,k \in son_i,j \neq k} (dp_{j,1}+2sz_i-sz_j-sz_k+dp_{k,1}+\sum_{l \in son_i,l \neq j,l \neq k} dp_{l,0}),(\sum_{j \in son_i} dp_{j,0})+2sz_i-\max_{j \in son_i}2sz_j) \\ &=2sz_i+(\sum_{j \in son_i} dp_{j,0})-\max(\max_{j,k \in son_i,j \neq k} (dp_{j,0}+sz_j-dp_{j,1}+dp_{k,0}+sz_k-dp_{k,1}),2\max_{j \in son_i} sz_j) \end{aligned}$$
   - $$\begin{aligned} dp_{i,1}&=\min_{j \in son_i}((\sum_{k \in son_i,k \neq j} dp_{k,0})+sz_i-sz_j+dp_{j,1}) \\ &=sz_i+(\sum_{j \in son_i}dp_{j,0})-\max_{j \in son_i}(dp_{j,0}+sz_j-dp_{j,1}) \end{aligned}$$
2. 叶子节点的 $dp$ 值为：$dp_{i,0}=2,dp_{i,1}=1$；答案为 $dp_{1,0}$；
3. 通过上面的式子，将 $dp_{j,0}+sz_j-dp_{j,1}$ 的最大值与次大值及 $sz_j$ 的最大值提出来求（可以归纳证明对于每个节点 $j$ 有 $dp_{j,0}>dp_{j,1}$），这道题就做完了。
:::
:::success[代码]
[提交记录](https://www.luogu.com.cn/record/302137214)
```cpp
#include<cstdio>
#include<algorithm>
#include<vector>
using namespace std;
const int N=2e5+5;
int dp[N][2],n,sz[N];
vector<int> v[N];
void dfs(int fa,int nw) {
	sz[nw]=1;
	int mx0=0,mx1=0,mxsz=0;
	for(int i=0;i<v[nw].size();i++) {
		int to=v[nw][i]; 
		dfs(nw,to);
		sz[nw]+=sz[to];
		int val=dp[to][0]+sz[to]-dp[to][1];
		if(val>=mx0) {
			mx1=mx0;
			mx0=val;
		} else if(val>mx1) mx1=val;
		dp[nw][0]+=dp[to][0];
		dp[nw][1]+=dp[to][0];
		mxsz=max(sz[to],mxsz);
	}
	dp[nw][0]+=(sz[nw]<<1)-max(mx0+mx1,mxsz<<1);
	dp[nw][1]+=sz[nw]-mx0;
}
int main() {
	scanf("%d",&n);
	for(int i=2;i<=n;i++) {
		int x;
		scanf("%d",&x);
		v[x].push_back(i);
	}
	dfs(0,1);
	printf("%d\n",dp[1][0]);
	return 0;
}
```
:::
:::info[AI 使用声明]
使用 AI 挑出部分描述和式子错误。
:::
