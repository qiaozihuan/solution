# 题解：P14780 [COCI 2025/2026 #3] 国家 / Drzava
## 本题解算法（预估你所适合的题解）
退背包，树形背包

没学过前者的没关系，我也是才学。

## 思路
### 暴力思路
首先看到题目的部分分。我们直接考虑首都为根。简单的跑一边树形背包。每次 $O(n^2)$ 枚举根就是 $O(n^3)$ 。这个非常简单，是听懂后面的关键。没思考的建议先想想。
### 暴力代码
```cpp
#include<bits/stdc++.h>
using namespace std;
/*
dp[i][j]
i子树下防止j个的方案
dp[u][i]=dp[son][j]*dp[u][i-j]
*/
const long long mod=1e9+7;
long long n,dp[3005][3005]
,rt//每次的根
,si[3005]//子树叶子节点数量，换句话讲就是放置的上线
,ans[3005];//记录答案于题目对应
vector<long long> v[3005];//存图
void dfs(long long x,long long fa){
	if(v[x].size()==1&&x!=rt)si[x]=1;//非根节点的可以参与上线计算
	else si[x]=0;//多次一定清空
	for(long long i:v[x]){
		if(i==fa)continue;
		dfs(i,x);
		si[x]+=si[i];//计算当前节点值域
	}
	for(long long i=0;i<=si[x];i++)dp[x][i]=0;//清空一下
	dp[x][0]=1;//初始化一个都不放
	for(long long k:v[x]){
		if(k==fa)continue;
		for(long long i=si[x];i>=0;i--){//经典的背包放置反复更新，枚举背包容量
			for(long long j=1;j<=si[k];j++){//选多少
				if(i<j)break;//边界
				dp[x][i]+=dp[k][j]*dp[x][i-j]%mod;//转移
				dp[x][i]%=mod;
			}
		}
	}
	if(x!=rt)dp[x][1]++;//存在非根节点有只选自己子树都不选的一种情况，根节点有了首都
	dp[x][1]%=mod;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(long long i=1,a,b;i<n;i++){
		cin>>a>>b;
		v[a].push_back(b);
		v[b].push_back(a);
	}
	for(long long i=1;i<=n;i++){//枚举根
		rt=i;
		dfs(i,0);//计算
		for(long long j=0;j<=si[i];j++){
			ans[j+1]+=dp[i][j];//更新答案
			ans[j+1]%=mod;
		}
	} 
	for(long long i=1;i<=n;i++){
		cout<<ans[i]<<" ";
	}
	return 0;
}
```
$O(n^3)$ 在 $600$ 下极限了，然后每次都有取模。导致常数上的不优，没办法拿到，大佬可以尝试卡一下。
## 优化，换根？
这个很明显了，在做的时候你就会乱想，想到可不可以换根。然后你发现，从当前 $u$ 到 $v$ 还有以前 $v$ 的贡献要减，你会感觉特别麻烦。

让我来分析一下，我们直接设立这些。

对于点 `x`：

- $dp[x][i]$：刚才的代码预处理出的，与 $x$ 子树相关的背包系数。
- $si[x]$：$x$ 子树内叶子数，也是 $dp[x]$ 的最高次数上界。
- $up[x][j]$：从 $x$ 的父亲方向传下来的“外部背包”，表示在 $x$ 的父节点方向的背包。
- $upsi[x]$：$up[x]$ 的最高次数上界。
- $base[i]$：把 $dp[x]$ 中去掉自己选，子树都不选的方案。
- $g[i]$：把儿子方向 $base$ 与父亲方向 $up[x]$ 合并后的完整背包。也就是以当前节点为首都的背包。

这么多看着就头疼，我们先分析一下先做什么，很明显退背包第一步就是退，怎么退？

我们看我们最开始的代码最后写的 `dp[x][1]++` 所以第一步就是删掉这个。就是字面的 `dp[x][1]--` 。

当然不能这样，我们实际上先备份 $dp[x]$ 到 $base$ 。

$
base[i]=
\begin{cases}
dp[u][i]-[\,i=1\,], & u\ne1\\
dp[u][i], & u=1
\end{cases}
\qquad i=0,\dots,si[u]
$

然后你就得到了第一步回退，接着需要先合并父方向的状态。

$
g[i]=\sum_{j=0}^{upsi[u]}base[i-j]\cdot up[u][j],
\qquad i=0,\dots,si[u]+upsi[u]
$

这个实际上跟我们暴力的转移一模一样的。只不过要注意我们的边界需要改一下。然后这个地方就要统计答案了。统计答案非常简单，看懂了自然就会。~实在不行去看后面的代码。~

接着就是最难想的一步。我们要枚举子节点，然后每个子节点要求出退掉那个子节点的贡献的状态 $up$ 还有 $upsi$ 。最简单的就是 $upsi$ 。

$
upsi[v]=\max(si[u]+upsi[u]-si[v],\;1)
$

其中最大值前者是所有的叶子节点减去当前子树的，自然得到了子节点向上的所有叶子节点。也就是状态上线。

