介绍一个感觉上非常优美的做法。以下的除法默认是下取整。

先上图：

![](https://cdn.luogu.com.cn/upload/image_hosting/jr471oca.png)

把表打到二三十的时候，两位数和个位数的差异让人看得非常舒服，可以比较轻松地找到规律。

首先，我们将区间 $[l2,r2]$ 分成两个前缀来做。在此之前，判掉 $l2 > \frac t 2$ 以及 $r2 > \frac t 2$ 的情况。对于后者，把 $r2$ 缩到 $\frac t 2$，多出的部分与目标区间求交即可。

正题开始。考虑上图，我们要算绿线这个前缀。既在绿线又在红线上的数走到了其第一次进入循环的位置，定在那里不动了。这是一个等差数列，与目标区间求交计入答案。剩下的数，通过循环移位，走到了蓝线的位置。因此继续递归即可。

那么，设定函数：$F(t,x)$ 表示 $t$ 时刻，计算 $0,1,\dots,x$ 位置与 $[l1,r1]$ 的交。那么我们需要知道这么一些东西：

$s$：表示这个前缀的第一个到不了下一层递归的数，即在当前被计算。在上图绿线的例子里，$s=11$。观察上图可知，$s=\frac t 3+1$。

$len$：表示这个前缀有多少个到不了下一层递归的数。观察上图可知，所有在当层被计算的数形如一个以 $s$ 为首项，$len$ 为项数，公差为 $1$ 的等差数列。上图绿线的例子，由于 $11$ 到 $15$ 都在这一层会被计算，所以 $len=15-11+1=5$。

$T$：表示当前的 $t$ 计算完之后到底应该跳到 $t$ 为多少的时刻。上图的例子，$T$ 就是蓝线所在的层数，即 $20$。容易发现 $T$ 与前缀的长度 $x$ 无关，只与 $t$ 有关。

接下来以 $t \bmod 3$ 讨论 $len$ 和 $T$ 的值。对照上图，非常的容易，不再赘述。注意特判掉 $t=0$ 的情况。

将讨论的公式综合起来，我们就得到了一个简短的递归方程。在代码里面。时间复杂度 $\operatorname{O}(T \log t)$。

讲话是便宜，展示我代码。

```cpp
#include<iostream>
#define endl "\n"
#define int long long
using namespace std;
int l1,r1;
int F(int l,int r){
	return max(min(r,r1)-max(l,l1)+1,0ll);
}
int query(int t,int x){
	if(x<0 || t<0)return 0;
	if(t==0)return F(0,0);
	int len=(x+t%3+1)/3,s=t/3+1;
	return F(s,s+len-1)+query(t/3*2+t%3-1,x-len);
}
void solve(){
	int l2,r2,t;
	cin>>l1>>r1>>l2>>r2>>t;
	if(l2>t/2){cout<<F(l2,r2)<<endl;return;}
	int tag=(r2>t/2?F(t/2+1,r2):0);r2=min(r2,t/2);
	cout<<tag+query(t,r2)-query(t,l2-1)<<endl;
}
signed main(){
	cin.tie(0);cout.tie(0);
	ios::sync_with_stdio(false);
	int T;
	cin>>T;
	while(T--)solve(); 
}
```
