在校内打比赛遇到这道题目，当时觉得是唯一可做题目，维护了一个线段树，然后伪了。

然后正解是分治。~~（线段树用到了分治思想，赢）~~

## 暴力

这道题其实暴力分很好拿，就是设计 $f_{i,[0/1]}$ 表示 $i$ 表示第几轮，$0/1$ 表示取或不取：

$$

\begin{aligned}

&f_{i,1}=f_{i-1,0}+a_i\\

&f_{i,0}=\max(f_{i-1,0},f_{i-1,1})

\end{aligned}

$$

然后这个是 $O(n)$ 的，套上枚举的长度和起点就是 $O(n^3)$。

然后稍微转换一下可以变成 $O(n^2)$ 的做法：

```
#include<iostream>
#include<cstdio>
using namespace std;
int n;
#define ll long long
ll a[200010],dp[5][5],ans;
const ll mod=998244353;
int main(){
    scanf("%d",&n);
    for(int i=1;i<=n;i++){
        scanf("%lld",&a[i]);
    }
    for(int i=1;i<=n;i++){
        int now=0;
        dp[1][0]=dp[1][1]=dp[0][1]=dp[0][0]=0;
        for(int j=i;j<=n;j++){
            now^=1;
            dp[now][1]=dp[now^1][0]+a[j];
            dp[now][0]=max(dp[now^1][1],dp[now^1][0]);
            ans+=max(dp[now][1],dp[now][0]);
            ans%=mod;
        }
    }
    printf("%lld",ans);
    return 0;
}
```

## 正解

然后考虑正解分治，以中点 $mid$ 分界，设：

* $lf_{i,[0/1],[0/1]}$ 表示现在到第 $i$ 轮，第一个 $0/1$ 表示是否选 $mid$，第二个 $0/1$ 表示是否选择第 $i$ 个元素。

* $rf_{i,[0/1],[0/1]}$ 表示现在到第 $i$ 轮，第一个 $0/1$ 表示是否选 $mid+1$，第二个 $0/1$ 表示是否选择第 $i$ 个元素。

为了简单表示，我们这样写：

* $lg_{i,[0/1]}$ 是 $mid$ 向左，$1$ 表示选 $mid$，$0$ 表示不选 $mid$ 的最大值，即 $\max(lf_{i,[0/1],0},lf_{i,[0/1],1})$。

* $rg_{i,[0/1]}$ 是 $mid+1$ 向右，$1$ 表示选 $mid+1$，$0$ 表示不选 $mid+1$ 的最大值，即 $\max(rf_{i,[0/1],0},rf_{i,[0/1],1})$。

对于区间 $[l,r]$，因此就有：

**对于 $lg$ 和 $rg$，第二维的 $[0,1]$ 只可能是 $(0,0)$，$(0,1)$，$(1,0)$，因为 $mid$ 与 $mid+1$ 相邻。**

即：

$$


\sum_{i=l}^{mid}\limits \sum_{j=mid+1}^{r}\limits \max(lg_{i,0}+rg_{j,1},lg_{i,1}+rg_{j,0},lg_{i,0}+rg_{j,0})


$$

**然后我们发现 $\max()$ 这里面三种方案 $(0,0),(0,1),(1,0)$ 都与 $(0,0)$ 存在交集。**

然后对他进行一个优雅的转化：

$$

\begin{aligned}
&\max(lg_{i,0}+rg_{j,1},lg_{i,1}+rg_{j,0},lg_{i,0}+rg_{j,0})=\\

&\max(lg_{i,1}-lg_{i,0},rg_{j,1}-rg_{j,0},0)+lg_{i,0}+rg_{j,0}
\end{aligned}

$$

于是现在我们设 $fl_i=\max(lg_{i,1}-lg_{i,0},0),fr_i=\max(rg_{i,1}-rg_{i,0},0)$，原本的式子就被转化：

要求三个区间 $\max \left\{ lg_{i,0}+rg_{j,1}, lg_{i,1}+rg_{j,0}+lg_{i,1}+rg_{j,0}\right\}$ 的原因是我们只会从三种方案合并两个区间：$mid$ 和 $mid+1$ 都不取，或只取 $mid$ 和 $mid+1$ 其中之一。至于转换到下一行的等式 $\max(0,lg_{i,1}-lg_{i,0},rg_{j,1} - rg_{j,0}) + lg_{i,0} + rg_{j,0}$ 的方式是在原 $\max$ 的式子中的每一项的后面都减上 $lg_{i,0}+rg_{j,0}$ 就行，记得在 $\max$ 外面再加回来。

$$

\sum_{i=l}^{mid}\limits \sum_{j=mid+1}^{r}\limits (\max(fl_i,fr_j)+lg_{i,0}+rg_{j,0})

$$

## 代码实现

如何实现代码？

我们整个递归函数里会递归的深度总共是 $\log(n)$ 层，每一层稳定会将 $n$ 个元素都遍历，所以总复杂度是 $n\log(n)$，与归并排序十分类似。

