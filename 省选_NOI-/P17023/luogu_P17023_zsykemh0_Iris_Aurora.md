> 给定 $n$ 盏路灯，第 $i$ 盏路灯位于坐标 $x_i$，可以选择让其照亮 $[x_i-s_i,x_i]$ 或者 $[x_i,x_i+s_i]$ 区间。
>
> 问有多少个**非空的路灯子集**满足，可以为集合中每盏路灯确定照亮的区间使得：
>
> - 所有照亮区间合并后形成一段连续区间。
> - 没有任何长度 $>0$ 的区间被两盏或更多的灯照亮。
>
> 数量对 $10^9+7$ 取模。
>
> $t=1$：保证 $x_1< x_2< \cdots< x_n$。
>
> $t=2$：保证 $x_1\le x_2\le\cdots\le x_n$，且对于坐标 $x$，最多只有两个 $x_i=x$。
>
> $1\le n\le 10^5,1\le x_i,s_i\le 5\times 10^5,x_1\le x_2\le\cdots \le x_n$。

发现一个子集最多被不同的拼接方案计算 $2$ 次，因为对于一个子集，当最右边的灯的朝向确定，其余灯的选择也唯一确定，所以考虑先算出总数，然后减去会算两遍的子集数。

发现我们只关心前面选择的子集照亮区间的结尾位置，于是定义状态 $f_x$ 表示当前已处理的灯中，照亮区间以坐标 $x$ 结尾的选择方案数。

- 若这个坐标 $x$ 只有一盏灯 $(x,s)$。
  - 照亮 $[x,x+s]$，那么之前照亮区间右端点必须为 $x$ 才能接上，或者单独选择 $x$，有 $f_{x+s}\leftarrow f_{x+s}+f_x+1$。
  - 照亮 $[x-s,x]$，同理有 $f_{x}\leftarrow f_{x}+f_{x-s}+1$。

- 若这个坐标 $x$ 有两盏灯 $(x,a)(x,b)(a\not=b)$，不妨设 $a<b$：

  - 结尾为 $x+a$，那么可以只选择 $a$ 且 $a$ 向右，选择 $a,b$ 且 $a$ 向右 $b$ 向左，新开有 $2$ 种方案，也可以接上前面区间，有 $f_{x+a}\leftarrow f_{x+a}+f_x+f_{x-b}+2$。

  - 结尾为 $x+b$，同理有 $f_{x+b}\leftarrow f_{x+b}+f_x+f_{x-a}+2$。

  - 结尾为 $x$，只可以选择 $a,b$ 其中一盏向左，有 $f_{x}\leftarrow f_x+f_{x-a}+f_{x-b}+2$。

- 若这个坐标 $x$ 有两盏灯且都为 $(x,s)$。

  - 结尾为 $x+s$，那么可以选择其中一盏向右，也可以两盏一起选（这里左右互换我们视作一种方案，因为从照亮区间和选择的子集来看，都是相同的，无法区分），有 $f_{x+s}\leftarrow f_{x+s}+2f_x+f_{x-s}+3$。

  - 结尾为 $x$，只可以选择其中一盏向左，有 $f_x\leftarrow f_x+2f_{x-s}+2$。

然后考虑去重，发现能否接上只和两种选择的右端点差有关，令 $g_{x,d}$ 表示当前已处理的灯中，被 $f$ 计算两次的子集数，且子集照亮区间可以以坐标 $x$ 和 $x+d$ 结尾。

- 若这个坐标 $x$ 只有一盏灯 $(x,s)$，可以选择新开一个子集或者接上可以以坐标 $x-s$ 和 $x$ 结尾的选择方案数，有：$g_{x,s}\leftarrow g_{x,s}+g_{x-s,s}+1$。

- 若这个坐标 $x$ 有两盏灯 $(x,a)(x,b)(a\not=b)$，不妨设 $a<b$：

  - 若只选一盏，那么有 $g_{x,a}\leftarrow g_{x,a}+g_{x-a,a}+1,g_{x,b}\leftarrow g_{x,b}+g_{x-b,b}+1$。

  - 否则要求接上可以以坐标 $x-b$ 和 $x-a$ 结尾的选择方案数，接上之后就会变为以 $x+a$ 和 $x+b$ 结尾，即 $g_{x+a,b-a}\leftarrow g_{x+a,b-a}+g_{x-b,b-a}+1$。

