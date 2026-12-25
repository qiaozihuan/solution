一道很经典的迭代加深搜索题。

我们考虑对于俩东西迭代加深，一个是数字的数量 $Cnt$，一个是最大值的规模 $Mx$。

前者的原因很显然，因为我们希望数字的数量尽可能小，同时如果不这么做的话我们的搜索是没有尽头的（悲）。

后者的原因是啥呢？后者可以方便我们在等一下剪枝的时候确定一个上界出来。

### 优化 1

考虑优化枚举 $\dfrac 1 i$ 的那个 $i$ 的范围：

- 下界考虑 $\dfrac 1 i \leq \dfrac a b \iff i\geq \dfrac b a$。
- 上界考虑 $\dfrac 1 i$ 会比后面分数都大所以 $\dfrac {Cnt-D+1} i \geq \dfrac a b\iff\dfrac {(Cnt-D+1)b} a \geq i$，这里的 $D$ 表示 $\dfrac 1 i$ 是第几个数字。

于是乎你就可以获得 100 分的好成绩，但是会被 Hack。

### 优化 2

优化来自 @王熙文，太强了。

当 $D=Cnt-1$ 时我们可以直接设剩下俩数字是 $\dfrac 1 x$ 和 $\dfrac 1 y$，然后大力解方程：

$$
\begin{aligned}
&\frac 1 x+\frac 1 y=\frac a b\\
\Rightarrow &\frac {x+y}{xy}=\frac a b\\
\Rightarrow &\frac {x+y}{xy}=\frac {za} {zb} (z\in \Z)\\
\Rightarrow &
\begin{cases}
x+y=za\\
xy=zb
\end{cases}\\
\end{aligned}
$$

利用一些初中一元二次方程知识，我们知道可以利用 $\Delta$ 算下界，得到 $z> \dfrac{4B}{A^2}$。

我们还能利用当前答案（没有答案时用枚举的规模）算出 $z$ 的上界 $z\leq 2Ax$，如果这个上界小于一个阈值我们就枚举 $z$ 然后大力解方程就行。

实测这个阈值在 $20000$ 左右可以跑到 200ms 左右于是乎稳稳地过了。

```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;
const int N=35;
LL A,B,Ans[N];
LL Ch[N],Cnt,Mx;
void Dfs(LL A,LL B,int D)
{
	LL GCD=__gcd(A,B);
	A/=GCD,B/=GCD;	
	LL R=Mx*2/A;
	if(D==Cnt-1&&R<=50000)
	{
		for(LL z=4*B/A/A+1;z<=R;z++)
		{
			LL De=A*A*z*z-4*B*z;
			LL Sq=sqrt(De);
			if(Sq*Sq!=De)continue;
			if((A*z+Sq)&1)continue;
			Ch[Cnt-1]=(A*z-Sq)/2,Ch[Cnt]=(A*z+Sq)/2;
			if(Ch[Cnt-1]>Ch[Cnt-2]&&Ch[Cnt]>Ch[Cnt-2]&&Ch[Cnt]<Mx)
			{
				Mx=Ch[Cnt];
				for(int i=1;i<=Cnt;i++)Ans[i]=Ch[i];
			}
		}
		return;
	}
	if(D==Cnt)
	{
		if(A==1)
		{
			if(B==Ch[D-1])return;
			Ch[D]=B;
			if(Ch[D]<Mx)
			{
				for(int i=1;i<=D;i++)Ans[i]=Ch[i];
				Mx=Ch[D];
			}
		}
		return;
	}
	LL L=(B+A-1)/A,r=B*(Cnt-D+1)/A;
	if(L<Ch[D-1]+1)L=Ch[D-1]+1;
	for(LL i=L;i<=r&&i<=Mx;i++)
	{
		LL A2=A*i-B,B2=B*i;
		Ch[D]=i;
		Dfs(A2,B2,D+1);
	}
}
int main()
{
	cin>>A>>B;
	for(Cnt=1;;Cnt++)
	{
		for(Mx=1000;Mx<=10000000;Mx*=10)
		{
			Dfs(A,B,1);
			if(Ans[1])
			{
				for(int i=1;i<=Cnt;i++)cout<<Ans[i]<<' ';
				return 0;
			}			
		}

	}
}
```
