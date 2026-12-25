> 本文做法参考樱雪喵，如实现等，在笔者完成这道题目的时候，也得到了樱雪喵的指导与帮助，樱雪喵好闪，拜谢樱雪喵。

比较容易观察到的一点是在所有可能的排列中，会有很多相等的值，这是因为 $f(x)$ 有的种类的规模是 $\log n$ 级别的，所以有很多重复 $f(x)$，那这些 $x$ 又不相同，所以一种 $f(x)$ 对应的这些 $x$ 可以随便排列。

一种排列的等价排列有：

$$
\prod_{i=1}cnt_i!
$$

其中 $cnt_i$ 表示 $f(x)=i$ 的 $x$ 的数量。

那么我们打个表，我们发现当 $n>28$ 时与最小值相等的可能排列数量已经超过了 $10^{18}$，这时你求最小值就可以了。

最小值咋求呢，我们考虑贪心，设每个位置出现在区间数量的数组为 $B$，我们发现最小化应该把最小的 $f(x)$ 和最大 $B_i$ 的配对，次小 $f(x)$ 的和次大 $B_i$ 的配对，仔细的证明就不给了，你可以考虑在这种配对的情况下交换任意两个 $f(x)$ 然后比较大小就可以了。

然后考虑快速求出，我们发现对于 $x$ 来说，$f(x)$ 种类很少，每种种类的数量利用位运算也很好求，而 $B_i=i(n-i+1)$ 只有单峰性质没有单调性，所以我们考虑枚举 $f(x)$，然后给其安排位置。

然后安排的时候由于 $B$ 数组的值对称，且具有两边各自具有单调性，所以找最小值可以考虑把 $f(x)$ 按数量平分，左边放一半，右边放一半，如果数量是奇数多的可以随便放，但是如果前面的放置使得某一边多一个就把现在这个多的放在另外一边，灵活调整调整就行了。

然后我们只需要求一个 $B$ 数组的区间和，考虑推推式子：

$$
\sum_{i=l}^r i(n-i+1)
$$

过程就不给了，反正结果是：

$$
\frac 1 2(n+1)(l+r)(r-l+1)+\sum_{i=l}^ri^2
$$

右边可以改为前缀和作差形式，我们都知道：

$$
\sum_{i=1}^xi^2
$$

证明可以数学归纳法，这个太典了我就不证明了。

但是实际上的 $B$ 不长这样，只有左半部分长这样，所以我们需要转化一下：

- 如果区间既有左半部分，又有右半部分，那么拆开成两个区间。
- 如果区间在右半部分，那么对称到左半部分。

参考代码如下：

```cpp
LL S(LL x)//求i^2 的前缀和
{
	x%=mod;
	LL ans=x*(x+1)%mod*(2*x+1)%mod*ksm(6,mod-2)%mod;
	return (ans%mod+mod)%mod;
}
LL Log(LL x)//乱写的，感觉不如 __lg(x)
{
	LL ans=0,cnt=1;
	while(cnt*2<=x)ans++,cnt*=2;
	return ans;
}
LL gt(LL l,LL r)//用于求解 B 数组 [l,r] 的区间和
{
//	cout<<l<<' '<<r<<endl;
	if(l>r)return 0;
	LL mid=(n+1)/2;
	if(l<=mid&&mid<r)return (gt(l,mid)+gt(mid+1,r))%mod;//拆开
	if(l>mid)l=n-l+1,r=n-r+1,swap(l,r);//对称到左半部分
	LL ans=(n+1)%mod*((l+r)%mod)%mod*((r-l+1)%mod)%mod*ksm(2,mod-2)%mod-(S(r)-S(l-1)+mod)%mod;//可以套式子
	ans=(ans%mod+mod)%mod;
	return ans;
}
LL cal(LL n)
{
	LL l=1,r=n,ans=0;
	for(LL i=Log(n)+1;i>=1;i--)
	{
		LL num=(n>>i)+(n>>(i-1)&1);//求数量
		LL ls=(num/2),rs=num-ls;//左右平方
		if(l<=n-r+1)swap(ls,rs);//灵活调整
		//cout<<i<<' '<<l<<' '<<r<<' '<<num<<' '<<ls<<' '<<rs<<endl;
		ans=(ans+i*gt(l,l+ls-1)%mod+i*gt(r-rs+1,r)%mod)%mod;//算贡献
		l+=ls,r-=rs;//缩小可选区间范围
		
	}
	return ans;
}
```

然后是对于 $n\leq 28$，此时 $n$ 很小可以考虑暴力动态规划。

注意到 $4<\log _2 25<5$，所以我们设 $F_{a,b,c,d,e,i}$ 表示 $f(x)=1,f(x)=2,f(x)=3,f(x)=4,f(x)=5$ 的项各选了 $a,b,c,d,e$ 项，目前的权值为 $i$ 的方案数，然后直接动态规划就行了。

不过你还是认为每个 $x$ 是不相等不太好做，我们还是认为其是相等的，然后这样求出的每一种方案都要乘上我们前面推出的等价的排列数量那个式子。

这里的代码就没啥好说的了，可以直接看看代码，应该不难懂。

