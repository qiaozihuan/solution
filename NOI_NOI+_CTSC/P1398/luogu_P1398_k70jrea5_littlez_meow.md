看似是动态规划，实际上是细节多的大模拟。

自己写的怎么调调不出来，对着 [SimonGreenall 的题解](https://www.luogu.com.cn/blog/user25264/solution-p1398)才调出来。

## step 1：状态

首先是最优解问题，又发现后面的行填法不会影响前面，满足无后效性，容易想到动态规划。

再看数据范围的 $m>n$ 而且都不到 $1000$，大概可以判断是一个三维 DP，$m$ 那维可以滚动数组优化掉。

观察三个字母可以发现，组成每个字母的矩形都可以切成宽度为 $1$ 的矩形。如果从左到右扫一遍每列来状态转移，只有 $11$ 种情况，分别为：`N` 的左侧矩形、中间下降的几个矩形、右侧矩形，`N`、`O` 之间空白，`O` 的左侧矩形、中间上下两个矩形、右侧矩形，`O`、`I` 之间空白，`I` 的左侧上下两个矩形矩形、中间矩形、右侧上下两个矩形。

于是，设 $dp(c,l,r,p)$ 表示写到第 $c$ 列、上下边界为 $l,r$、处于情况 $p$ 的最大幸运度，其中 $1\le c\le m,1\le l\le r\le n,0\le p\le 10$。在不同情况，上下边界的定义会有所不同，具体情况具体分析。

以下为了方便，记 $luck(i,j)$ 为 $(i,j)$ 处的幸运值，$s(l,r)=\sum\limits_{i=l}^r{luck(c,i)}$。

$s$ 可以用前缀和实现。

## step 2：转移
下面我们分别讨论每种情况的转移。

### part 0：N 左侧
此时有两种情况，一种是从该列开始写，一种是从上一列再添上一个矩形，带来的收益都是 $s(l,r)$。因此有
$$dp(c,l,r,0)=\max\{dp(c-1,l,r,0),0\}+s(l,r)$$

### part 1：N 中间
这是最难转移的部分。其收益是 $s(l,r)$，分从 part 0 写过来和接着写一列两类。因此

$$dp(c,l,r,1)=\max\{\max\limits_{l'<l}\{dp(c-1,l',r,0)\},\max\limits_{l\le l'\le r\le r'}\{dp(c-1,l',r',1\}\}+s(l,r)$$

然后你会发现，里面的两个 $\max$ 可以利用类似前缀和的方式在该列开始时预处理，注意是否加等于即可。

### part 2：N 右侧
同样可以从上一部分接着和从这一部分继续，有

$$dp(c,l,r,2)=\max\{\max\limits_{r'<r}\{dp(c-1,l,r',1)\},dp(c-1,l,r,2)\}+s(l,r)$$

继续前缀和预处理即可。

### part 3：N、O 空白
既然是空白，后面的取值就不依赖于前面的 $l,r$ 值，而是前几行所有的最大值，$l,r$ 在这里就没有意义了。不如直接把所有值存到一个地方，所以有

$$dp(c,0,0,3)=\max\{\max\limits_{l,r}\{dp(c-1,l,r,2)\},dp(c-1,0,0,3)\}$$

### part 4：O 左侧
请注意，题面中说 `O` 的左侧和右侧为宽度为 $1$ 的矩形。也就是说，该部分只能通过 part 3 加一列转移过来，而不能给本身继续添一列，否则宽度就会达到 $2$ 及以上。所以

$$dp(c,l,r,4)=dp(c-1,0,0,3)+s(l,r)$$

以及题目中说长 $W\ge 3$，故 $r\ge l+2$，下面所有 `O` 的部分也都满足 $r\ge l+2$。

### part 5：O 中间
这里 $l,r$ 的定义就稍微有些变化，不表示一个从 $(c,l)$ 到 $(c,r)$ 的大矩形，而是在这两个位置上有两个长、宽均为 $1$ 的小矩形。所以其贡献为 $luck(c,l)+luck(c,r)$，可以从上部分或本部分转移，有

$$dp(c,l,r,5)=\max\{dp(c-1,l,r,4),dp(c-1,l,r,5)\}+luck(c,l)+luck(c,r)$$

### part 6：O 右侧
和 part 4 一样，由于只有一列，只能从上一部分转移，有

$$dp(c,l,r,6)=dp(c-1,l,r,5)+s(l,r)$$

### part 7：O、I 空白
和 part 3 同理，有

$$dp(c,0,0,7)=\max\{\max\limits_{l,r}\{dp(c-1,l,r,6)\},dp(c-1,0,0,7)\}$$

### part 8：I 左侧
这里 $l,r$ 的定义和 part 5 是一样的，贡献为 $luck(c,l)+luck(c,r)$，所以

$$dp(c,l,r,8)=\max\{dp(c-1,0,0,7),dp(c-1,l,r,8)\}+luck(c,l)+luck(c,r)$$

和 `O` 一样，`I` 部分也满足 $r\ge l+2$。

### part 9：I 中间
$l,r$ 定义回归从 $(c,l)$ 到 $(c,r)$ 的大矩形，即贡献为 $s(l,r)$，有

