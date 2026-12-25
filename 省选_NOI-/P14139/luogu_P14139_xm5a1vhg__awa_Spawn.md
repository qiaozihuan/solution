### 分析

::::info[瞪眼&暴力]

欸？是杂鱼猫猫最喜欢的数学题耶，好耶。呜啊……推不出来式子喵……先打个表喵……

答案似乎接近 $n^2$ 呢，与 $n^2$ 做差试试喵？

好奇怪啊，差不多是每隔 $4$ 个数就出现一遍 $2$，而且都在偶数位，似乎与因数有点联系喵？$4$ 和 $2$ 又有什么联系？平方喵？

呜啊……（瞪眼 1min+）好像是最大完全平方因数的开根？

欸？还真是啊喵，好耶！

:::info[打表代码喵~]

```
#include<bits/stdc++.h>
using namespace std;
const long long mod1=998244353;
const long long mod2=1000000007;
const long long inf=0x3f3f3f3f3f3f3f3f;
long long n;

void init();
void domemset();
long long read();
void write(long long x);

long long check(long long x)
{
	long long ans=0;
	for(int i=1;i<=x;i++)
		ans=ans+(i*i)/x+sqrt(x*i);
	return ans-x*x;
}

void fun()
{
	domemset();
	n=read();
	for(int i=1;i<=n;i++)
		write(check(i)),putchar(' ');
	return ;
}


int main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	srand(time(NULL));
	init();
//	t=read();
//	for(int i=1;i<=t;i++)
//	while(1)
		fun();
	return 0;
}
void init()
{

	return ;
}
void domemset()
{

	return ;
}
long long read()
{
	long long x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9')
	{
		if(ch=='-')
			f=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9')
	{
		x=(x<<3)+(x<<1)+(ch^'0');
		ch=getchar();
	}
	return x*f;
}
void write(long long x)
{
	if(x<0)
		putchar('-'),x=-x;
	if(x>=10)
		write(x/10);
	putchar((x%10)^'0');
	return ;
}
```
:::

::::

### 分析喵！

既然是数学题，那当然不能随随便便打个表再瞪个眼就交审喵！所以杂鱼猫猫还是不得不证明一下的喵。

不得不开始繁琐的推式子了。

$$
\begin{aligned}
&\sum_{x=1}^{n}(\lfloor \frac{x^2}{n} \rfloor + \lfloor \sqrt {nx} \rfloor) \\
=&\sum_{x=1}^n(\lfloor \sqrt {nx} \rfloor + \sum_{i=1}^n[\frac{i^2}{n} \ge x])\\
=&\sum_{x=1}^n(\lfloor \sqrt {nx} \rfloor + n - \sum_{i=1}^n[\frac{i^2}{n} < x])\\
=&\sum_{x=1}^n(\lfloor \sqrt {nx} \rfloor + n - \sum_{i=1}^n[\frac{i^2}{n} \le x] + \sum_{i=1}^n[\frac{i^2}{n} = x])\\
=&\sum_{x=1}^n(\lfloor \sqrt {nx} \rfloor + n - \sum_{i=1}^n[i^2 \le nx] + \sum_{i=1}^n[\frac{i^2}{n} = x])    \\
=&\sum_{x=1}^n(\lfloor \sqrt {nx} \rfloor + n - \lfloor \sqrt {nx} \rfloor + \sum_{i=1}^n[i^2 = nx])\\
=&n^2+\sum_{x=1}^n\sum_{i=1}^n [i^2 = nx]
\end{aligned}
$$

到这里我们只考虑后面的就行了，也就是有多少个 $x \in [1,n]$ 满足 $nx$ 是一个完全平方数。而满足的 $x$ 的个数就是 $n$ 的最大完全平方因子开根。下面来证明。

::::info[证明喵~]{open}

首先对 $n$ 进行质因数分解。

设 $n=p_1^{a_1}p_2^{a_2} \cdots p_n^{a_n}$。其中 $p_n$ 为第 $n$ 个质数。