正确性方面我们每次都都会将小区间一步步扩展到大区间。若我们要处理 $l \sim r$ 区间内的数，这就代表我们已经从递归的下层出来了，此时我们再枚举一遍以 $mid$ 为右端点，$l$ 为最小的左端点的每个区间，右边同理，这时我们可以将右边的区间加上左边的区间，这时我们就会将 $l \sim r$ 的每一个包含 $mid$ 与 $mid + 1$ 的区间处理处理来了。那不包含 $mid$ 与 $mid + 1$ 的区间怎么办呢？因为我们已经从下层递归出来，处理完范围为 $l \sim mid$ 和 $mid + 1 \sim r$ 递归了，所以在 $l \sim mid$ 和 $mid + 1 \sim r$ 内的区间都已经处理完不用管了。

我们发现，对于 $lg_{i,0},rg_{j,0}$ 我们可以像和最开始一样的转移方程 $O(n)$ 求出。

具体来说，我们可以重新设置一个 $dp_{i,[0/1]}$ 表示第 $i$ 轮选或不选这个数，通过给 $dp_{mid}$ 赋极大值和 $a_i$ 来保证 $[0/1]$ 即 $mid$ 位置上选不选的问题，因此 $mid$ 选不选是知道的，因此求 $lg$ 选择倒着枚举，求 $rg$ 正着枚举，于是有代码：

```
  for(register int i=l;i<=r;++i){
	//清空 
		dp[i][0]=dp[i][1]=0;
	}
	
	//处理lg[i][0],[mid][1]是MYMIN不会选 
	dp[mid][0]=0;
	dp[mid][1]=MYMIN;
	lg[mid][0]=0;
	for(register int i=mid-1;i>=l;--i){
		dp[i][0]=max(dp[i+1][0],dp[i+1][1]);
		dp[i][1]=dp[i+1][0]+a[i];
		lg[i][0]=max(dp[i][0],dp[i][1]);
	}
	
	//处理rg[i][0],[mid+1][1]是MYMIN不会选 
	dp[mid+1][0]=0;
	dp[mid+1][1]=MYMIN;
	rg[mid+1][0]=0;
	for(register int i=mid+2;i<=r;++i){
		dp[i][0]=max(dp[i-1][0],dp[i-1][1]);
		dp[i][1]=dp[i-1][0]+a[i];
		rg[i][0]=max(dp[i][0],dp[i][1]);
	}
	
	for(register int i=l;i<=r;++i){
	//清空 
		dp[i][0]=dp[i][1]=0;
	}
	
	//处理lg[i][1],[mid][1]是a[mid]会选 
	dp[mid][0]=MYMIN;
	dp[mid][1]=a[mid];
	lg[mid][1]=a[mid];
	for(int i=mid-1;i>=l;--i){
		dp[i][0]=max(dp[i+1][0],dp[i+1][1]);
		dp[i][1]=dp[i+1][0]+a[i];
		lg[i][1]=max(dp[i][0],dp[i][1]);
	}
	
	//处理rg[i][1],[mid+1][1]是a[mid+1]会选 
	dp[mid+1][0]=MYMIN;
	dp[mid+1][1]=a[mid+1];
	rg[mid+1][1]=a[mid+1];
	for(int i=mid+2;i<=r;++i){
		dp[i][0]=max(dp[i-1][0],dp[i-1][1]);
		dp[i][1]=dp[i-1][0]+a[i];
		rg[i][1]=max(dp[i][0],dp[i][1]);
	} 
```

而对于 $\max(fl_i,fr_j)$，我们可以对 $fl$，$cg$ 排序，然后单调指针扫一遍。

还有一个最重要的就是我们如何把 $O(n^2)$ 的求和改成 $O(n)$。首先，我们可以将上面的内个取 $\max$ 的式子中，在外面的 $lg_{i,0}+rg_{j,0}$ 在我们最终的答案 $ans$ 中先加上。我们先观察式子：

$$\sum^{mid} _ {i=l} \sum ^ {r} _ {j = mid + 1}\max(0,lg_{i,1}-lg_{i,0},rg_{j,1} - rg_{j,0}) + lg_{i,0} + rg_{j,0}$$

我们可以发现对于每个 $lg_{i,0}$ 一共要加 $r-(mid+1)+1$ 次，而对于每个 $rg_{j,0}$，一共要加 $mid - l + 1$次，于是在遍历每个 $lg_{i,0}$，$lg{i_1}$ 求 $fl{i}$ 与 $rg_{j,0}$，$rg{j,1}$ 求 $fr{j}$ 时可以直接在答案 $ans$ 加上。

继续考虑两个 $\sum$ 该怎么优化。我们发现当 $fl_{i}$ 大于 $fr_{j}$ 时我们一定选 $fl_{i}$，那么也许我们能找出所有比 $fl{i}$ 小的数的个数然后将 $fl_{i,0}$ 的值乘上找出来的个数就能求出来 $\max$ 里面为 $fl_{i}$ 的贡献了？对，这就是正解思路。我们将 $fl_{i,0}$ 与 $fr_{j}$ 分别以权值大小按升序排列，维护两个分别在 $fl_{i}$ 和 $fr_{j}$ 上的单指针，然后乘起来就行了。

