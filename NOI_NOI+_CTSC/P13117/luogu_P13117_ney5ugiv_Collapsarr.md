题意：

给你 $n$ 对正整数 $a_i,b_i$，请你求出 $x$ 最小时的最小的 $y$ 满足：$a_1x+b_1y<a_2+b_2y<...<a_nx+b_ny$，如果不存在则输出 `IMPOSSIBLE`。

考虑将其后一项减前一项，记 $A_i=a_{i+1}-a_i,B_i=b_{i+1}-b_i$，即等价于 $\forall i \in [1,n-1],A_ix+B_iy\gt 0$。

分类讨论 $B_i$ 的值，我们可以确定出一个 $\frac{y}{x}$ 的范围：$L\lt\frac{y}{x}\lt R$。

即求出满足 $\frac{b}{a}\lt \frac{y}{x} \lt \frac{d}{c}$ 的一组 $(x,y)$，这个问题可以使用 Stern–Brocot 树（~~简称 SBT~~）解决：

Stern–Brocot 树是一种维护既约分数的数据结构，并且其满足二叉搜索树的性质，它的每一个节点维护一个既约分数和区间范围，如果一个节点的值为 $(\frac{b}{a},\frac{d}{c},\frac{f}{e})$，那么其的左儿子的值为 $(\frac{b}{a},\frac{b+d}{a+c},\frac{d}{c})$，右儿子为 $(\frac{d}{c},\frac{d+f}{c+e},\frac{f}{e})$，正常而言，一棵 Stern–Brocot 树的根节点值为 $(\frac{0}{1},\frac{1}{1},\frac{1}{0})$。

Stern–Brocot 树具有很多良好的性质，这道题需要用到下面这个定理：

设：$\frac{p_L}{q_L}\lt \frac{p_R}{q_R},q_L>0,q_R>0$，并且满足 $p_Rq_L-p_Lq_R=1$。

那么对于任意一个既约分数 $\frac{x}{y}$ 满足 $\frac{p_L}{q_L}\lt \frac{x}{y} \lt \frac{p_R}{q_R}$，则有 $y\ge q_L+q_R$，并且有 $\frac{p_L}{q_L}\lt \frac{p_L+p_R}{q_L+q_r} \lt \frac{p_R}{q_R}$。

::::info[证明过程：]
$$
\frac{p_L}{q_L}\lt \frac{x}{y}\rArr p_Ly\lt q_Lx \rArr q_Lx-p_Ly \gt 0
$$
同理有：
$$
\frac{x}{y} \lt \frac{p_R}{q_R} \rArr q_Rx\lt p_Ry \rArr p_Ry-q_Rx \gt 0
$$
记 $A=q_Lx-p_Ly,B=p_Ry-q_Rx$，则有 $A,B\ge 1$。

考虑一个值：
$$
\begin{aligned}
&Aq_R+Bq_L \\
=&(q_Lx-p_Ly)q_R+(p_Ry-q_Rx)q_L \\
=&y(p_Rq_L-p_Lq_R) \\
=&y
\end{aligned}
$$
所以 $y=Aq_R+Bq_L$，又因为 $A,B\ge 1$，所以 $y\ge q_R+q_L$。

考虑证明：$\frac{p_L}{q_L}\lt \frac{p_L+p_R}{q_L+q_r} \lt \frac{p_R}{q_R}$

两式分别相减得：
$$
1=p_Rq_L-p_Lq_R>0\Leftrightarrow p_Lq_R\lt p_Rq_L \Leftrightarrow p_L(q_R+q_L)\lt q_L(p_R+p_L) \Leftrightarrow \frac{p_L}{q_L}\lt \frac{p_L+p_R}{q_L+q_R}
$$
对于右侧同理可得。

证毕。
::::

故而我们考虑在 Stern–Brocot 树上深搜，当出现某一点的权值 $val$ 使得 $L\lt vul\lt R$，则 $val$ 即为答案。

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
#define int long long
#define double long double
#define ull unsigned int
#define intt __int128
#define pbds __gnu_pbds
#define endl '\n'

inline int read()
{
	int x = 0,f = 1;
	char ch = getchar();
	while('0'>ch||ch>'9')
	{
		if(ch=='-')
		{
			f = -1;
		}
		ch = getchar();
	}
	while('0'<=ch&&ch<='9')
	{
		x = (x<<3) + (x<<1) + (ch ^ 48);
		ch = getchar();
	}
	return x * f;
}

const int inf = 1e18,N = 15;

int n,X[N],Y[N];

struct fac
{
	int x,y;
};

bool operator==(fac X,fac Y)
{
	return X.x==Y.x&&X.y==Y.y;
}

bool operator<(fac X,fac Y)
{
	return X.x * Y.y < X.y * Y.x;
}

fac operator+(fac X,fac Y)
{
	return {X.x+Y.x,X.y+Y.y};
}

inline fac dfs(fac l,fac vul,fac r,fac L,fac R)
{
	while(true)
	{
		if(L<vul&&vul<R)
		{
			return vul;
		}
		if(L<vul)
		{
			r = vul,vul = l + vul;
		}
		else
		{
			l = vul,vul = r + vul;
		}
	}
}

signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	for(int T = read(),t = 1;t<=T;t++)
	{
		n = read();
		for(int i = 1;i<=n;i++)
		{
			X[i] = read(),Y[i] = read();
		}
		bool falg = 0;
		int a = 1,b = 0,c = 1,d = 1e9;
		for(int i = 2;i<=n;i++)
		{
			int A = X[i] - X[i-1],B = Y[i] - Y[i-1];
			if(A<0&&B<0)
			{
				falg = 1;
			} 
			else if(B==0||A==0)
			{
				falg |= (A+B) <= 0;
			}
			else
			{
				int D = gcd(A,B);
				A /= D,B /= D;
				if(B<0)
				{
					if(-A*c>B*d)
					{
						c = -B,d = A;
					}
				}
				else if(A<0)
				{
					if(-A*a>B*b)
					{
						a = B,b = -A;
					}
				}
			}
		}
		if(falg||b*c>=a*d)
		{
			printf("Case #%lld: IMPOSSIBLE\n",t);
		}
		else
		{
			int A = a * c,B = a * d - b * c;
			if(c==1&&d==1e9)
			{
				printf("Case #%lld: %lld %lld\n",t,1,max(1ll,b/a+1));
			}
			else if(a==1&&b==0)
			{
				printf("Case #%lld: %lld %lld\n",t,A/B+1,1ll);
			}
			else
			{
				fac ans = dfs({0,1},{1,1},{1,0},{b,a},{d,c});
				printf("Case #%lld: %lld %lld\n",t,ans.y,ans.x);
			}
		}
	}
	return 0;
}

```
