# 题解：P14106 [ZJCPC 2017] Yet Another Game of Stones

## 一、题目大意

有 $n$ 堆石子，第 $i$ 堆中有 $a_i$ 个石子，并且有一个特殊约束 $b_i$。

对于 $\texttt{Bob}$，他每次可以在某一堆中取任意正整数个。

对于 $\texttt{Alice}$，她每次取的石子数受到 $b_i$ 的约束，具体的：

1、若 $b_i=0$，取任意正整数个。

2、若 $b_i=1$，取任意奇数个。

3、若 $b_i=2$，取任意偶数个。

输出最后必赢的人。

## 二、正解部分

**思路：**

对于每堆石子，有以下几种情况：

1、当 $a$ 为奇数，$b_i=2$ 时，无论 $\texttt{Alice}$ 则么操作，最终还是会剩一个，所以 $\texttt{Alice}$ 必输。

2、当 $a_i$ 为偶数，$b_i=2$ 时，如果 $\texttt{Alice}$ 没有一次性取完，$\texttt{Bob}$ 可以取到只剩下一个，变成情况一。

3、当 $a_i$ 是奇数且大于一，$b_i=1$ 时。如果 $\texttt{Alice}$ 没有一次取完，$\texttt{Bob}$ 可以取到剩下 $2$ 个，使得 $\texttt{Alice}$ 输。

4、当 $a_i$ 是偶数，$b_i=2$ 时。如果 $\texttt{Alice}$ 没有一取到只剩下 $1$ 个，$\texttt{Bob}$ 可以取得剩下 $2$ 个，使得 $\texttt{Alice}$ 输。

5、如果不是情况二、三、四，这道题就变成了 $\texttt{Nim}$ 游戏。

**注意：** 如果情况二、三、四的总和大于 $1$ 次，那么 $\texttt{Alice}$ 必输。

**解决 $\texttt{Nim}$ 游戏：**

设（先手）必胜态为 $W$ 态，（先手）必败态为 $L$ 态。接着通过以下三个性质绘制出博弈图。

1、没有后继状态的状态是必败状态 $L$。

2、一个状态是必胜状态 $W$ 当且仅当存在至少一个它的后继状态为必败状态 $L$。

3、一个状态是必败状态 $L$ 当且仅当它的所有后继状态均为必胜状态 $W$。

然后求出某一局面是否是先手必胜。

考虑优化，我们可以发现 $\texttt{Nim}$ 游戏的状态是否先手必胜，只与当前局面的石子数目的 **$\texttt{Nim}$ 和（异或运算）** 有关。由此，我们就可以在 $O(n)$ 时间内判断 $\texttt{Nim}$ 游戏的一个状态是否为先手必胜状态。

**代码如下:**
```cpp
#include<bits/stdc++.h>
using namespace std;
#define MAXN 100010
int n,a[MAXN],b[MAXN],t,cntx,cnty,ans;
int main(){
	scanf("%d",&t);
	while(t--){
		scanf("%d",&n);
		for(int i=1;i<=n;i++) scanf("%d",&a[i]);
		for(int i=1;i<=n;i++) scanf("%d",&b[i]);
		cntx=cnty=0;
		for(int i=1;i<=n;i++){
			if(a[i]%2!=0 && b[i]==2) cntx++;//情况二
			if((a[i]>1 && b[i]==1) || (a[i]%2==0 && b[i]==2)) {
				cnty++;
				if(a[i]%2==0 && b[i]==1) a[i]=1;//情况三
				else a[i]=0;//情况四
			}
		}
		if(cntx!=0 || cnty>=2) printf("Bob\n");
		else{
			ans=0;
			for(int i=1;i<=n;i++) ans=ans^a[i];
			if((cnty==0 && ans!=0) || (cnty!=0 && ans==0)) printf("Alice\n");
			else printf("Bob\n"); 
		}//情况五
	}
	return 0;
} 
```
