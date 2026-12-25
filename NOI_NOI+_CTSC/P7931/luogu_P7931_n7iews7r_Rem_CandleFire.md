## 题目大意

[传送门](https://www.luogu.com.cn/problem/P7931)

---

## 分析

### 关于 LIS

知周所众，LIS 的定义为：**一个序列中最长的单调递增子序列**。

求 LIS 一般有 3 种方式，我个人选择贪心，~~因为懒，不想写太多代码~~。

贪心求 LIS 的中心思想：让靠前的数尽可能小，又因 LIS 单调递增，故采用二分提速。

code：
```cpp
for(int i=1;i<=n;++i)
{
	scanf("%d",&a[i]);
	int pos=lower_bound(low,low+len,a[i])-low;
	low[pos]=a[i];
	len=max(len,pos+1);
}
```

### 回到题目

首先根据题目要求求出原序列的 LIS 长度 $len$。

根据 LIS 的定义，我们可以知道**任何递减的子序列中的数不可能在同一个 LIS 中**。

又根据其要求满足 **$a_{i}$ 递增且 $i$ 递增**，于是想到把 $a_{i}$ 当作一个点 $(i,a_{i})$，这样一来，我们就可以在二维层面上考虑了。

接下来我们需要解决两个问题：

**1. 如何分层。**

**2. 如何求解 LIS。**

先来看**第一个问题**，我们注意到对于每一个点 $(i,a_{i})$，对这个点寻找左上方的另一个点 $(j,a_{j})$ 的过程（即 $j<i$，$a_{j}>a_{i}$）与我们在上述贪心过程中，用 $a_{i}$ 替换 $low_{pos}$ 的行为有异曲同工之妙。

于是，我们只需要在贪心中加入代码：

```cpp
g[pos].push_back(i); //a[pos]>a[i] 加入这一层
```

就可以达到分层的效果了。

接下来是**第二个问题**，我们先来脑补一下该如何操作：在每一层中从上往下找到一个最上方的符合条件的点，一层层枚举直到长度达到 $len$ 为止。

注意到这样的行为很像 DFS，于是使用 DFS 来解决。

在写代码的过程中有一些小优化和细节，已经注释了。

---

### code：

```cpp
#include<bits/stdc++.h>
#define reg register
using namespace std;
const int size=1e6+5;
int n,len,cnt,tim;
// n,LIS长度为len 分为cnt层 可选出tim个不交LIS 
int a[size],low[size],top[size],lis[size],vis[size];
// 输入排列a[i] 用于贪心求LIS,low[i] 
// top[i]:第i层当前备选的点为g[i][top[i]]
// lis[i]:dfs过程中存储LIS
// vis[i]:记录i在某个LIS中是第几个，用于找到一个LIS之后倒退回初始情况避免重复 
vector<int> g[size],ans[size];
// 存储分层（下标） 存储答案 
void dfs(int x,int sum,int last)
{
	if(sum==len) //找到LIS 
	{
		++tim;
		for(int i=1;i<=len;i++)
			ans[tim].push_back(lis[i]),vis[lis[i]]=i;
		return ;
	}
	if(1+sum<x)return ;
	// len-x+1+sum<len 即剩下的每一层都取数也无法使LIS长度达到len 
	for(reg int i=top[x];i<g[x].size();++i)
	{
		if(a[g[x][i]]>a[last]&&g[x][i]>last) //LIS需要满足：a[i]递增 i递增 
		{
			top[x]=i+1;  //下一次枚举第i层直接从top[i]开始，节省时间 
			lis[sum+1]=g[x][i]; //记录 
			dfs(x+1,sum+1,g[x][i]);
			if(vis[g[x][i]]!=1)return ; 
			//一直退回到第一层重新搜索，避免样例出现1 3 5 \n 1 6 7的情况 
		}
	}
	if(top[x]>=g[x].size())dfs(x+1,sum,last);//这一层不可选 
}
int main()
{
	scanf("%d",&n); len=0;
	for(reg int i=1;i<=n;++i)
	{
		scanf("%d",&a[i]);
		int pos=lower_bound(low,low+len,a[i])-low;
		low[pos]=a[i];
		len=max(len,pos+1);
		//贪心求原排列的LIS 
		vis[i]=1; //一开始默认为第一个 
		g[pos].push_back(i);//a[pos]>a[i] 加入这一层 
	}
	dfs(0,0,0);
	printf("%d %d\n",tim,len);
	for(reg int i=1;i<=tim;++i)
	{
		for(reg int j=0;j<len;++j)
			printf("%d ",ans[i][j]);
		puts(""); 
	}
	return 0;//好习惯--完结撒花 
}
```
