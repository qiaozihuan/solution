#### 题目描述

多次询问，每一次给出参数 $n,x,y$，求有多少个排列 $p_{1 \sim n}$ 在建立大根笛卡尔树后断掉所有连向右儿子的边，$x,y$ 仍然存在于同一棵树中。

$T \leq 10^6 ,n \leq 5\times 10^6$。

#### 第一步 基本性质的分析

这部分默认 $x<y$。

题目的要求是 $x,y$ 在笛卡尔树断掉所有连向右儿子的边后在同一颗树中。我们希望找到一个简单的约束来描述这个条件的等价条件。

我们记录 $P(x)$ 表示 $x$ 之前第一个比它权值更大的元素的下标，$S(x)$ 表示 $x$ 之后第一个比它权值更大的元素的下标。

##### 性质1：$x$ 和编号在 $P(x)$ 及之前的元素不会在同一棵树内

我们分析一下编号为 $x$ 的元素在大根笛卡尔树中的父亲是谁？那么 $x$ 的父亲一定是 $P(x),S(x)$ 中元素权值的较小者，但是这两个元素都会是 $x$ 的祖先。但是因为 $P(x)<x$，所以 $P(x)$ 走到 $x$ 一定会走连向右儿子的边，所以 $x$ 和编号在 $P(x)$ 及之前的元素不可能最终在一棵树中。

##### 性质2: $p[P(x)+1,x]$ 的所有前缀最大值在同一棵树内。

$P(x)=x-1$ 时，肯定成立。剩余部分归纳一下。

因为 $P(x)$ 不在序列内，并且 $x$ 是序列的最右侧点。那么 $x$ 的左儿子就是 $p[P(x)+1,x-1]$ 的最大值，他们肯定在一棵树内。假设 $y$ 就是这个最大值的下标，那么递归 $p[P(y)+1,y]$ 可得结论。

##### 性质3：$P(x)$ 和 $P(y)$ 相等是 $x,y$ 在同一棵树内的充分必要条件。

- 充分性：已知 $P(x)=P(y)$，则考虑 $p[P(y)+1,y]$ 这个子段，$x,y$ 都是前缀最大值。根据性质 $2$ 可得他们肯定在一棵树内。
- 必要性：如果 $x,y$ 在一棵树内，那么 $y$ 一定是 $x$ 的祖先，并且 $y$ 只通过左儿子走到 $x$。在笛卡尔树上，$P(y)$ 是满足编号比 $y$ 小的深度最浅的祖先，而由于 $y$ 和 $x$ 在一棵树内，所以根据性质 $1$ 有 $P(y)<x$。也就是说，$P(y)$ 也是满足编号比 $x$ 小的深度最浅的祖先，也就是 $P(x)$。

#### 第二步 计数的初步设计

这部分默认 $x<y$。如果 $x=y$，答案显然是 $n!$。

枚举 $P(x)$，因为这和我们判定 $x,y$ 是否在同一棵树内有关系。

注意到我们的结论和编号在 $P(x)$ 之前，$y$ 之后的元素并没有关系，所以我们先确定出 $p[P(x),y]$ 这一个子段两两元素之间的大小关系，然后将编号在 $P(x)$ 之前和 $y$ 之后的元素插入进来。现在我们计算 $p[P(x),y]$ 离散化后有多少种可能的序列，注意到 $P(x),y$ 分别是这个序列的最大值和次大值，所以我们进一步转化为 $p[P(x)+1,y-1]$ 有多少种可能的序列。

除了 $x$ 之外，有编号在 $(P(x),x)$ 和 $(x,y)$ 之间的元素。对于编号在 $(P(x),x)$ 之间的元素，不能比 $x$ 更大；对于编号在 $(x,y)$ 之间的元素，不提出特别要求。我们肯定优先填出 $p[P(x)+1,x]$ 的离散化序列，然后将编号在 $(x,y)$ 之间的元素插入进来。$p[P(x)+1,x]$ 只需要满足 $x$ 是最大值即可，所以方案数为 $(x-P(x)-1)!$。接下来需要将编号在 $(x,y)$ 之间的元素插入进来，产生 $C_{y-P(x)-1}^{x-P(x)}$ 的系数，而这部分数本身存在大小关系，进一步产生 $(y-x-1)!$ 的系数。这部分的答案就是:
$$
(x-P(x)-1)!\times C_{y-P(x)-1}^{x-P(x)}\times (y-x-1)!
$$

$$
= (x-P(x)-1)!\times \dfrac{(y-P(x)-1)!}{(x-P(x))!(y-x-1)!}\times (y-x-1)!
$$

$$
=\dfrac{(y-P(x)-1)!}{x-P(x)}
$$

接下来插入编号在 $P(x)$ 之前和 $y$ 之后的元素，产生 $C_{n}^{(P(x)-1)+(n-y)}\times (P(x)-1+n-y)!$ 的系数。这部分的答案就是：
$$
\dfrac{(y-P(x)-1)!}{x-P(x)}\times C_{n}^{P(x)-1+n-y}\times (P(x)-1+n-y)!
$$