- 若这个坐标 $x$ 有两盏灯且都为 $(x,s)$。
  - 若只选一盏，那么有 $g_{x,s}\leftarrow g_{x,s}+2g_{x-s,s}+2$。
  - 若选择两盏，因为我们之前将其视为同一种，所以不用去重。

最后答案就是 $Ans=\sum_x f_x-\sum_{x,d}g_{x,d}$。

令 $V=10^6$，那么时间复杂度 $\mathcal{O}(n+V)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define PII pair<int,int>
using namespace std;
const int MAXN = 1e6 + 10;
const int mod = 1e9 + 7;

int n,mx=0;
ll ans=0;
int X[MAXN],S[MAXN];
int f[MAXN];
unordered_map<int,int>g[MAXN];

int main(){
	freopen("lamp.in","r",stdin);
	freopen("lamp.out","w",stdout);
	scanf("%d",&n);
	FL(i,1,n) scanf("%d%d",&X[i],&S[i]),mx=max(mx,X[i]+S[i]);
	FL(i,1,n){
		if(X[i]!=X[i+1]){
			f[X[i]+S[i]]=(f[X[i]+S[i]]+f[X[i]]+1)%mod;
			f[X[i]]=(f[X[i]]+(X[i]-S[i]>=0?f[X[i]-S[i]]:0)+1)%mod;
			g[X[i]][S[i]]=(g[X[i]][S[i]]+(X[i]-S[i]>=0?g[X[i]-S[i]][S[i]]:0)+1)%mod;
		}
		else{
			if(S[i]!=S[i+1]){
				if(S[i]>S[i+1]) swap(S[i],S[i+1]);
				f[X[i]+S[i]]=((ll)f[X[i]+S[i]]+f[X[i]]+(X[i]-S[i+1]>=0?f[X[i]-S[i+1]]:0)+2)%mod;
				f[X[i]+S[i+1]]=((ll)f[X[i]+S[i+1]]+f[X[i]]+(X[i]-S[i]>=0?f[X[i]-S[i]]:0)+2)%mod;
				f[X[i]]=((ll)f[X[i]]+(X[i]-S[i]>=0?f[X[i]-S[i]]:0)+(X[i]-S[i+1]>=0?f[X[i]-S[i+1]]:0)+2)%mod;
				g[X[i]][S[i]]=(g[X[i]][S[i]]+(X[i]-S[i]>=0?g[X[i]-S[i]][S[i]]:0)+1)%mod;
				g[X[i]][S[i+1]]=(g[X[i]][S[i+1]]+(X[i]-S[i+1]>=0?g[X[i]-S[i+1]][S[i+1]]:0)+1)%mod;
				g[X[i]+S[i]][S[i+1]-S[i]]=(g[X[i]+S[i]][S[i+1]-S[i]]+(X[i]-S[i+1]>=0?g[X[i]-S[i+1]][S[i+1]-S[i]]:0)+1)%mod;
			}
			else{
				f[X[i]+S[i]]=((ll)f[X[i]+S[i]]+2ll*f[X[i]]+(X[i]-S[i]>=0?f[X[i]-S[i]]:0)+3)%mod;
				f[X[i]]=((ll)f[X[i]]+2ll*(X[i]-S[i]>=0?f[X[i]-S[i]]:0)+2)%mod;
				g[X[i]][S[i]]=(g[X[i]][S[i]]+2ll*(X[i]-S[i]>=0?g[X[i]-S[i]][S[i]]:0)+2)%mod;
			}
			i=i+1;
		}
	}
	FL(i,0,mx){
		ans=(ans+f[i])%mod;
		for(auto j:g[i]) ans=(ans-j.second+mod)%mod;
	}
	printf("%lld\n",ans);
}
```
