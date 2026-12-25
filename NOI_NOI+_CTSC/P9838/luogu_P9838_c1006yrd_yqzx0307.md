# 有意义的思路

## 小数据

 很明显啊，这个 **总优美度** 的定义非常的 **不优美**。为了 **优美** 起见，我们把 **总优美度** 的定义式推成更  **优美** 的形式。

 已有：

 $$
 S=\sum_{l=1}^{n} \sum_{r=l}^{n} \sum_{i=l}^r f(p_i)
 $$

 观察每一个 $f(p_i)$ 的贡献。当且仅当 $l \le i$ 且 $r \ge i$ 时有一个贡献，所以就可以转化为枚举所有每一个下标 $i$：

 $$
 S=\sum_{i=1}^n i\times (n-i+1)\times f(p_i)
 $$

这样就能轻松打出 $O(n! \cdot n)$  的暴力。

## 大数据

然后可以想想怎么做 $k=1$ 的情况了。虽然题目里没有，但确实很好想啊。由于可以打乱 $p$ 数组，所以也相当于可以打乱 $f(p)$。套上我们熟知的排序不等式：

$$
\sum_{i=1}^na_i b_i(\text{逆序}) \le\sum_{i=1}^na_ib_i(\text{乱序})
$$

所以收集所有的 $f(p)$ 和 $i\times (n-i+1)$，一个顺序排，一个逆序排，两两相乘。

非常聪明的选手猜了一下由于状态是 $n!$ 的，$f(p)$ 的取值范围又很小，所以第 $k$ 小大概率就是最小值，再配合爆搜，拿下了 $52$ 分。

