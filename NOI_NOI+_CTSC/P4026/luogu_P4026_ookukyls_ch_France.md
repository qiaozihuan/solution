[点击此处食用更佳。](https://www.luogu.com.cn/article/ookukyls)

## 思路：

题目要求计算三人之间还清债务所需的最少钞票交换张数。

首先，我们可以通过计算“净债务”将复杂的三角债转化为每个人需要净支出（或净收入）的金额。

我们假设 $a,b,c$ 代表 A 欠 B、B 欠 C、C 欠 A 的金额。

- A 的净支出为 $a-c$。
- B 的净支出为 $b-a$。
- C 的净支出为 $c-b$。

由此可以计算出每个人在还清债务后，手中钞票的“目标总价值”：
$$ vval_i=tot_i-b_i$$
其中 $b_i$ 代表净支出。

如果任何一人的 $vval_i < 0$，则说明三人手中的总钞票价值不足以还债，这就是 ```impossible``` 的情况。

我们发现钞票可以流通，我们假设我们站在“上帝视角”（~什么神秘比喻~）。我们考虑 **债务还清时，每个人手里最终拿着那些钞票。**

对于每一种面值的钞票，我们假设一共有 $S$ 张，我们需要决定在这 $S$ 张钞票中分给 A 多少张，分给 B 多少张。我们假设分给 A 的张数为 $x$，分给 B 的张数为 $y$。剩下的分给 C，而分给 C 的张数很容易知道是 $S-x-y$。

只要最终分配后，A、B、C 手中的总价值分别等于他们的 $vval$ 值即可还清债务。

那么，我们如何求“最少交换张数”呢？

对于某一种面值的钞票，如果 A 初始有 $cnt_A$ 张，最终分得 $x$ 张。

- 若 $x < cnt_A$，说明 A 给出了 $x$ 张
- 若 $x \le cnt_A$，说明 A 接收到了钞票，不需要主动给出。

因此，在 A 这种面值下给出的张数为 $\max(0,cnt_A-x)$。

B、C 的状态同理。

将 A、B、C 三人“给出”的张数相加，就是该面值钞票产生的交换次数。将所有面值的交换次数累加，即为全局最少交换次数。

我们考虑 DP。

设 $dp_{i,j}$ 代表前 $k$ 中面值时，A 的总值为 $i$，B 的总值为 $j$ 时的最少交换张数。

我们初始化：让 $dp_{0,0}=0$，其他值均赋值为正无穷。

对于第 $k$ 中面值：

我们设 $V$ 代表面值，$S$ 代表张数。

枚举 A 分得 $x$ 张，B 分得 $y$ 张。我们定义 $ii=i+x \times V$ 和 $jj=j+y \times V$。

我们便可以写出状态转移方程：
$$ dp_{now,ii,jj}=\min(dp_{now,ii,jj},dp_{now \oplus 1,i,j}+\max(0,cnt_A-x)+\max(0,cnt_B-y)+\max(0,cnt_C-(A-x-y)))$$
接下来我将解释一下这个式子可能让人不理解的地方，很多 dalao 可以自行跳过：

我们这里的 DP 式子是 $dp_{now,i,j}$，其中第一维的值在 $0$ 和 $1$ 之间，代表滚动数组的优化，两个数组交替进行，$now$ 代表当前的 DP 数组，$now \oplus 1$ 代表上一个状态的 DP 数组。其中，$\oplus$ 代表异或运算，在 c++ 中的符号是 ```^```。为什么我们可以用这个呢？我们发现 $now$ 的值在 $0$ 和 $1$ 之间，$0 \oplus 1=1$，$1 \oplus 1=0$。我们便可以在两个答案的数组之中来回切换达到滚动数组优化的目的，如果不会异或运算，那么大家可以去学习一下，还是很重要的。

## Code:
```cpp
#include<bits/stdc++.h>
#define int long long
#define I_love_ch ios::sync_with_stdio(0)
#define China cin.tie(0)
#define France cout.tie(0)
#define ch_France return 0
#define Nyacode main
using namespace std;
const int val[6]={100,50,20,10,5,1};
int cnt[3][6],tot[3],vval[3],dp[2][1010][1010],a[3],b[3];
signed Nyacode(){
	I_love_ch;
	China;
	France;
	cin>>a[0]>>a[1]>>a[2];
	b[0]=a[0]-a[2];
	b[1]=a[1]-a[0];
	b[2]=a[2]-a[1];
	for(int i=0;i<3;i++){
		for(int j=0;j<6;j++){
			cin>>cnt[i][j];
			tot[i]+=cnt[i][j]*val[j];
		}
	}
	for(int i=0;i<3;i++){
		vval[i]=tot[i]-b[i];
		if(vval[i]<0){
			cout<<"impossible\n";
			ch_France;
		}
	}
	for(int i=0;i<1000;i++){
		for(int j=0;j<1000;j++){
			dp[0][i][j]=1e9;
		}
	}
	dp[0][0][0]=0;
	int now=0;
	for(int k=0;k<6;k++){
		now^=1;
		for(int i=0;i<1000;i++){
			for(int j=0;j<1000;j++){
				dp[now][i][j]=1e9;
			}
		}
		int sum=0;
		for(int i=0;i<3;i++){
			sum+=cnt[i][k];
		}
		for(int i=0;i<=vval[0];i++){
			for(int j=0;j<=vval[1];j++){
				if(dp[now^1][i][j]==1e9) continue;
				for(int x=0;x<=sum;x++){
					int ii=i+x*val[k];
					if(ii>vval[0]) break;
					for(int y=0;y<=sum-x;y++){
						int jj=j+y*val[k];
						if(jj>vval[1]) break;
						int kk=sum-x-y;
						int v=max(0ll,cnt[0][k]-x)+max(0ll,cnt[1][k]-y)+max(0ll,cnt[2][k]-kk);
						dp[now][ii][jj]=min(dp[now][ii][jj],dp[now^1][i][j]+v);
					}
				}
			}
		}
	}
	if(dp[now][vval[0]][vval[1]]==1e9) cout<<"impossible\n";
	else cout<<dp[now][vval[0]][vval[1]]<<"\n";
	ch_France;
}
```