然后最后我们从小到大枚举一个 $i$ 表示我们现在统计权值为 $i$ 的方案数，记得乘上等价的排列的数量，注意，如果统计的方案数超过了 $k$，那么此时的 $i$ 就是答案。

时间复杂度不好描述，建议手算，然后空间吃得比较紧，需要压着开。

好久没写过这么长的题解和如此多的注释了，主要是第一眼看题解代码的时候确实是很茫然，所以就想将明白一点。

这题确实是好题，就是有点小烦，拆成两题就好了。

樱雪喵的实现，尤其是动态规划那一部分，写得真的很优雅。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define LF long double
#define pLL pair<LL,LL>
#define pb push_back
//#define fir first
//#define sec second
using namespace std;
//const LL inf;
const LL N=1e6+5;
const LL M=11000;
const LL mod=998244353;
//const LF eps;
//const LL P;
LL T,n,k,a[N],lg[N],b[N],cnt[6],tot,fac[N],now[6],f[16][9][5][3][2][11005];
LL lowbit(LL x)
{
	return x&-x;
}
LL ksm(LL x,LL y)
{
	LL ans=1;
	while(y)
	{
		if(y&1)ans=ans*x%mod;
		x=x*x%mod,y>>=1;
	}
	return ans;
}
LL S(LL x)
{
	x%=mod;
	LL ans=x*(x+1)%mod*(2*x+1)%mod*ksm(6,mod-2)%mod;
	return (ans%mod+mod)%mod;
}
LL Log(LL x)
{
	LL ans=0,cnt=1;
	while(cnt*2<=x)ans++,cnt*=2;
	return ans;
}
LL gt(LL l,LL r)
{
//	cout<<l<<' '<<r<<endl;
	if(l>r)return 0;
	LL mid=(n+1)/2;
	if(l<=mid&&mid<r)return (gt(l,mid)+gt(mid+1,r))%mod;
	if(l>mid)l=n-l+1,r=n-r+1,swap(l,r);
	LL ans=(n+1)%mod*((l+r)%mod)%mod*((r-l+1)%mod)%mod*ksm(2,mod-2)%mod-(S(r)-S(l-1)+mod)%mod;
	ans=(ans%mod+mod)%mod;
	return ans;
}
LL cal(LL n)
{
	LL l=1,r=n,ans=0;
	for(LL i=Log(n)+1;i>=1;i--)
	{
		LL num=(n>>i)+(n>>(i-1)&1);
		LL ls=(num/2),rs=num-ls;
		if(l<=n-r+1)swap(ls,rs);
		//cout<<i<<' '<<l<<' '<<r<<' '<<num<<' '<<ls<<' '<<rs<<endl;
		ans=(ans+i*gt(l,l+ls-1)%mod+i*gt(r-rs+1,r)%mod)%mod;
		l+=ls,r-=rs;
		
	}
	return ans;
}

int main()
{
//	freopen("npc.in","r",stdin);
//	freopen("npc.out","w",stdout);
	fac[0]=1;
	for(LL i=1;i<=15;i++)fac[i]=fac[i-1]*i;
	for(int i=2;i<=N-5;i++)
	{
		lg[i]=lg[i/2]+1;
	}
	scanf("%lld",&T);
	while(T--)
	{
		scanf("%lld%lld",&n,&k);
		LL x=cal(n);
		tot=1;
		if(n>28)
		{
			printf("%lld\n",x);
			continue;
		}
		for(int i=1;i<=5;i++)cnt[i]=0;
		for(int i=1;i<=n;i++)
		{
			a[i]=1+lg[lowbit(i)];
			b[i]=i*(n-i+1);
			cnt[a[i]]++;
		}
		for(int i=1;i<=lg[n];i++)tot=tot*fac[cnt[i]];
		f[0][0][0][0][0][0]=1;
		for(now[1]=0;now[1]<=cnt[1];now[1]++)
		for(now[2]=0;now[2]<=cnt[2];now[2]++)
		for(now[3]=0;now[3]<=cnt[3];now[3]++)
		for(now[4]=0;now[4]<=cnt[4];now[4]++)
		for(now[5]=0;now[5]<=cnt[5];now[5]++)
		{
			LL sum=0;
			for(int i=1;i<=5;i++)sum+=now[i];
			if(!sum)continue;
			for(int i=0;i<=M;i++)
			{
				LL cnt=0;
				for(int j=1;j<=5;j++)
				{
					if(now[j]==0)continue;
					if(i-j*b[sum]<0)continue;
					now[j]--;
					cnt+=f[now[1]][now[2]][now[3]][now[4]][now[5]][i-j*b[sum]];
					now[j]++;
				}
				f[now[1]][now[2]][now[3]][now[4]][now[5]][i]=cnt;
			}
		}
		LL sum=0;
		for(LL i=1;i<=M;i++)
		{
			sum+=tot*f[cnt[1]][cnt[2]][cnt[3]][cnt[4]][cnt[5]][i];
			if(sum>=k)
			{
				printf("%lld\n",i);
				break;
			}
		}
	}
	return 0;
}
//RP++
```
