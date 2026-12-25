**[P10681 [COTS 2024] 奇偶矩阵 Tablica](https://www.luogu.com.cn/problem/P10681)**

转化题意：

我们记每一行有 $a$ 个和为 $1$，有 $b$ 个和为 $2$，每一列有 $c$ 个和为 $1$，有 $d$ 个和为 $2$。

易得：

$$
a+b=n \\
c+d=m \\
a+2 \times b=c+2 \times d
$$

所以我们只需要知道其中一个变量的值就可以知道其他 $4$ 个的值。

转化题意：

我们已知 $c$ 种球每个数量各有 $1$ 个，$d$ 种球每个各有 $2$ 个，将其依次划分为 $n$ 个集合，要求有 $a$ 个集合的大小为 $1$，$b$ 个集合的大小为 $2$，并且这 $b$ 个集合中不能有同种颜色的球的合法方案数。

则有：

$$
ans=\sum_{a+b=n,c+d=m,a+2 \times b=c+2 \times d} \binom{n}{a} \binom{m}{b} \frac{\sum_{t=0}^{\min(b,d)} (-1)^t \binom{b}{t} \binom{d}{t} t! \frac{(a+2\times b-2 \times t)!}{2^{d-t}}}{2^b}
$$

分析以上的式子，因为要考虑 $b$ 个集合中不能有同种颜色的球，直接做不好，我们考虑容斥，即每次考虑至少有 $t$ 对是相同颜色。

为了方便计算，我们考虑先固定前面都是大小为 $1$ 的集合，后面都是大小为 $2$ 的集合，将球塞入集合中。

式子中的前半部分好理解，考虑后半部分。

首先是 $$\binom{b}{t} \binom{d}{t} t!$$。

对于颜色相同的集合，可能是 $b$ 种的任意 $t$ 个，放置的可能是 $d$ 中的任意 $t$ 对，共有 $t!$ 种放法。

对于 $$ \frac{(a+2\times b-2 \times t)!}{2^{d-t}}$$。

前面还有 $a+2\times b-2 \times t$ 个球没有被划分，所以有 $(a+2\times b-2 \times t)!$ 排列方式，对于后面的 $b-t$ 总都有 $2$ 个颜色的球，随意交换位置都是一样的，所以每一种都会出现 $2^{d-t}$ 次。

对于总共的每一个大小为 $2$ 的集合，他们集合中的顺序是无关的，所以每一种会出现 $2^b$ 次。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=3e3+5;
const int MOD=1e9+7;
const int inv2=500000004;
int n,m,op[N*3];
ll C[N][N],fac[N*3],inv[N*3];
void init(){
	C[1][1]=1;
	for(int i=2;i<=max(n,m)+1;i++)
	{
		for(int j=1;j<=i;j++)
			C[i][j]=(C[i-1][j]+C[i-1][j-1])%MOD;
	}
	fac[0]=inv[0]=1;
	op[0]=1;
	for(int i=1;i<=3*max(n,m);i++)
	{
		fac[i]=fac[i-1]*i%MOD;
		inv[i]=inv[i-1]*inv2%MOD;
		op[i]=op[i-1]*(-1);
	}
}
ll calc(int x,int y){
	return C[x+1][y+1];
}
int main(){
	freopen("mat.in","r",stdin);
	freopen("mat.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	init();
	/*
	每行：a个1，b个2 
	每列：c个1，d个2
	a+b=n,c+d=m;
	a+2b=c+2d 
	*/
	ll ans=0;
	for(int a=0;a<=n;a++)
	{
		ll b=n-a;
		ll d=(a+2*b)-m;
		ll c=m-d;
		if(c>m||c<0||d>m||d<0) continue;
		//进行容斥，枚举后面至少t对重复 
		ll tot=calc(n,a)*calc(m,c)%MOD;
		ll cnt=0;
		for(int t=0;t<=min(b,d);t++)
		{
			//先计算不重复的
			ll ct1=fac[c+2*d-2*t]*inv[d-t]%MOD;
			//计算后面重复的
			ll ct2=calc(b,t)*calc(d,t)%MOD*fac[t]%MOD;
			cnt=(cnt+op[t]*ct1*ct2%MOD+MOD)%MOD;
		}
		cnt=cnt*tot%MOD*inv[b]%MOD;
		ans=(ans+cnt)%MOD;
	}
	cout<<ans;
	return 0;
}
```
