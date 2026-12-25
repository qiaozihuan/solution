## 前言
个人认为讲解比大多数题解细致一些，更适合蒟蒻~~体质~~阅读。参考了[这篇](https://www.luogu.com.cn/article/kb4ul2os)和[这篇](https://www.luogu.com.cn/article/09dpzghp)，在此一并致谢。
## [原题链接](https://www.luogu.com.cn/problem/P6116)
## 题意简介
给定一个长为 $N$，由 `R`、`Y`、`G` 组成的字符串，一次操作可以交换两个相邻的字符，求解使字符串中每个字符都与异种字符相邻所需的最小操作次数，若无解，输出 `-1`。
## 做法
### 一些部分分
【暂略】
### 正解
看着是个区间或线性 DP。胡一个非常典的状态： $dp_{i,j,k,p}$ 表示考虑到第 $i$ 个位置，选了 $j$ 个 `R`， $k$ 个 `Y`（自然，`G` 选了 $l=i-j-k$ 个），第 $i$ 位为 $p$ 所需的最小操作数。转移方程……等会再说。  
来想想这道题的性质？观察可得：  
1. 当且仅当某种字符个数大于 $\frac{N}{2}$ 时题目无解。  
   充分性显然；必要性在于，指定任意两个字符换位而不影响到其它字符是可以做到的，因此只要某字符个数不大于 $\frac{N}{2}$ 就必然能把它打散。
3. 交换相同的字符没有意义。
4. 由性质2，最优解（若存在）里**同种字符中各字符相对位置不变**，因为这不必要，可以被免去。

不过这些性质有什么作用呢？**性质 3**——本题的关键——**直接赋予了我们用线性 DP 做这道题的正确性与转移的确定性！**  
怎么理解？因为各字符相对位置不变，所以以线性DP的视角，每次加入一个字符时，我们既然知道这是第几个此类字符，于是我们也知道了它在原序列中的位置，代价的计算就可以 $O(1)$ 完成！  
具体来说，以 $dp_{i,j,k,0}$ 的转移为例，它的代价就是 $\min(dp_{i-1,j-1,k,1},dp_{i-1,j-1,k,2})+d$。其中，$d=pos_{j,0}+\max(k-sum_{pos_{j,0},1},0)+\max(l-sum_{pos_{j,0},2},0)-i$ ，即第 $j$ 个 `R` 原来所处的位置加上它被换到前面的 `Y` 和 `G` 挤到后面去的一段距离减去当前坐标所得。  
余下的就是实现细节了，我们预处理各字符数量及每种字符的第 $x$ 个出现在哪里，初始化 $i=1$ 的 dp 值而其余设为正无穷；留意 $l$ 可能出现的非法值（因为它是被减出来的）……当然，还能拿滚动数组把 $i$ 这一维滚掉。
## 代码
```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
using namespace std;
const int MAXN=4e2+5,INF=0x3f3f3f3f;
int N,A[MAXN],sum[MAXN][3],pos[MAXN][3],dp[2][MAXN][MAXN][3],ans=INF;
char ch;
int main(){
	scanf("%d",&N);
	for(int i = 1;i <= N;i++){
		scanf(" %c",&ch);
		for(int j = 0;j < 3;j++)sum[i][j]=sum[i-1][j];
		if(ch=='R')A[i]=0;
		if(ch=='Y')A[i]=1;
		if(ch=='G')A[i]=2;
		sum[i][A[i]]++;pos[sum[i][A[i]]][A[i]]=i;
	}
	memset(dp,0x3f,sizeof(dp));
	dp[1][1][0][0]=pos[1][0]-1;
	dp[1][0][1][1]=pos[1][1]-1;
	dp[1][0][0][2]=pos[1][2]-1;
	for(int i = 2;i <= N;i++){
		int ri=i&1;
		for(int j = 0;j <= sum[N][0];j++){
			for(int k = 0;k <= sum[N][1];k++){
				int l=i-j-k;
				if(l>sum[N][2])continue;
				if(j){
					int d=pos[j][0]+max(k-sum[pos[j][0]][1],0)+max(l-sum[pos[j][0]][2],0)-i;
					dp[ri][j][k][0]=min(dp[ri^1][j-1][k][1],dp[ri^1][j-1][k][2])+d;
				}
				if(k){
					int d=pos[k][1]+max(j-sum[pos[k][1]][0],0)+max(l-sum[pos[k][1]][2],0)-i;
					dp[ri][j][k][1]=min(dp[ri^1][j][k-1][0],dp[ri^1][j][k-1][2])+d;
				}
				if(l>0){
					int d=pos[l][2]+max(j-sum[pos[l][2]][0],0)+max(k-sum[pos[l][2]][1],0)-i;
					dp[ri][j][k][2]=min(dp[ri^1][j][k][0],dp[ri^1][j][k][1])+d;
				}
			}
		}
		memset(dp[ri^1],0x3f,sizeof(dp[ri^1]));
	}
	for(int i = 0;i < 3;i++)ans=min(ans,dp[N&1][sum[N][0]][sum[N][1]][i]);
	if(ans==INF)ans=-1;
	printf("%d",ans);
	return 0;
}
```
## 复盘
### 长话
笔者考场上并没有出正解，而是将这道题当成了类似[括号序列](https://www.luogu.com.cn/problem/P7914)那样涉及合并的区间 DP 去想了，胡了一个这样的状态：  
> $dp_{i,j,k,l}$ 表示考虑 $[i,j]$ 区间，第 $i$ 位填 $k$、第 $j$ 位填 $l$ 需要的交换次数

然而，如果发现了这题上述的性质，就会发现线性 DP 就够了，没必要区间；否则，这题做不出来。（至少我暂时想不到别的方法）~~WHAT CAN I SAY?~~  
进一步思考这道题的本质。这道题实际上给定了 3 个字符集，并要求重新排序满足要求，因为集内字符相对顺序不换位是最优解（若存在）的充要条件，因此对于一个状态来说，转移只和给定已有的各字符数量有关系，因此可以线性 DP 。
### 短说
**几类字符要重排，集内顺序不变改；转移选择元素定，不用区间用线性。**