$$dp(c,l,r,9)=\max\{dp(c-1,l,r,8),dp(c-1,l,r,9\}+s(l,r)$$

### part 10：I 右侧
同 part 8，有

$$dp(c,l,r,10)=\max\{dp(c-1,l,r,9),dp(c-1,l,r,10)\}+luck(c,l)+luck(c,r)$$

## step 3：其他内容
首先是答案。字肯定要写完，又不一定要写到最后一行，所以答案为

$$\max\limits_{c,l,r}\{dp(c,l,r,10)\}$$

其次是内存问题。如果按上面状态开，内存需要 470MB 甚至更多，再加上其他开支肯定吃不消。解决也简单，发现每一列之和上一列有关，可以只存两列用滚动数组。但是，还记得 0/1 背包里的滚动数组吗？通过倒序转移，甚至两列都不用记录。此题也是一样，由于每一部分只会用到先前部分的值，如果我们倒序转移，先从 part 10 开始转移到 part 0，就不会影响答案。

最后是注意一些细节，比如初始值要赋一个绝对值比较大的负数，快读记得写负数的处理，边界值加一减一带不带等号，即可通过此题。

### step 4：附上代码
再次感谢 [SimonGreenall 的题解](https://www.luogu.com.cn/blog/user25264/solution-p1398)，不然我的代码也调不出来。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define F(i,a,b) for(int i(a),i##iend(b);i<=i##iend;++i)
#define R(i,a,b) for(int i(a),i##iend(b);i>=i##iend;--i)
#define _ 0
using namespace std;
const int INF=0x3f3f3f3f;
short n,m,luck[501][151];
int dp[151][151][11],ans=-INF;
inline short input(){
	short x;char ch;bool y(1);
	for(ch=getchar();!isdigit(ch);ch=getchar()) if(ch=='-') y=0;
	for(x=0;isdigit(ch);ch=getchar()) x=x*10+(ch^48);
	return y?x:-x;
}
int main(){
	n=input(),m=input();
	F(i,1,n) F(j,1,m) luck[j][n-i+1]=input();
	memset(dp,-0x3f,sizeof(dp));
	F(i,1,m){
		//前缀和 
		int sum[151]={},maxdp1[151][151],maxdp2[152][152],maxdp;
		memset(maxdp1,-0x3f,sizeof(maxdp1));
		memset(maxdp2,-0x3f,sizeof(maxdp2));
		F(j,1,n) sum[j]=sum[j-1]+luck[i][j];
		//part 10:I右及答案统计 
		F(l,1,n) F(r,l+2,n){
			dp[l][r][10]=max(dp[l][r][10],dp[l][r][9])+luck[i][l]+luck[i][r];
			ans=max(ans,dp[l][r][10]);
		}
		//part 9:I中 
		F(l,1,n) F(r,l+2,n) dp[l][r][9]=max(dp[l][r][9],dp[l][r][8])+sum[r]-sum[l-1];
		//part 8:I左
		F(l,1,n) F(r,l+2,n) dp[l][r][8]=max(dp[l][r][8],dp[0][0][7])+luck[i][l]+luck[i][r];
		//part 7:O,I空白
		F(l,1,n) F(r,l,n) dp[0][0][7]=max(dp[0][0][7],dp[l][r][6]);
		//part 6:O右 
		F(l,1,n) F(r,l+2,n) dp[l][r][6]=dp[l][r][5]+sum[r]-sum[l-1];
		//part 5:O中 
		F(l,1,n) F(r,l+2,n) dp[l][r][5]=max(dp[l][r][5],dp[l][r][4])+luck[i][l]+luck[i][r];
		//part 4:O左 
		F(l,1,n) F(r,l+2,n) dp[l][r][4]=dp[0][0][3]+sum[r]-sum[l-1];
		//part 3:N,O空白 
		F(l,1,n) F(r,l,n) dp[0][0][3]=max(dp[0][0][3],dp[l][r][2]);
		//part 2:N右 
		F(l,1,n){    
			maxdp=-INF;    
			F(r,l+1,n) maxdp=max(maxdp,dp[l][r-1][1]),dp[l][r][2]=max(dp[l][r][2],maxdp)+sum[r]-sum[l-1];    
		}
		//part 1:N中 
		F(r,1,n) F(l,1,n) maxdp1[l][r]=max(dp[l][r][0],maxdp1[l-1][r]);
		F(l,1,n) R(r,n,1) maxdp2[l][r]=max(dp[l][r][1],maxdp2[l][r+1]); 
		F(r,1,n){    
			maxdp=maxdp2[r+1][r];    
			R(l,r,1) maxdp=max(maxdp,maxdp2[l][r]),dp[l][r][1]=max(maxdp1[l-1][r],maxdp)+sum[r]-sum[l-1];    
		}
		//part 0:N左 
		F(l,1,n) F(r,l,n) dp[l][r][0]=max(dp[l][r][0],0)+sum[r]-sum[l-1];
	}
	cout<<ans;
	return ~~(0^_^0);//每日卖萌（1/1）
}
```
完结撒花 qwq
