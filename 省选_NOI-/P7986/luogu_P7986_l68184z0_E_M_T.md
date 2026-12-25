思路来自 @[PengAo](https://www.luogu.com.cn/user/513853)，直接使用 dp 的方法。

> [AT_dp_t Permutation](https://www.luogu.com.cn/problem/AT_dp_t)
>
> 因为我们并不在意其具体数值，所以可以考虑先使用 $[1,i]$ 填 $[1,i]$ 的位置，然后后一个位置填 $j$ 时将前面一段 $\ge j$ 的数全部加一让其从 $i$ 的排列变为 $i+1$ 的排列。
>
> 注意到这样的整体加一并不会影响已填的数的大小顺序。
> 下图是一个例子：
> $$[1,2,3]\to [1,2,3,2]\to [1,(2+1)3,(3+1)4,2]$$
> 设 $f_{i,j}$ 表示用 $[1,i]$ 填位置 $[1,i]$，最后一个位置填 $j$ 的方案数。
> 
> 则若 $s_{i-1}$ 为 `>`，设 $i-1$ 位置上填 $k$，因为填 $j$ 过后，前面的数有些会加，则 $k$ 分为两种情况：
> 
> 若 $k<j$，不会加，则不满足 $k>j$，无法转移。
>
> 若 $k\ge j$，会加，则满足 $k'=k+1>j$ 即可，即 $k\ge j$。
> 
> 所以 $f_{i,j}=\sum\limits_{k\ge j}f_{i-1,k}$。
> 
> 若 $s_{i-1}$ 为 `<`，则类似的，$f_{i,j}=\sum\limits_{k<j} f_{i-1,k}$。


考虑上面的 trick，设 $f_{i,j,HI/LO}$ 为 $[1,i+j]$ 填前 $i+j$ 个位置，其中有 $i$ 个 $\le x$，$j$ 个 $>x$，最后一个询问的答案是 HI/LO 的方案数。

不直接设 $f_{i,j}$ 为前 $i$ 个位置，最后一个是 $j$ 是因为如果设 $j$ 还得根据 $j$ 讨论它是 $\le x$ 还是 $>x$，很麻烦。其实我们关心的只是 $j$ 与 $x$ 的大小关系。

$g_{i,j,HI/LO}$ 为所有方案的 HILO 个数之和。

考虑转移。

需要注意的点是，若当前填的数比最大的 $\le x$ 的数大且其 $\le x$，或比当前最小的 $>x$ 的数小且 $>x$ 才会不被忽略。

* 对于 $f_{i,j,HI}/g_{i,j,HI}$：

有三种情况：

1. 上一个是 HI，这一个是 LO 但是被忽略了。

$$f_{i,j,HI}\gets f_{i-1,j,HI}\times (i-1)$$
$$g_{i,j,HI}\gets g_{i-1,j,HI}\times (i-1)$$

原有 $i-1$ 个 $\le x$ 的数，新的数选择 $[1,i-1]$ 都可以做到被忽略，可选 $i-1$ 是因为原本的 $i-1$ 加一之后会变为 $i$，比 $i-1$ 大。

2. 上一个是 LO，这一个是 HI 且不能被忽略。

$$f_{i,j,HI}\gets f_{i,j-1,LO}$$
$$g_{i,j,HI}\gets g_{i,j-1,LO}$$

此时只能选择 $i+1$ ，否则大了被忽略，小了就不是 HI 了。

3. 上一个是 HI，这一个是 HI，是否被忽略不重要。

$$f_{i,j,HI}\gets f_{i,j-1,HI}\times j$$
$$g_{i,j,HI}\gets g_{i,j-1,HI}\times j$$

选择 $[i+1,i+j]$ 都可以，选择 $[1,i]$ 就不是 HI 了。

* 对于 $f_{i,j,LO}/g_{i,j,LO}$：


1. 前一个是 LO，这一个是 HI 但是被忽略了：

$$f_{i,j,LO}\gets f_{i,j-1,LO} \times (j-1)$$
$$g_{i,j,LO}\gets g_{i,j-1,LO}\times (j-1)$$
2. 前一个是 HI，这一个是 LO 且不能被忽略：

$$f_{i,j,LO}\gets f_{i-1,j,HI}$$
$$g_{i,j,LO}\gets g_{i-1,j,HI}+f_{i-1,j,HI}$$
注意这个地方要算贡献。

3. 前一个是 LO，这一个是 LO，是否被忽略不重要。

$$f_{i,j,LO}\gets f_{i-1,j,LO}\times i$$
$$g_{i,j,LO}\gets g_{i-1,j,LO}\times i$$

初始化：$f_{1,0,LO}=f_{0,1,HI}=1$。

答案：$g_{x,n-x,LO}+g_{x,n-x,HI}$。

还是很好的 trick。

```cpp
#include<bits/stdc++.h>
#define sd std::
#define int long long
#define HI 0
#define LO 1
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define ff(i,a,b) for(int i=(a);i>=(b);i--)
#define me(x,y) memset(x,y,sizeof x)
#define pii sd pair<int,int>
#define X first
#define Y second
#define Fr(a) for(auto it:a)
#define dbg(x) sd cout<<#x<<":"<<x<<" "
#define dg(x) sd cout<<#x<<":"<<x<<"\n"
int read(){int w=1,c=0;char ch=getchar();for(;ch>'9'||ch<'0';ch=getchar()) if(ch=='-') w=-1;for(;ch>='0'&&ch<='9';ch=getchar()) c=(c<<3)+(c<<1)+ch-48;return w*c;}
void printt(int x){if(x>9) printt(x/10);putchar(x%10+48);}
void print(int x){if(x<0) putchar('-'),printt(-x);else printt(x);}
void put(int x){print(x);putchar('\n');}
void printk(int x){print(x);putchar(' ');}
const int N=5010,P=1e9+7;
int n,X;
int f[2][N][2],g[2][N][2];
void solve()
{
	n=read();X=read();
	F(i,0,X) 
	{
		F(j,0,n-X) f[i&1][j][1]=f[i&1][j][0]=g[i&1][j][0]=g[i&1][j][1]=0;
		if(X!=n&&i==0) f[0][1][HI]=1;
		if(X!=0&&i==1) f[1][0][LO]=1;
		F(j,0,n-X)
		{
			if(i)
			{
				(f[i&1][j][HI]+=f[!(i&1)][j][HI]*(i-1)%P)%=P;
				(g[i&1][j][HI]+=g[!(i&1)][j][HI]*(i-1)%P)%=P;
			}
			if(j)
			{
				(f[i&1][j][HI]+=f[i&1][j-1][LO])%=P;
				(g[i&1][j][HI]+=g[i&1][j-1][LO])%=P;
			}
			if(j)
			{
				(f[i&1][j][HI]+=f[i&1][j-1][HI]*j%P)%=P;
				(g[i&1][j][HI]+=g[i&1][j-1][HI]*j%P)%=P;
			}
			if(j)
			{
				(f[i&1][j][LO]+=f[i&1][j-1][LO]*(j-1)%P)%=P;
				(g[i&1][j][LO]+=g[i&1][j-1][LO]*(j-1)%P)%=P;
			}
			if(i)
			{
				(f[i&1][j][LO]+=f[!(i&1)][j][HI])%=P;
				(g[i&1][j][LO]+=g[!(i&1)][j][HI]+f[!(i&1)][j][HI])%=P;
			}
			if(i)
			{
				(f[i&1][j][LO]+=f[!(i&1)][j][LO]*i%P)%=P;
				(g[i&1][j][LO]+=g[!(i&1)][j][LO]*i%P)%=P;
			}
		}
	}
	put((g[X&1][n-X][HI]+g[X&1][n-X][LO])%P);
}
signed main()
{
	int T=1;
//	T=read();
	while(T--) solve();
    return 0;
}
```
