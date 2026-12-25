[P17856 [LBA-OI R6 D] 奶龙游戏](https://www.luogu.com.cn/problem/P17856)

先确定对阵方案，由于 Bob 看不到 Alice 的牌，不妨设 Bob 会从小到大出牌，那么 Alice 想恰好赢 $k$ 次，最好的方法就是：Alice 用最大的 $k$ 张牌对付 Bob 最小的 $k$ 张牌，都是从小到大出，然后 Alice 用剩余的 $n-k$ 张牌，从小到大出，应对 Bob 最大的 $n-k$ 张牌，也是从小到大出，这样，只要前面 $k$ 次可以全赢，后面全输，就可以恰好赢 $k$ 次。

假设当前已经放好了数字 $1$ 到 $i$，设前 $i$ 个数字中，Alice 有的数字个数为 $a$，Bob 有的个数为 $b$，若 $a\le b$，记 $w=b-a$，那么 Alice 至少会赢 $w$ 次；若 $b\le a$，记 $l=a-b$ ，那么 Alice 至少会输 $l$ 次，对所有的 $w$ 和 $l$ 取 $\max$，分别为 $win$ 和 $loss$，得到 Alice 至少赢 $win$ 次，至少输 $loss$ 次，所以对于一个放置方案，就要保证 $win\le k$ 且 $loss\le n-k$。

把问题放到平面直角坐标系上，我们需要从 $(0,0)$ 走到 $(n,n)$，在处理数字 $i$ 放在哪时，放 A 向上走，放 B 向右走。这样就为得到一条曲线，因为要保证 $win\le k$ 且 $loss\le n-k$，所以这条曲线不能低于 $y=x-k$ 且 不能高于 $y=x+n-k$，所以答案就是 $\frac{C_{2n}^n-C_{2n}^{n-k-1}-C_{2n}^{k-1}}{C_{2n}^n}$，分数取模就是分子乘以分母的逆元。

::::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const long long MOD=998244353;
const long long MAXN=4000105;
long long ans,bos,n,yu[MAXN],inv[MAXN];
long long fast(long long pos,long long x){
	long long ans=1;
	while(x){
		if(x&1)ans=(ans*pos)%MOD;
		pos=(pos*pos)%MOD;
		x>>=1; 
	}
	return ans%MOD;
}
long long c(long long x,long long y){
	if(y<0)return 0;
	long long pos=yu[x];
	pos=pos*inv[y]%MOD;
	pos=pos*inv[x-y]%MOD;
	return pos;
}
int main(){
	scanf("%lld",&n);
	yu[0]=1;
	for(long long i=1;i<=2*n;i++)yu[i]=(yu[i-1]*i)%MOD;
	inv[2*n]=fast(yu[2*n],MOD-2);
	for(long long i=2*n-1;i>=0;i--)inv[i]=inv[i+1]*(i+1)%MOD;
	bos=fast(c(2*n,n),MOD-2);
	for(long long k=0;k<=n;k++){
		ans=(c(2*n,n)-c(2*n,n-k-1)+MOD)%MOD;
		ans=(ans-c(2*n,k-1)+MOD)%MOD;
		ans=ans*bos%MOD;
		printf("%lld\n",ans);
	}
	return 0;
}
```
::::