![](https://cdn.luogu.com.cn/upload/image_hosting/7slol0zv.png)

事实上，当 $n \ge 29$ 时，这么做就是对的。

但是由于 $n$ 是可以非常大的没所以这样 $O(n \log n)$ 的做法还是不现实。

你说的对，但是 $\log_2 n$ 最多大概也就 $60$，所以枚举二进制为就可以求出 $f(p)$ 的值的个数。而又有：

$$
\begin{aligned}
&\sum_{i=1}^n i\times(n-i+1)\\
=&\sum_{i=1}^n (i \cdot n-i^2+i)\\
=&\frac{n^2(n+1)}{2}-\frac{n(n+1)(2n+1)}{6}+\frac{n(n+1)}{2}
\end{aligned}
$$

所以很轻松就得到了 $O(\log n)$ 的做法。

## 中数据

现在就只有捆绑测试点 $2$ 没解决了。

要知道，$\lceil\log_2 28\rceil=5$，所以不妨还是从这里入手，做一个 dp。

这个状态定义也是极其诡异：$dp_{a,b,c,d,e,s}$ 表示前 $m=a+b+c+d+e$ 个元素中，$f(p)$ 的值中 $1,2,3,4,5$ 分别有 $a,b,c,d,e$ 个，且优美度为 $s$ 的方案数。 故只需要找到最小的 $i$ 满足：$\sum\limits_{j=1}^i \ge k$，那么这个 $i$ 就是答案。

我们设 $c_i$ 表示 $f(p)$ 构成的序列中数字 $i$ 的数量，推出状态转移方程：

$$
\begin{aligned}
&dp_{a,b,c,d,e,s}\\
=&dp_{a-1,b,c,d,e,s-\,\,m(n-m+1)}\times (c_1-a+1)+\\
&dp_{a,b-1,c,d,e,s-2m(n-m+1)}\times (c_2-b+1)+\\
&dp_{a,b,c-1,d,e,s-3m(n-m+1)}\times (c_3-c+1)+\\
&dp_{a,b,c,d-1,e,s-4m(n-m+1)}\times (c_4-d+1)+\\
&dp_{a,b,c,d,e-1,s-5m(n-m+1)}\times (c_5-e+1)
\end{aligned}
$$

然后你也可以把爆搜换了。

# code

::::success[学会就补药打开]
```cpp
//#pragma GCC optimize("-Ofast,unroll-loops")
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define freopen memset
#define break continue
#define void int
constexpr void maxm=25005;
constexpr void mod=998244353;
constexpr void INF=(LLONG_MAX>>1)-1ll;
void inv2,inv6;
void qpow(void base,void exp)
{
	base%=mod;
	void res=1;
	while(exp)
	{
		if(exp&1)
		{
			res*=base;
			res%=mod;
		}
		base*=base;
		base%=mod;
		exp>>=1;
	}
	return res;
}
void q,n,k;
void cnt[6];
void coef[30];
void dp[2][8][5][3][2][maxm];
#define QuicklyRead(x) printf("%lld\n",x)
void P(void t){
	void m=t>>1,r=t&1;
        void g1=(n+1)%mod*(m%mod)%mod*((m+1)%mod)%mod*inv2%mod;
            void g2=m%mod*((m+1)%mod)%mod*((2*m+1)%mod)%mod*inv6%mod;
        void res=2*((g1-g2+mod)%mod)%mod;
        if(r)
            res=(res+(m+1)%mod*((n-m)%mod))%mod;
        return res;}
        #undef void
        void solve_big(){
            inv2=qpow(2ll,mod-2),inv6=qpow(6ll,mod-2);
            #define void int
            void ans=0,pos=0;
            for(void bit=60;bit>=1;--bit)
	{
		void c=(n>>(bit-1))-(n>>bit);if(!c){break;}
		ans=(ans+bit*((P(pos+c)-P(pos)+mod)%mod))%mod;
		pos+=c;
		#undef void
	}
	QuicklyRead(ans);
}
void solve_dp(){
    #define void int
	for(void v=1;v<=5;++v)cnt[v]=n/(1ll<<(v-1))-n/(1ll<<v);
	for(void m=1;m<=n;++m)coef[m]=m*(n-m+1);
	for(void aaaaaaaaaaa=0;aaaaaaaaaaa<=cnt[1];++aaaaaaaaaaa){void cur=aaaaaaaaaaa&1,prv=cur^1;freopen(dp[cur],0,sizeof(dp[cur]));for(void b=0;b<=cnt[2];++b){for(void c=0;c<=cnt[3];++c){for(void d=0;d<=cnt[4];++d){for(void e=0;e<=cnt[5];++e){
    void m=aaaaaaaaaaa+b+c+d+e;
    if(!m){dp[cur][0][0][0][0][0]=1ll;break;}
        void cm=coef[m];
        for(void s=0;s<maxm;++s){
            __int128 val=0;
            if(aaaaaaaaaaa>0&&s>=cm)val+=(__int128)dp[prv][b][c][d][e][s-cm]*(cnt[1]-aaaaaaaaaaa+1);
    if(b>0&&s>=2*cm)val+=(__int128)dp[cur][b-1][c][d][e][s-2*cm]*(cnt[2]-b+1);
			if(c>0&&s>=3*cm)val+=(__int128)dp[cur][b][c-1][d][e][s-3*cm]*(cnt[3]-c+1);
        if(d>0&&s>=4*cm)val+=(__int128)dp[cur][b][c][d-1][e][s-4*cm]*(cnt[4]-d+1);
                if(e>0&&s>=5*cm)val+=(__int128)dp[cur][b][c][d][e-1][s-5*cm]*(cnt[5]-e+1);
            dp[cur][b][c][d][e][s]=val>INF?INF:(void)val;}}}}}}
	void cur=cnt[1]&1,now=0ll;
	void A=cnt[1],B=cnt[2],C=cnt[3],D=cnt[4],E=cnt[5];
	for(void s=0;s<maxm;++s){
		now+=dp[cur][B][C][D][E][s];
		if(now>=k){
			QuicklyRead(s%mod);
			return;}}}
			#define read(x) scanf("%lld",&x)
			#define write(x) scanf("%lld",&x)
			#undef freopen
signed main()
{
#ifdef qbu
freopen("a.in","r",stdin);
freopen("a.out","w",stdout);
#endif

#ifdef qqr
freopen("a.in","r",stdin);
freopen("a.out","w",stdout);
#endif

read(q);
while(q--)
{
write(n);
write(k);
if(n<=28)
solve_dp();
else
solve_big();
}
return 0;
}
::::
