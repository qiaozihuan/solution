upd on 2025/8/4 0:41

声明：本人保证是在阅读并理解了[洛谷题解补充计划](https://www.luogu.com.cn/discuss/1025406)和[洛谷模板题题解规范](https://help.luogu.com.cn/rules/academic/solution-standard-for-patterning)的完整内容后提交该文章的。
> 拒绝原因：「随机一个 $b$ 使得 $b^2-a$ 不是二次剩余，期望两次就能找到，$O(\log n)$。 」如何证明？$b^2-a$ 可不是均匀分布。
> 
> 修改方案：承认 $b^2-a$ 非均匀分布并补充证明。
## 算法介绍

对于一个整数 $a$ 和**奇**质数 $p$，称 $a$ 是二次剩余当且仅当存在 $x^2\equiv a\pmod p$。

记 $\big(\frac a p\big)$ 为勒让德符号，$\big(\frac a p\big)\equiv 1$ 表示 $a$ 是模 $p$ 意义下的二次剩余，$\big(\frac a p\big)\equiv -1$ 表示 $a$ 不是模 $p$ 意义下的二次剩余。

欧拉准则：$\big(\frac a p\big)\equiv a^{\frac{p-1}2}\pmod p$。

二次互反律：对于奇质数 $p,q$：$\big(\frac p q\big)\big(\frac q p\big)=(-1)^{\frac{(p-1)(q-1)}4}$。

这些概念，是理解二次剩余的钥匙，当我们理解了欧拉准则和二次剩余的基本概念，你们就可以明白，我们要介绍的是 Cipolla 提出的算法，正是一个利用“欧拉准则”和精妙的数论推导，求解“二次剩余”的算法。

下面我们介绍怎么解决二次剩余。

> 实际上，另一种解决该模板题的主流方法是 Tonelli-Shanks 算法，是确定性的，但时间复杂度一般情况下较高，尤其是对于 $998244353=119\times 2^{23}+1$ 这种类型的质数而言。

## 正确性证明
先说一些理应明确的结论或定义，它们的证明较为显然；理论上，你应该在相当明确这些知识点后才能完全理解推导。

费马小定理，即对于任意质数  $p$，总有 $a^p\equiv a\pmod p$

欧拉定理，即对于任意与 $n$ 互质的整数 $a$，总有 $a^{\varphi(n)}\equiv 1\pmod n$

其中欧拉函数 $\varphi(n)$ 代表不大于 $n$ 的与 $n$ 互质的正整数个数。

它们是相当基础的数论定理，可以通过不大于 $n$ 的与 $n$ 互质的全体正整数；和互质情况下乘法的特殊的消去律轻松推导，对于一个希望理解二次剩余的人来说，请保证对这些理论的熟悉程度。

### 原根法
这部分不是主要内容，它们讲解的唯一目的，乃是为了证明恰好有 $(p-1)/2$ 个二次剩余（以及在几乎同时理解欧拉准则的正确性），从而使得读者对正解的正确性有全方面的理解。

对于某个数 $n$ ，若 $a\perp n$ ，称满足 $a^x\equiv1\pmod n$ 的最小正数 $x$ 为 $a$ 在模 $n$ 意义下的阶。

若某个数模 $n$ 意义下的阶为 $\varphi(n)$ 则称这个数为模 $n$ 意义下的原根。

显然若 $a$ 为模 $n$ 意义下的原根则 $\forall p|\varphi(n),a^{\varphi(n)/p}\not\equiv1\pmod p$，可以利用它快速求原根。

于是我们随便找一个原根 $g$，大步小步算出 $g^x\equiv b\pmod p$ 的离散对数，除以 $2$ 便是答案，这同样解释了恰有 $\frac{p-1}2$ 个二次剩余。

当然，这同时可以解释欧拉准则中 $a^{\frac{p-1}{2}}\equiv 1\pmod p$ 为何仅在有 $a$ 是二次剩余时；用两次费马小定理，我们可以导出非二次剩余的结果与负一同余，从而深刻理解了欧拉准则！

而且这种算法更具有一般性，可以求解高次剩余哦！

接下来讲 Cipolla 的脑洞操作：

### 脑洞操作部分

对于问题 $x^2\equiv a\pmod p$。

随机一个 $b$ 使得 $b^2-a$ 不是二次剩余，期望两次就能找到，$O(\log n)$。

**强行**设它的二次剩余为 $w$，则 $w^2\equiv b^2-a\pmod p$ ，这种东西就类似复数，它是可以运算的（注意它不符合费马小定理了）。

一个定理：$(a+b)^p=\sum_{i=0}^pC(p,i)a^ib^{p-i}\equiv a^p+b^p\pmod p$ 原因是 $p!$ 中的 $p$ 是质数消不掉。

再来一个定理：$w^p=w^{p-1}\cdot w=(b^2-a)^{\frac{p-1}2}\cdot w=-w$ （因为那个数没有二次剩余）

再来一个定理：$(b+w)(b-w)=b^2-w^2=b^2-(b^2-a)=a$。

因此：
$$x^2\equiv a\equiv(b+w)(b-w)\equiv(b+w)(b+w^p)\pmod p$$

费马小定理有 $b^p\equiv b\pmod p$，继续推式子：
$$\equiv(b+w)(b^p+w^p)\equiv(b+w)(b+w)^p\equiv(b+w)^{p+1}$$

因此 $x\equiv(b+w)^{\frac{p+1}2}$ 是一组解，快速幂 $O(\log n)$，取相反数得到另一个解。

每次到这里总是佩服这位数学家的脑洞。

请注意，虽然这是脑洞操作，但我们的正确性在这里得到了严格保证。

### “非均匀分布”下的证明


我们的目标是计算：在 $b \in \{0, 1, \dots, p-1\}$ 的所有 $p$ 个选择中，有多少个 $b$ 会使得勒让德符号 $\left(\frac{b^2 - a}{p}\right) = -1$。

证明工具：我们将使用数论中的一个重要结论——关于特定特征和的值。

结论：对于一个奇质数 $p$ 和一个非零整数 $c$（即 $c \not\equiv 0 \pmod p$），以下和式的值为 $-1$：
> 别看错了，这是勒让德符号。
$$ \sum_{x=0}^{p-1} \left(\frac{x^2 + c}{p}\right) = -1 $$

在这里，我们将其作为引论，直接引用它来完成证明；我认为这在一个 OI 为主要导向的题解中是可以接受的，也是讲解高阶数论知识的通用做法。

令 $N_R$ 为使得 $b^2 - a$ 是非零二次剩余的 $b$ 的数量。
令 $N_N$ 为使得 $b^2 - a$ 是非二次剩余的 $b$ 的数量。
令 $N_0$ 为使得 $b^2 - a \equiv 0 \pmod p$ 的 $b$ 的数量。

我们知道，当 $b$ 取遍 $0, 1, \dots, p-1$ 时，总共有 $p$ 种选择。因此：

$$ N_R + N_N + N_0 = p $$
        
现在我们来考虑那个和式。令 $c = -a$。由于我们求解的问题 $x^2 \equiv a \pmod p$ 中 $a$ 是一个二次剩余（否则无解），所以 $a \not\equiv 0 \pmod p$，因此 $c \not\equiv 0 \pmod p$。我们可以应用上述结论：
$$ \sum_{b=0}^{p-1} \left(\frac{b^2 - a}{p}\right) = -1 $$
这个和式的值，根据勒让德符号的定义，也可以用 $N_R, N_N, N_0$ 来表示：
        $$ \sum_{b=0}^{p-1} \left(\frac{b^2 - a}{p}\right) = N_R \cdot (1) + N_N \cdot (-1) + N_0 \cdot (0) = N_R - N_N $$
因此，我们得到了第二个方程：
        $$ N_R - N_N = -1 $$


$N_0$ 是满足 $b^2 - a \equiv 0 \pmod p$ 的 $b$ 的数量，即 $b^2 \equiv a \pmod p$ 的解的数量。

因为我们是在求解二次剩余，所以 $a$ 本身必须是一个非零的二次剩余。根据二次剩余的性质，方程 $b^2 \equiv a \pmod p$ 恰好有 $2$ 个解。

我们现在有一个线性方程组：
1.  $N_R + N_N + 2 = p \implies N_R + N_N = p - 2$
2.  $N_R - N_N = -1$

将两个方程相加，得到：
    $2N_R = p - 3 \implies N_R = \frac{p-3}{2}$

将 $N_R$ 代入第二个方程，得到：
    $\frac{p-3}{2} - N_N = -1 \implies N_N = \frac{p-3}{2} + 1 = \frac{p-1}{2}$


我们已经证明了，在 $p$ 个可能的 $b$ 中，恰好有 $N_N = \frac{p-1}{2}$ 个会使得 $b^2 - a$ 成为一个**非二次剩余**。


因此，随机选取一个 $b$，成功的概率（即找到一个非二次剩余）是：
        $$ P(\text{success}) = \frac{N_N}{p} = \frac{(p-1)/2}{p} = \frac{p-1}{2p} $$

这是一个伯努利试验，其期望的试验次数为概率的倒数：
        $$ E[\text{试验次数}] = \frac{1}{P(\text{success})} = \frac{2p}{p-1} $$

因此，当 $p$ 是一个很大的质数时（例如 $p > 3$），$\frac{2p}{p-1} = \frac{2(p-1)+2}{p-1} = 2 + \frac{2}{p-1}$。

这个值非常非常接近 2。例如，对于 $p=998244353$，期望次数是 $2 + \frac{2}{998244352} \approx 2.000000002$。

因此，“期望两次就能找到”这个说法是完全正确的，是一个非常精确的近似。

### 时间和空间复杂度的证明

很显然空间复杂度是 $O(1)$ 的。

前面已经大体讲述了实现流程，如果我们承认期望复杂度的合理性，那么时间复杂度的瓶颈在于快速幂。

也就是时间复杂度是 $O(\log p)$，在原题目中，是 $O(\log mod)$。

## 实现流程

这里的变量和前述不同，但与代码对齐，因为代码实践中的变量意义与需要题面相结合变得明晰，而数学推导无此要求。

假设我们输入的数是 $n$ 和 $mod$，首先先对 $n\bmod mod \to n$ 进行一步。

特判掉 $0$，此时 $n$ 和 $mod$ 互质。

接下来，我们用欧拉准则，也就是计算 $n^{\frac{p-1}{2}}\bmod {mod}$ 即可判断是否有解，这是一次快速幂。

接下来，我们随机 $a$ 找到 $w_2=a^2-n$，满足 $w^2$ 在 $\bmod mod$ 意义下无二次剩余（设这个值为 $w^2$）。

接下来，我们计算 $(a+w)^{\frac{p+1}{2}}\bmod {mod}=x+yi$，根据我们前面的推导 $y=0$ 必定成立。

而 $x$ 就是其中一个二次剩余，取 $mod-x$ 得到另一个。

## 代码实现

本代码可以在 C++98 通过，[通过记录](https://www.luogu.com.cn/record/228651778)。

为了方便，我讲解一下 cpower （Complex Power，也就是复数扩域下的乘方）函数，它是用来求 $(a+w)^b\bmod mod=x+yw$ 的。

为什么可以求呢，因为我们已知 $w^2\equiv w_2\pmod {mod}$

这样的话，计算：
$(x_1+y_1w)(x_2+y_2w)=(x_1x_2+y_1y_2w_2)+(x_1y_2+x_2y_1)w$

这是最核心的乘法部分，为了便于理解我将其完整写出；相信会反复平方法求快速幂的同学已经可以自己打出一个 “cpower” 了。

看到我在 cpower 函数中出现的上下连续两行的注释了吗？他们就是用于演示 cpower 中的计算实际上在计算哪段拓域乘法的。

相信写出来之后，代码的其他部分理解是只需要看实现流程就行的吧。
```cpp

#include<fstream>
#include<ctime>
#include<cstdlib>
using namespace std;
long long power(long long a,long long b,long long mod)
{
	if(!b)return 1;
	if(b==1)return a;
	long long ans=power(a,b>>1,mod);
	ans=ans*ans%mod;
	if(b&1)ans=ans*a%mod;
	return ans;
}
void cpower(long long &x,long long &y,long long b,long long a,long long w2,long long mod)//求(a+w)^b
{
	if(!b)//(a+w)^0=1
	{
		x=1;y=0;
		return;
	}
//	if(b==1)//(a+w)^1=a+w
//	{
//		x=a;y=1;
//		return;
//	}
	long long x1=0,y1=0;
	cpower(x1,y1,b>>1,a,w2,mod);
	//(x1+y1*w)^2
	//x1^2+2*x1*y1w+(y1*w)^2
	x=(x1*x1%mod+y1*y1%mod*w2%mod)%mod;
	y=x1*y1%mod*2%mod;
	//(x+y*w)*(a+w)
	//x*a+x*w+y*a*w+y*w2
	if(b&1)
	{
		long long tmpx=(x*a%mod+y*w2%mod)%mod;
		long long tmpy=(y*a%mod+x)%mod;
		x=tmpx;
		y=tmpy;
	}
}
bool noroot(long long n,long long mod)
{
	return power(n,(mod-1)>>1,mod)==mod-1;
}
void finda(long long &a,long long &w2,long long n,long long mod)
{
	do
	{
		a=rand()%mod;
		w2=(a*a-n)%mod;
		if(w2<0)w2+=mod;
	}
	while(!noroot(w2,mod));
}
void solve()
{
	long long n,mod;
	scanf("%lld%lld",&n,&mod);
	n%=mod;
	if(mod==2)//0*0=0 1*1=1 
	printf("%lld\n",n);
	else
	{
		if(!n)
		{
			printf("0\n");
			return;
		}
		if(noroot(n,mod))
		printf("Hola!\n");
		else
		{ 
			long long a,w2,x,y;
			finda(a,w2,n,mod);			
//			printf("a=%d\n",a);
//			printf("w2=%d\n",w2);
			cpower(x,y,(mod+1)>>1,a,w2,mod);
//			printf("%d+%dw\n",x,y);
			if((x<<1)<mod)
			printf("%lld %lld\n",x,mod-x);
			else
			printf("%lld %lld\n",mod-x,x);
		}
	}
}
int main()
{
	srand(time(NULL));
	int T;
	scanf("%d",&T);
	while(T--)
	solve();
	return 0;
}
```
