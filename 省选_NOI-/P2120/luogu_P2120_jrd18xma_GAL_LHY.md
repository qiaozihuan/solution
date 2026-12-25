### 形象化题意

有一个数轴，数轴上有 $n$ 个点，到第一个点的距离为 $x_i$，（$x_1=0$），有两个点权分别为 $w_i$ 和 $c_i$（数据保证 $x_i$ 递增）。每个点 $i$ 有两个选择：一、留在原地，花费 $c_i$ 的代价；二、向数轴正方向移动至一个留在原地的点 $j$，花费 $w_i \times (x_j-x_i)$ 的代价。要求所以选择中代价的最小值。

## 算法一：纯暴力 dp

我们设 $dp_i$ 表示前 $i$ 个点所以选择中代价的最小值，通过枚举前一个选择留在原地的点 $j$，容易得出状态转移方程为：$dp_i=\min_{j<i}(dp_j+\sum_{j<k<i}(x_i-x_k)\times w_k+c_i)$。时间复杂度为 $O(n^3)$，不足以通过此题 ~~（分数太低，本蒟蒻不想写）~~。

## 算法二：前缀和优化 dp

化简状态转移方程得：

$$\begin{aligned} dp_{i}&=\min_{j<i}(dp_j+\sum_{j<k<i}(x_i-x_k)\times w_k+c_i)\\&= \min_{j<i}(dp_j+x_i\sum_{j<k<i}w_k-\sum_{j<k<i}x_k\times w_k+c_i) \end{aligned}$$

。发现累加的数只与 $k$ 有关，所以我们设 $sumw_i=\sum_{i=1}^n w_i$，$sumv_i=\sum_{i=1}^n w_i\times x_i$，易得 $sumw_i=sumw_{i-1}+w_i$，$sumv_i=sumv_{i-1} + w_i\times x_i$。
变形状态转移方程为：

$$dp_i=\min_{j<i}(dp_j+x_i\times sumw_{i-1}-x_i\times sumw_{j}-sumv_{i-1}+sumv_j+c_i)$$

。时间复杂度变为 $O(n^2)$，仍不足以通过此题。

## 算法三：前缀和优化 + 斜率优化 dp

我们设 $j_0$ 为使 $dp_i$ 最小的 $j$，变形整理状态转移方程得：$dp_i=dp_{j_0}+x_i\times sumw_{i-1}-x_i\times sumw_{j_0}-sumv_{i-1}+sumv_{j_0}+c_i$。将 $j_0$ 看作未知数，$i$ 看作常数（因为 $i$ 是在外层循环的变量），将仅含未知数项移至等号左侧，其余项移至等号右侧，得：

$$dp_{j_0}+sumv_{j_0}=x_i\times sumw_{j_0}+(dp_i-x_i\times sumw_{i-1}+sumv_{i-1}+c_i)$$ 

对比一次函数：$y=k\times x+b$。令 $y=dp_{j_0}+sumv_{j_0}$、$k=x_i$、$x=sumw_{j_0}$、$b=dp_i-x_i\times sumw_{i-1}+sumv_{i-1}+c_i$。因为原题保证 $x_i$ 单调递增，所以当 $i$ 增大时，斜率 $k$ 也随着增大，则若截距 $b$ 最小时，$dp_i$ 最小。剩下的套上模板即可，可以参考一下[我的模板](https://www.luogu.com.cn/article/g7xwn5sq)。由于优化后可以做到 $O(1)$ 转移，所以枚举 $i$ 不断转移，入队新的一次函数即可。时间复杂度 $O(n)$，足以通过本题。（我的代码中有 tips，你们被 hack 了有很大的原因就是因为这些 tips 没处理好 ~~，本蒟蒻也调了 1h~~）

```cpp
#include <bits/stdc++.h>
#define ll __int128
#define U unsigned
#define ss size()
using namespace std;
void read(ll &x) {
	x=0;
	char y=getchar();
	bool flag=0;
	while(y<'0' || y>'9') {
		if(y=='-')flag=1;
		y=getchar();
	}
	while((y>='0' && y<='9')) {
		x=(x<<1)+(x<<3)+(y-'0');
		y=getchar();
	}
	if(flag)x=-x;
}
void write(ll x) {
	if(x<0) {
		putchar('-');
		x=-x;
	}
	if(x<10)putchar(x+'0');
	else {
		write(x/10);
		putchar(x%10+'0');
	}
}//快读快写
struct node{
    ll x,y,i;
}ttt;
deque<node>q;
ll j,n,id[1000005],w,sumw[1000005],sumv[1000005],c[1000005],dp[1000005],X,Y;
int main() {
    read(n);
    for(ll i=1;i<=n;i++){
        read(id[i]);
        read(sumw[i]);
        read(c[i]);
        dp[i]=10000000000;//赋初始值
        sumv[i]=sumw[i]*id[i]+sumv[i-1];
        sumw[i]+=sumw[i-1];//计算前缀和
    }
    for(ll i=1;i<=n;i++){
        j=i-1;
        X=sumw[j];
        Y=dp[j]+sumv[j];
        ttt={X,Y,j};
        while(q.ss>=2 && (ttt.y-q[q.ss-1].y)*(q[q.ss-1].x-q[q.ss-2].x)<=(q[q.ss-1].y-q[q.ss-2].y)*(ttt.x-q[q.ss-1].x))q.pop_back();
		q.push_back(ttt);//添加节点
        while(q.ss>=2 && q[1].y-q[0].y<=id[i]*(q[1].x-q[0].x))q.pop_front();
        // tips1:以上若使用传统求斜率的函数会导致
		// 		 精度爆炸，提高移项即可。此题不需
		// 		 要变号，大家做题时要留个心眼！！
        j=q[0].i;
        if(sumw[i]==sumw[j])if(dp[j]+id[i]*(sumw[i-1]-sumw[j])-(sumv[i-1]-sumv[j])+c[i]>dp[j]){
            dp[i]=dp[j];
            continue;
        }
		// tips2:以上特判用于计算一段点权w全零时
		// 	     的代价，此时不需要建仓库。若你的
		// 		 代码被hack了，可以看看我代码下
		// 		 面的hack数据链接
        dp[i]=dp[j]+id[i]*(sumw[i-1]-sumw[j])-(sumv[i-1]-sumv[j])+c[i];//O(1)转移
    }
    write(dp[n]);
	return 0;
}
```

#### 附件

[hack 数据](https://www.luogu.com.cn/discuss/947213)、[我的斜率优化模板](https://www.luogu.com.cn/article/g7xwn5sq)

完结撒花！~~敲了 3300+ 字符，花了 2h+，真累死我了。~~