要想 $nx$ 为完全平方数，需要 $a_i$ 均为偶数，对于 $a_i$ 为奇数的地方 $x$ 也需要有一个对应的 $p_i$ 的质因子。

很明显，现在的 $x$ 是最小的可能的 $x$，其他所有 $x$ 都是这个数的倍数。设最小的可能的 $x$ 为 $x_{min}$。此时我们将 $n$ 也除 $x_{min}$，也很明显，这时的 $n$ 就是一个完全平方数了，设这时的 $n$ 为 $tmp$。现在就变成了求有多少个完全平方数小于等于 $tmp$，答案也就是 $\sqrt {tmp}$。

$tmp$ 时 $n$ 的因数，同时根据定义有 $tmp \times x_{min} = n$。$x_{min}$ 最小，$n$ 固定，故有 $tmp$ 最大。

根据定义，$tmp$ 是一个完全平方数，故 $tmp$ 是 $n$ 的最大完全平方因子。

::::

现在我们就要想如何求 $n$ 的最大完全平方因子了，很简单的我们就可以写出一个 $O(\sqrt n)$ 质因数分解，但是 $n\le 10^{18}$ 啊……欸？既然是完全平方因子，当我们枚举了 $\sqrt[3]{n}$ 都没有质因子后，最多就只会有两个质因子了欸，所以可以先判断 $n$ 本身是不是完全平方数，如果不是的话只要枚举 $\sqrt[3]{n}$ 就可以了喵~

呜……但是……$O(T\sqrt[3]{n})$ 大约是 $10^9$ 啊……怎么办啊喵呜……

预处理出 $10^6$ 以内的质数怎么样喵？喵！只有不到 $10^5$ 个质数喵！这样就一定能过了喵！好耶喵呜！！！

### 代码喵！
```cpp
#include<bits/stdc++.h>
using namespace std;
const long long mod1=998244353;
const long long mod2=1000000007; 
const long long inf=0x3f3f3f3f3f3f3f3f;
long long t,n,ans,tmp;
long long prime[1000011],sumprime;
bool isprime[1000011];

void init();
void domemset();
long long read();
void write(long long x);


void fun()
{
	domemset();
	n=read();
	tmp=sqrtl(n);
//	cout<<tmp<<" ciallo~ \n";
	if(tmp*tmp==n)
	{
		write(((n%mod2)*(n%mod2)+tmp%mod2)%mod2),putchar('\n');
		return ;
	}
	long long sum=n%mod2;
	for(long long i=1;i<=sumprime&&prime[i]*prime[i]*prime[i]<=n;i++)
	{
		long long x=prime[i]*prime[i];
		while(n%x==0)
			n/=x,ans=ans*(prime[i]%mod2)%mod2;
		if(n%prime[i]==0)
			n/=prime[i];
	}
	tmp=sqrtl(n);
	if(tmp*tmp==n)
		ans=ans*tmp%mod2;
//	cout<<tmp<<" "<<ans<<" ";
	write((sum*sum%mod2+ans)%mod2),putchar('\n');
	return ;
}


int main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	srand(time(NULL));
	init();
//	write(sumprime);
	t=read();
	for(int i=1;i<=t;i++)
//	while(1)
		fun();
	return 0;
}
void init()
{
	for(long long i=2;i<=1000000;i++)
	{
		if(isprime[i]==0)
			prime[++sumprime]=i;
		for(long long j=1;j<=sumprime&&prime[j]*i<=1000000;j++)
		{
			isprime[prime[j]*i]=1;
			if(i%prime[j]==0)
				break;
		}
	}
	return ;
}
void domemset()
{
	ans=1;
	return ;
}
long long read()
{
	long long x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9')
	{
		if(ch=='-')
			f=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9')
	{
		x=(x<<3)+(x<<1)+(ch^'0');
		ch=getchar();
	}
	return x*f;
}
void write(long long x)
{
	if(x<0)
		putchar('-'),x=-x;
	if(x>=10)
		write(x/10);
	putchar((x%10)^'0');
	return ;
}
```