或许你会问为什么要至少为 $1$ 原因很简单。如果向下的 $dp$ 没有任何贡献是不可能的，上面有节点就必然可以至少放一个。错误原因是因为最开始 $si$ 去掉了一个根节点，在根也有贡献的时候没算。

最后就是 $up$ ，其实只需要一次次按照最开始的转移一个个减掉就可以了。

$
A[i]=g[i]-\sum_{j=1}^{\min(i,si[v])}A[i-j]\cdot dp[v][j],
\qquad i=1,\dots,si[u]+upsi[u]-si[v]
$

上面的临时 $A$ 就差不多就是 $up$ 了，具体差了下面的，方便理解设立 $A$ 。

$
up[v][i]=A[i]+[\,i=1\,],
\qquad i=0,\dots,upsi[v]
$

其实看上面的还好，只是改了一下正负号。看不懂你可以画一下，把最上面的原 $dp$ 的每个项列出有哪些转移过来，然后化简一下就可以了。具体的可以看看这个。

$
g[3] = A[0]\cdot dp[v][3] + A[1]\cdot dp[v][2] + A[2]\cdot dp[v][1] + A[3]\cdot dp[v][0]
$

所以：

$
A[3] = g[3] - A[0]\cdot dp[v][3] - A[1]\cdot dp[v][2] - A[2]\cdot dp[v][1]
$

就是知道 $dp$ 和 $g$ 反向推导出 $A$ 。

然后按照下面的那个公式求出 $up$ 直接算出来就可以了。

值得注意的是我们使用了 $g$ 之类的局部背包。所以要当前节点的所有子节点遍历完了才能接着递归。

说句题外话，这个东西其实可以用多项式相乘看作转移就是一个逆向推导。有兴趣的可以自己重新看看。
## 满分代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const long long mod=1e9+7;
long long n,dp[3005][3005],base[3005],g[3005],upsi[3005],up[3005][3005],si[3005],ans[3005];
vector<long long> v[3005];
void dfs1(long long x,long long fa){//一样的
	if(v[x].size()==1&&x!=1)si[x]=1;
	else si[x]=0;
	for(long long i:v[x]){
		if(i==fa)continue;
		dfs1(i,x);
		si[x]+=si[i];
	}
	for(long long i=0;i<=si[x];i++)dp[x][i]=0;
	dp[x][0]=1;
	for(long long k:v[x]){
		if(k==fa)continue;
		for(long long i=si[x];i>=0;i--){
			for(long long j=1;j<=si[k];j++){
				if(i<j)break;
				dp[x][i]+=dp[k][j]*dp[x][i-j]%mod;
				dp[x][i]%=mod;
			}
		}
	}
	if(x!=1)dp[x][1]++;
	dp[x][1]%=mod;
}
void dfs2(long long x,long long fa){
	for(long long i=0;i<=si[x];i++){//求导第一步的回退
		base[i]=dp[x][i]-(x!=1&&i==1);//不是根，并且是状态1就减去
	}
	for(long long i=0;i<=si[x]+upsi[x];i++){
		g[i]=0;
		for(long long j=max(0ll,i-si[x]);j<=min(upsi[x],i);j++){//第一个范围保证i-j在base的上线里面，第二个是保证i-j>=0
			g[i]+=base[i-j]*up[x][j]%mod;//转移
			g[i]%=mod;
		}
		ans[i+1]+=g[i];//统计答案
		ans[i+1]%=mod;
	}
	for(long long k:v[x]){//枚举子节点
		if(k==fa)continue;
		up[k][0]=1;//初始化
		//这里没写A，太麻烦了，不如直接最后加一个上去
		for(long long i=1;i<=si[x]+upsi[x]-si[k];i++){//范围为子节点向上的数量
			up[k][i]=g[i];//继承
			for(long long j=1;j<=min(i,si[k]);j++){//防止越界
				up[k][i]-=up[k][i-j]*dp[k][j]%mod;//退背包
				up[k][i]=(up[k][i]%mod+mod)%mod;//减法要这样防止负数
			}
		}
		up[k][1]++;//加上一个贡献，也就是只选x其他都不要
		up[k][1]%=mod;
		upsi[k]=max(1ll,si[x]+upsi[x]-si[k]);//至少有up[k][1]，也就是至少有一个节点
	}
	for(long long k:v[x]){//最后递归防止重复使用
		if(k==fa)continue;
		dfs2(k,x);
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(long long i=1,a,b;i<n;i++){
		cin>>a>>b;
		v[a].push_back(b);
		v[b].push_back(a);
	}
	dfs1(1,0);//计算子树的背包
	up[1][0]=1;//关键初始化
	dfs2(1,0);//换根
	for(long long i=1;i<=n;i++){//输出
		cout<<ans[i]<<" ";
	}
	return 0;
}
```
## 复杂度分析
只有两次树形背包，每次其实就是 $O(n^2)$ 。并没用到题目的 $36$ 性质。