总时间复杂度 $O(n\log n)$。

```
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define MYMAX 0x3f3f3f3f3f3f3f3f
#define MYMIN -MYMAX
#define solve ewq 
const int maxn=2e5+50,mod=1e9+7;

int ans;
int n,a[maxn];
int dp[maxn][2];
int lg[maxn][2],rg[maxn][2];
int fl[maxn],fr[maxn];

void input(){
	scanf("%lld",&n);
	for(int i=1;i<=n;++i){
		scanf("%lld",&a[i]);
	}
}

void solve(int l,int r){
	if(l==r){
		ans=(ans+a[l])%mod;
		return;
	}
	int mid=(l+r)>>1;
	solve(l,mid);
	solve(mid+1,r);
	
	for(register int i=l;i<=r;++i){
	//清空 
		dp[i][0]=dp[i][1]=0;
	}
	
	//处理lg[i][0],[mid][1]是MYMIN不会选 
	dp[mid][0]=0;
	dp[mid][1]=MYMIN;
	lg[mid][0]=0;
	for(register int i=mid-1;i>=l;--i){
		dp[i][0]=max(dp[i+1][0],dp[i+1][1]);
		dp[i][1]=dp[i+1][0]+a[i];
		lg[i][0]=max(dp[i][0],dp[i][1]);
	}
	
	//处理rg[i][0],[mid+1][1]是MYMIN不会选 
	dp[mid+1][0]=0;
	dp[mid+1][1]=MYMIN;
	rg[mid+1][0]=0;
	for(register int i=mid+2;i<=r;++i){
		dp[i][0]=max(dp[i-1][0],dp[i-1][1]);
		dp[i][1]=dp[i-1][0]+a[i];
		rg[i][0]=max(dp[i][0],dp[i][1]);
	}
	
	for(register int i=l;i<=r;++i){
	//清空 
		dp[i][0]=dp[i][1]=0;
	}
	
	//处理lg[i][1],[mid][1]是a[mid]会选 
	dp[mid][0]=MYMIN;
	dp[mid][1]=a[mid];
	lg[mid][1]=a[mid];
	for(register int i=mid-1;i>=l;--i){
		dp[i][0]=max(dp[i+1][0],dp[i+1][1]);
		dp[i][1]=dp[i+1][0]+a[i];
		lg[i][1]=max(dp[i][0],dp[i][1]);
	}
	
	//处理rg[i][1],[mid+1][1]是a[mid+1]会选 
	dp[mid+1][0]=MYMIN;
	dp[mid+1][1]=a[mid+1];
	rg[mid+1][1]=a[mid+1];
	for(register int i=mid+2;i<=r;++i){
		dp[i][0]=max(dp[i-1][0],dp[i-1][1]);
		dp[i][1]=dp[i-1][0]+a[i];
		rg[i][1]=max(dp[i][0],dp[i][1]);
	}
	
//	for(int i=1;i<=n;++i){
//		printf("%lld lg1= %lld lg2= %lld\n",i,lg[i][1],lg[i][2]);
//		printf("%lld rg1= %lld rg2= %lld\n",i,rg[i][1],rg[i][2]); 
//	}
	
	//处理fl,fr 
	for(register int i=l;i<=mid;++i){
		fl[i]=max(lg[i][1]-lg[i][0],(long long)0);
		ans=(ans+lg[i][0]*(r-mid))%mod;
	}
	for(register int i=mid+1;i<=r;++i){
		fr[i]=max(rg[i][1]-rg[i][0],(long long)0);
		ans=(ans+rg[i][0]*(mid-l+1))%mod;
	}
	sort(fl+l,fl+mid+1);
	sort(fr+mid+1,fr+r+1); 
	
//	for(int i=1;i<=n;++i){
//		printf("%lld fr= %lld\n",i,fr[i]);
//		printf("%lld fl= %lld\n",i,fl[i]); 
//	}
	
	int sl=l,sr=mid;
	while(sl<=mid){
    //在sl++之前我们的fr[sr+1]是大于fl[sl]
    //当sl++后若进入了本个循环就意味着fr[sr+1]小于等于fl[sl]了
    //f[sl]大于fr[sr+1],不能算上sl,fr[sl-1]时是小于fr[sr+1]的最大值,所以fl[i]小于fr[sr+1]的下标i一共有sl-1-l+1个
		while(fr[sr+1]<=fl[sl] && sr<r)	<% ++sr;ans=(ans+fr[sr]*(sl-l))%mod; %> 
		ans=(ans+fl[sl]*(sr-mid))%mod;
		++sl;
	}
	while(sr<r)	<% ++sr;ans=(ans+fr[sr]*(mid-l+1))%mod; %>
//	cout<<"###"<<l<<' '<<r<<' '<<ans<<endl;
	return;
}

signed main(){
//	freopen("in.txt","r",stdin);
//	freopen("mine.txt","w",stdout);
	input();
	solve(1,n);
	printf("%lld",ans); 
	return 0;
}

```
