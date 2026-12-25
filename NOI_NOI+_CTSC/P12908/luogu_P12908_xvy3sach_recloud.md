有点鬼了，感觉学懂的人 belike:

oi 界失去了一个无关紧要的人，而 Ai 界迎来了王。

[同题 Link（CF1510I Is It Rated?）](https://www.luogu.com.cn/problem/CF1510I)

## 题意：

你参加一次全是选择题的考试，在猜一道选择题前，你可以获得其他人的答案，在猜完一道选择题后，你可以知道这道题的正确答案。

你不知道任何一道题的答案，你的目标是猜错的次数不超过 $1.3\cdot b+100$，其中 $b$ 表示其他人中错的最少的人的选错次数。

## 做法：

首先把两个贪心砍掉。

1. 从众\
   每次选择选的人最多的选项，卡这个很简单。
2. 找大哥\
   跟着作对最多的人选，但万一这个人只作对后一半，你也要错很多。

然后就是神秘东西了，对于所有人定义一个可信度，初始都是 1，然后每次分别对选两个选项的人可行度求和。

如果我们选 **0** 的人的可信度和为 $x$，选 **1** 的人的可信度和为 $y$，那么我们就以 $\frac{x}{x+y}$ 的概率选择 **0**。

然后得到答案后给每个选错的人乘上一个不可信度 $\beta$，这个 $\beta$ 要满足在 $(0,1)$ 之间，接着向下，这道题就做完了。

我这道题 $\beta=0.8$。

## 补充：

我们看看官方解法：![](https://cdn.luogu.com.cn/upload/image_hosting/p732hzgt.png)

有兴趣可以自己去翻译一下，这里主要是解释正确性。

这个方法是基于[随机加权算法（RWMA）](https://baike.baidu.com/item/%E9%9A%8F%E6%9C%BA%E5%8A%A0%E6%9D%83%E7%AE%97%E6%B3%95/22717660)的，百度上不给证明，我翻译理解一下维基上的证明。

设 $W_t$ 表示第 $t$ 轮中所有专家的总权重。

再设 $F_t$ 表示在第 $t$ 轮中预测错误答案的人所占的权值比例。

设一共有 $N$ 轮。

根据我们的定义，$F_t$ 是在第 $t$ 轮犯错的概率，设 $M$ 表示总犯错次数，那么期望 $E[M]=\sum_{i=1}^NF_t$。

在第 $t$ 轮后，总的权值减少了 $(1-\beta)F_tW_t$，因为所有错误答案的权重都乘上了 $\beta<1$。由此可以得到 $W_{t+1}=W_t(1-(1-\beta)F_t)$。

对这个东西展开，由于 $W_1=n$，所以得到式子

$W_2=W_1\cdot(1-(1-\beta)F_1)$\
$W_3=W_2\cdot(1-(1-\beta)F_2)=W_1\cdot(1-(1-\beta)F1)\cdot(1-(1-\beta)F_2)$\
$\dots$\
$W_{N+1}$\
$=W_1\prod_{t=1}^N(1-(1-\beta)F_t)$\
$=n\prod_{t=1}^N(1-(1-\beta)F_t)$

我们假设犯错最少的人失误了 $m$ 次，那么最后这个人的权重为 $\beta^m$。可以得到 $W_{N+1}\ge\beta^m$。

$n\prod_{t=1}^N(1-(1-\beta)F_t)\ge\beta^m$\
$\ln n+\sum_{t=1}^N\ln(1-(1-\beta)F_t)\ge m\ln\beta$

对左边 $\ln$ 式子[泰勒展开](https://www.zhihu.com/question/278000473)：

$\ln(1-(1-\beta)F_t)=-(1-\beta)Ft-\frac{[(-1\beta)F_t]^2}{2}-\dots$

由于所以高阶项 $(-\frac{x^2}{2},-\frac{x^3}{3})$ 都是负数。

$\therefore \ln(1-x)\le-x$

$\sum_{t=1}^N\ln(1-(1-\beta)F_t)\le\sum_{t=1}^N[-(1-\beta)Ft]=-(1-\beta)\sum_{t=1}^NF_t$

所以我们代入之前的式子，会有不等式：

$\ln n-(1-\beta)\sum_{t=1}^NF_t\ge m\ln\beta$

移项可得：

$\sum_{t=1}^NF_t\le\frac{\ln n-m\ln\beta}{1-\beta}$

于是有：

$E[M]\le m\frac{\ln(1/\beta)}{1-\beta}+\frac{\ln n}{1-\beta}$

现在代入该题取值 $\beta=0.8$，按一下计算器可以得到：

$n\le1000$

$\frac{\ln n}{1-\beta}\approx 35\; \;\;\frac{\ln(1/\beta)}{1-\beta}\approx 1.12$

$E[M]\le1.12m+35$ 可以通过该题。

## 再补：

这个本来是可以证明出上界：

$E[M]\le m+O(\sqrt{m\ln n})$

但是剩下我也不会了，放图吧。[Link(维基百科，RWMA)](https://en.wikipedia.org/wiki/Randomized_weighted_majority_algorithm)
![](https://cdn.luogu.com.cn/upload/image_hosting/lu04zsm1.png)![](https://cdn.luogu.com.cn/upload/image_hosting/nxbtnugz.png)

## 代码：

```
/*
雲璃猫猫が好きです
すべての生命よ,歌のように輝いています
截剣式、斬、断、破です!
*/
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long
#define INF 1e18
#define lb  double
#define ls (id<<1)
#define rs (id<<1|1)
#define rep(i,l,r,k) for(int i=(l);i<=(r);i+=(k))
#define dep(i,r,l,k) for(int i=(r);i>=(l);i-=(k))
#define tep(ch,cr) for(auto ch:cr)
#define mk make_pair
#define me(a,b) memset(a,b,sizeof(a))
#define pb push_back
#define pr putchar
#define fi first
#define se second
#define wl while
#define max(a,b)((a)>(b)?(a):(b))
#define min(a,b)((a)<(b)?(a):(b))
#define debug puts("____________________________________________________________________________")
#define ce continue
#define bk break
#define sr sort
using namespace std;
random_device rd;
unsigned int seed=rd();
mt19937 Rand(seed);
typedef pair<int,int> pii;
const int M=5e5+110,mod=1e9+7,Mod=998244353;
__gnu_pbds::gp_hash_table<string,int>ml;
inline int read(){int sum=0,k=1;char c=getchar();
	while(c>'9'||c<'0'){if(c=='-')k=-1;c=getchar();
	}while(c>='0'&&c<='9'){sum=sum*10+c-48;c=getchar();
	}return sum*k;
}inline void wr(int x){if(x<0) putchar('-'),x=-x;
	if(x>9) wr(x/10);return void(putchar(x%10+'0'));}

inline void work(){}
inline void test(int x){int T=x;wl(T--) work();}
int n,m,k,x;lb cnt[1005];string s;
signed main(){
	n=read(),m=read();rep(i,1,n,1) cnt[i]=1;
	wl(m--){
		cin>>s;s='!'+s;
		lb sum0=0,sum1=0;
		rep(i,1,n,1)
			if(s[i]=='0')sum0+=cnt[i];
			else sum1+=cnt[i];
		uniform_real_distribution<lb>rnd(-sum0,sum1);
		if(rnd(Rand)>=0) cout<<1<<endl;
		else cout<<0<<endl;
		x=read();
		rep(i,1,n,1) if(s[i]-'0'!=x) cnt[i]*=0.8;
	}
	return 0;
}
/*

*/
```
