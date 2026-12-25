# Solution

当时我在考场上貌似只打了 $25$ 分。

首先说一说 $80$ 分做法。

考虑每一维实际上是独立的。因此你对于第 $i$ 维是 $j$ 的情况下可以算出它第一次走出这一维边界所用的时间 $t_{i,j}$。然后考虑对于坐标 $(x_1,x_2,\dots,x_n)$ 它要用的时间是 $\min\{t_{1,x_1},t_{2,x_2},t_{3,x_3},\dots,t_{n,x_n}\}$。因此你可以写成

$$
\sum_{1 \le x_i \le w_i} \min\{t_{1,x_1},t_{2,x_2},t_{3,x_3},\dots,t_{n,x_n}\} 
$$

考虑到这里面没有一个数是重复的，因此你可以枚举哪个数是最小值，乘上其他每一维里面比他大的数的个数的乘积（这个可以排序后用一个指针扫描，而排序可能会带 $\log$，个人觉得 $t_{i}$ 应该是单峰排列的，可以使用归并省去 $\log$ 但是非常难写）。总的复杂度大概是 $O(nk+k \sum w_i)$。没有尝试去写。~~考场上写了这么多就可以去卡常然后跑路了。真希望有这样简单的暴力分。~~

然后尝试去写 $100$ 分的做法。

不妨换一种思路，我们记录每个时刻活下来的人的数量。比如你让第一维在第一秒加一，下一秒能活下来的人就是第一维起始坐标在 $[1,w_1-1]$ 中的人。（特别地，第一秒所有人都活着。）为了方便起见，我们把所有时刻前移一位，就是说让第零秒是所有人都活着，第一秒只有 $[1,w_1-1]$ 中的人活着。下文称每 $n$ 次的循环为一轮，一轮中每一次操作为一局。

考虑一维的增加减少的前缀和，当前最大是 $\alpha$，最小是 $\beta$，那么只有 $[1-\beta,w_i-\alpha]$ 的人活着。考察这个 $\alpha$ 和 $\beta$ 的变化具有周期性。

我们画一个曲线图，记录 $\pm 1$ 的前缀和。我们发现，第二轮的曲线可能和上一轮有重叠，第三轮的曲线也可能和第二轮的曲线有重叠，**但是重叠的部分形状一样！** 也就是说如果第二轮的某一局 $\alpha$ 增加 $1$ 了，在第三轮的同一局 $\alpha$ 也会增加 $1$！（宏观上反映了可供选择的人减少 $1$。）因此我们可以先把第一轮暴力跑掉，然后后面就有周期性了。

> 补充一下为什么不会受到上上轮的影响。比如一轮下来这一维总量是增的，那么我们只会修改最大值；而关心当前前缀和变大的时候有没有已经访问过，我们需要看之前的最大值：之前的最大值其实就是上一轮的最大值，因为上上轮的最大值肯定比上一轮的最大值小。另一种情况同理。

我们可以记录每一轮中每一维 $j$ 在第 $i$ 局时的从这一轮开始已经减少的人数 $\Delta_{i,j}$。然后可以算出来第一次存在一维使得每一个起始坐标都被迫离场的轮数，这一轮之前的我们用某种方式算，这最后零零散散的一轮还是可以暴力算。

再设一局下来第 $i$ 维一共减员 $\delta_i$ 人。那么第 $x$ 轮第 $i$ 局的情况是（假设第一轮暴力之后我们更新了 $w_i$）

$$\prod_{j=1}^k (w_j-(x-1)\delta_j-\Delta_{i,j})$$

我们再对 $i$ 求和。

$$\sum_{i=1}^n \prod_{j=1}^k (w_j-(x-1)\delta_j-\Delta_{i,j})$$

这个东西可以展开成关于 $x$ 的 $k$ 次式（还是可以暴力硬钢），不妨设为 $f(x)=\sum_{i=0}^k a_ix^i$。然后我们再对 $x$ 在 $1$ 到某一上限（设为 $H$）求和。那么我们只需要知道 $\sum_{x=1}^H x^i$ 即可。这个直接拉格朗日插值可以解决问题。

好像，没有那么困难。注意特判 $-1$ 的情况。

> 补充：我在写的时候，发现我们没必要把 $f(x)$ 的解析式求出来。这大抵是一个 $k+1$ 次式（因为每个求和内的都是 $k$ 次，在和一次就是 $k+1$ 次），因此你只需要求出 $f(1,2,\dots,k+2)$ 插值即可。这样非常好写。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e6+10,MOD=1e9+7,MAXK=15;
int n,k,w[MAXN],c[MAXN],d[MAXN],Delta[MAXN][MAXK],delta[MAXK],mn[MAXK],mx[MAXK],val[MAXK];
int qpow(int base,int p) {
	int ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;
	}
	return ans;
}
int f(int x) {
	int ans=0;
	ffor(i,1,n) {
		int mul=1;
		ffor(j,1,k) mul=mul*(w[j]-(x-1)*delta[j]%MOD-Delta[i][j])%MOD;
		ans=(ans+mul)%MOD;
	}
	return ans;
}
int get_val(int mx) {
	int ans=0,sum=0;
	ffor(i,1,k+2) {
		sum=(sum+f(i))%MOD;
		int mul=sum,div=1;
		ffor(j,1,k+2) if(i!=j) mul=mul*(mx-j)%MOD,div=div*(i-j)%MOD;
		mul=mul*qpow(div,MOD-2)%MOD,ans=(ans+mul)%MOD;
	}
	return ans;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>k; ffor(i,1,k) cin>>w[i]; ffor(i,1,n) cin>>c[i]>>d[i];
	int ans=1; ffor(i,1,k) ans=ans*w[i]%MOD;
	ffor(i,1,n) {
		val[c[i]]+=d[i];
		if(val[c[i]]>mx[c[i]]) w[c[i]]--,mx[c[i]]=val[c[i]];	
		else if(val[c[i]]<mn[c[i]]) w[c[i]]--,mn[c[i]]=val[c[i]];
		int mul=1;
		ffor(j,1,k) mul=mul*w[j]%MOD;
		if(mul==0) return cout<<ans,0;
		ans=(ans+mul)%MOD;
	}
	ffor(i,1,n) {
		val[c[i]]+=d[i];
		ffor(j,1,k) Delta[i][j]=Delta[i-1][j];
		if(val[c[i]]>mx[c[i]]) Delta[i][c[i]]++,mx[c[i]]=val[c[i]];	
		else if(val[c[i]]<mn[c[i]]) Delta[i][c[i]]++,mn[c[i]]=val[c[i]];
	}
	ffor(i,1,k) delta[i]=Delta[n][i];
	int ed=LONG_LONG_MAX;
	ffor(i,1,k) {
		if(delta[i]==0) continue;
		ed=min(ed,w[i]/delta[i]+(w[i]%delta[i]!=0));	
	}
	if(LONG_LONG_MAX==ed) return cout<<-1,0;
	if(ed-1>0) ans=(ans+get_val(ed-1))%MOD;
	ffor(i,1,k) w[i]=w[i]-delta[i]*(ed-1);
	ffor(i,1,n) {
		ffor(j,1,k) if(Delta[i][j]!=Delta[i-1][j]) w[j]--;
		int mul=1;	
		ffor(j,1,k) mul=mul*w[j]%MOD;
		if(mul==0) return cout<<(ans%MOD+MOD)%MOD,0;
		ans=(ans+mul)%MOD;
	}
	cout<<ans;
	return 0;
}
```

代码中变量名和题解中一致。
