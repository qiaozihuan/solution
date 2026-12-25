> 给定长度为 $n$ 的序列 $a$，和 $2$ 的次幂 $D$，保证 $a_i$ 为非负整数。
>
> 你要判断是否存在 $cnt$，满足初始的 $a_i$ 均为 $t$（$t\ge 0$，是一个未知的非负整数），
>
> 可以通过选择 $cnt$ 个整数对 $(x_j,y_j)$（$x_j$ 是一个不超过 $D$ 的 $2$ 的次幂），让 $\forall i\in [1,n] $ 且 $(i+y_j)\pmod {2x_j}<x_j$ 的 $a_i\to a_i+1$，使得序列 $a$ 等于给定的序列 $a$。 
>
> 若存在，输出 $cnt$ 的最小值。
>
> $1\le n\le 10^6,a_i\le 10^9,D\le \frac{n}{2}$。

首先你会发现，$a_i$ 必须以 $2D$ 为周期，也就是 $a_i=a_{i+2D}$，否则不合法。

判掉之后，令 $n=2D$，此时我们发现，对于 $x_j<D$，其一定 $\le \frac{D}{2}$，那么此时其对于间隔 $D$ 的两个 $a_i$，它的影响是一样的，也就是说，只有 $x_j=D$ 的整数对可以影响 $a_{i+D}-a_{i}$。

于是我们从大到小处理 $x_j$，

因为是区间加所以考虑差分转为单点，令 $d_{i}=a_i-a_{i-1}$（这里因为处理的是周期，所以相当于将其看作环，特别地令 $d_1=a_1-a_{2D}$），假设当前在处理 $x_j=D$：

每个选择的整数对相当于会选择位置 $i$，然后对 $d_i,d_{i+D}$ 产生 $(+1,-1)$ 或 $(-1,+1)$ 的影响。

（也就是选择 $[i,i+D-1]$ 加上 $1$，或者给 $[1,i-1]\cup[i+D,2D]$ 加上 $1$）。

显然整数对 $|d_i-d_{i+D}|$ 的影响均为偶数，所以如果不是偶数那么不合法。

然后比较 $d_{i},d_{i+D}$ 的大小，因为要 $cnt$ 最小，如果 $d_i>d_{i+D}$ 那么全选 $(+1,-1)$，否则全选 $(-1,+1)$。

（显然如果同时选择了 $(+1,-1)$ 和 $(-1,+1)$，不如直接并入初始值 $t$ 优）。

用 $c_i$ 记录对 $a_i$ 的影响，相当于对 $c_i$ 区间加，同样用差分维护。

如果处理完 $i\in [1,D]$ 后恢复 $c_i$ 的真实值，若 $\forall i\in [1,2D]$ 存在 $c_i>a_i$ 那么不合法，否则 $a_i\to a_{i}-c_i$，$D\to \frac{D}{2}$ 继续处理。

时间复杂度 $\mathcal{O}(D)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 1e6 + 10;

int n,D;
ll ans=0;
int a[MAXN],d[MAXN],c[MAXN];
bool fg=1;

int main(){
	// freopen("tnt.in","r",stdin);
	// freopen("tnt.out","w",stdout);
	int Num,Idx=0;
	scanf("%d",&Num);
	while(Num--){
		printf("Case #%d: ",++Idx);
		scanf("%d%d",&n,&D),fg=1,ans=0;
		FL(i,1,n) scanf("%d",&a[i]);
		FL(i,(D<<1)+1,n)
			if(a[i]!=a[i-(D<<1)]) fg=0;
		if(!fg){
			puts("CHEATERS!");
			continue;
		}
		FL(i,1,(D<<1)) d[i]=a[i]-(i>1?a[i-1]:a[(D<<1)]);
		while(D){
			FL(i,1,(D<<1)) c[i]=0;
			FL(i,1,D){
				if(abs(d[i]-d[i+D])&1) fg=0;
				if(d[i]>d[i+D]){
					int cnt=(d[i]-d[i+D])/2;
					ans+=cnt;
					c[i]+=cnt,c[i+D]-=cnt;
				}
				else if(d[i]<d[i+D]){
					int cnt=(d[i+D]-d[i])/2;
					ans+=cnt;
					c[1]+=cnt,c[i]-=cnt,c[i+D]+=cnt;
				}
				d[i]=((d[i]+d[i+D])>>1);
			}
			FL(i,1,(D<<1)){
				c[i]+=c[i-1],a[i]-=c[i];
				if(a[i]<0) fg=0;
			}
			D>>=1;
		}
		if(!fg) puts("CHEATERS!");
		else printf("%lld\n",ans);
	}	
}
```