$$
= \dfrac{(y-P(x)-1)!}{x-P(x)}\times \dfrac{n!}{(P(x)-1+n-y)!(y-P(x)+1)!}\times (P(x)-1+n-y)!
$$

$$
= \dfrac{n!}{(x-P(x))(y-P(x))(y-P(x)+1)}
$$

枚举每一个 $P(x)$ 即可做到线性。

有一种特殊情况，就是 $x,y$ 都是前缀最大值，$P(x)=P(y)=0$。容易使用和上述方法类似的方式得到此部分答案为 $\dfrac{n!}{xy}$。

#### 算法优化

这部分默认 $x<y$ 并且不考虑 $x,y$ 都是前缀最大值的情况。

我们需要计算的是：
$$
n!\sum_{i=1}^{x-1}\dfrac{1}{(x-i)(y-i)(y-i+1)}
$$
这个形式并不好看，我们枚举 $x-i$ 并令 $d=y-x$ 得到：
$$
n!\sum_{i=1}^{x-1}\dfrac{1}{(x-i)(y-i)(y-i+1)}=n!\sum_{i=1}^{x-1}\dfrac{1}{i(i+d)(i+d+1)}
$$
看到后面需要对 $\dfrac{1}{i(i+d)(i+d+1)}$ 求和，看起来只能将其尝试拆分为 $\dfrac{A}{i}+\dfrac{B}{i+d}+\dfrac{C}{i+d+1}$ 的形式了。那一定会满足：
$$
A(i+d)(i+d+1)+Bi(i+d+1)+Ci(i+d)=1
$$
暴力展开：
$$
A(i^2+2id+d^2+i+d)+B(i^2+id+i)+C(i^2+id)=1
$$

$$
(A+B+C)i^2+(2Ad+Bd+Cd+A+B)i+(Ad^2+Ad)=1
$$

因为 $i$ 是一个不可控的变量，所以考虑让 $A+B+C$ 和 $2Ad+Bd+Cd+A+B$ 都是 $0$，而 $Ad^2+Ad$ 是 $1$。

首先，我们可以通过 $Ad^2+Ad=1$ 得到 $Ad(d+1)=1$，推出 $A=\dfrac{1}{d(d+1)}$。

通过 $A+B+C=0$ 消元，使得 $C=-A-B$，带入到 $2Ad+Bd+Cd+A+B=0$ 中，得到：

 
$$
2Ad+Bd+(-A-B)d+A+B=0
$$

$$
Ad+A+B=0
$$

此时由于 $A$ 我们已经知道了，那么 $B=-(A+Ad)=-(\dfrac{1}{d(d+1)}+\dfrac{d}{d(d+1)})=-\dfrac{1}{d}$。

这个时候 $C=-A-B=\dfrac{1}{d}-\dfrac{1}{d(d+1)}=\dfrac{1}{d+1}$。

因为 $A,B,C$ 都只和 $d$ 有关，我们就知道可以简单计算了：
$$
n!\sum_{i=1}^{x-1}\dfrac{1}{i(i+d)(i+d+1)}=n!\sum_{i=1}^{x-1} \frac{A}{i}+\frac{B}{i+d}+\frac{C}{i+d+1}
$$
预处理出逆元的前缀和容易 $O(1)$ 回答。

时间复杂度 $O(n+T)$，轻松通过本题。

```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-f;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
int buf[1<<10];
inline void print(int x,char ch=' '){
	if(x<0) putchar('-'),x=-x;
	int tot=0;
	do{
		buf[++tot]=x%10;
		x/=10;
	}while(x);
	for(int i=tot;i;i--)
		putchar(buf[i]+'0');
	putchar(ch);
}
const int MAXN=1e7+5;
int T,mod;
int fac[MAXN],inv[MAXN],sum[MAXN];

int n,x,y;
int solve1(int n,int x,int y){
	return fac[n]*inv[x]%mod*inv[y]%mod;
}
int solve2(int n,int x,int y){
	int ans=0,k=y-x;
	ans=inv[k]*inv[k+1]%mod*sum[x-1]%mod;
	ans=(ans-inv[k]*(sum[k+x-1]-sum[k]+mod)%mod+mod)%mod;
	ans=(ans+inv[k+1]*(sum[k+x]-sum[k+1]+mod))%mod;
	return ans*fac[n]%mod;
}
signed main(){
	T=read(),mod=read();
	fac[0]=1;
	for(int i=1;i<MAXN;i++) fac[i]=fac[i-1]*i%mod;
	inv[0]=inv[1]=1;
	for(int i=2;i<MAXN;i++)
		inv[i]=inv[mod%i]*(mod-mod/i)%mod;
	for(int i=1;i<MAXN;i++)
		sum[i]=(sum[i-1]+inv[i])%mod;
	
	while(T--){
		n=read(),x=read(),y=read();
		if(x==y){
			print(fac[n],'\n');
			continue;
		}
		if(x>y) swap(x,y);
		int ans=0;
		ans=(ans+solve1(n,x,y))%mod;
		ans=(ans+solve2(n,x,y))%mod;
		print(ans,'\n');
	}
	return 0;
}
```
