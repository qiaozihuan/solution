校内模拟赛的 T4 赛时只想出来逆元，离正解还有很远，花了好久研读和我思路接近的这篇文章：[Link](https://www.luogu.com.cn/article/ylefo9ms)。

来写一篇我认为比较好懂的仅仅需要一点思维和数学能力就能看懂的题解。

前置知识：能做绿色 DP 的 DP 设计及优化能力，浅显的逆元知识和简单哈希知识。

### 思路

简化题意：给定 $T$ 组数据。对于第 $i$ 组数据：给定一个十进制字符串 $S_i$ 和一个正整数 $D$，求将其划分为若干段，使得划分后的字符串**相邻两段**至少有 $1$ 段为 $D$ 的倍数的方案数，结果对 $10^9+7$ 取模。

很容易就能看出 DP，既然是相邻两段，并不是每一段，就设计 DP 状态为 $dp_{i,2}$ 表示为当前考虑到最后一位为 $i$，第 $i$ 位所属的段是否为 $D$ 的倍数。

我们想的肯定是当前这一位如何接上前面的段或者单开一段，事实上，单开一段在最终代码中并不需要特判。

设当前第 $i$ 位，枚举 $j$，$1 \le j \le i$，用 $x$ 表示这一段的十进制数值。那么：

- 若 $x \equiv 0 \pmod D$，则令 $dp_{i,1} \gets dp_{i,1}+dp_{j,0}+dp_{j,1}$。
- 否则，令 $dp_{i,0} \gets dp_{i,0}+dp_{j,1}$。

初始状态：$dp_{0,1}=1$，答案就是 $dp_{len,0}+dp_{len,1}$。

现在的瓶颈是如何判断当前这一位是否为 $D$ 的倍数和枚举 $j$。可能有人会想到用快速幂然后用函数转成字符串比较，可是这样的时间复杂度肯定是无法接受的。

转化一下条件，设当前第 $i$ 位，往前面找能继承的状态考虑到第 $j$ 位，用 $v_{j,i}$ 表示这一段的十进制数值，是 $D$ 的倍数代表 $v_{j,i} \equiv 0 \pmod D$。看到这个式子是不是感觉很熟悉，但是我们又很难处理。

引入一个 $pre_i$ 表示 $s_1$ 到 $s_i$ 的十进制值对 $D$ 取模的结果。

那么一开始那个同余式可以转化为 

$$
pre_i-pre_j \times 10^{i-j} \equiv 0 \pmod D
$$

移项得：

$$
pre_i \equiv pre_j \times 10^{i-j} \pmod D
$$

我们想把 $10^{i-j}$ 拆开，但是 $10$ 在模 $D$ 意义下不一定有逆元，没有逆元我们就无法把 $i$ 和 $j$ 拆开。

可能你会有疑问？拆开之后能干什么？如果 $10$ 在模 $D$ 意义下有逆元，就可以把原式变为 $pre_i \times 10^{-i} \equiv pre_j \times 10^{-j} \pmod D$。左右两边的形式相同，就可以直接用逆元和哈希用简单的判断来找到可继承的 $j$。

具体地，设 $h_i=pre_i \times 10^{-i} \bmod D$。

那么我们只要知道有多少个 $j$ 满足 $h_i=h_j$ 就能快速转移，这个很简单地用桶来维护，非常简单。

理想终究是只是理想。这种情况只能处理有逆元的情况，没有逆元的时候，我们该怎么办？$D$ 有逆元的必要条件是 $D$ 不含 $2,5$ 因子。那我们是不是就只要将 $2,5$ 的因子除掉，剩下的数我们令其为 $M$，那么 $M$ 就有逆元，这样的话判断就十分方便。

于是我们第一步就是就是把 $D$ 的 $2,5$ 因子除掉，用一个 $P=2^k \times 5^t$，剩下的部分就是 $M$。

于是判断是否能被 $D$ 整除就变成能否被 $P$ 整除同时被 $M$ 整除。$M$ 说过了，用哈希和桶，关键在于 $P$ 如何判断？

$P=2^a \times 5^b$，而 $10^k=2^k \times 5^k$。设 $K=\max(a,b)$，那么如果子串的长度 $L \ge K$，那么 $10^L$ 包含 $2^a$ 和 $5^b$，即包含 $P$ 这个因子。

结论：把一个长度 $L \ge K$ 的字串划分，这整个字串能否被 $P$ 整除，只跟最后的 $K$ 位有关，因为前面的 $L-K$ 位有权重 $10^{L-K}$，而 $K$ 的范围因为跟 $a,b$ 有关就是 $2,5$ 的指数，最多就是 $20$。

于是对 $P$ 判断就很简单了，就没什么难点了。

哈希判断的是能否被 $M$ 整除，而最后 $20$ 位是能否被 $D$ 整除，但是如果最后一段不是 $D$ 的倍数，即 $dp_{i,0}$，要考虑是两个都不满足还是只满足一个。

我们可以一开始暴力枚举末尾 $20$ 位的时候，直接判断能否被 $D$ 整除，能就转移，然后往左边拓展 $1$ 位，求出该段对 $D$ 取模的余数和对 $P$ 取模的余数，但是是 $P$ 的倍数被是 $D$ 的倍数完全包含，所以不会出错。

枚举完 $20$ 位后，得到的对 $P$ 取模的余数如果为 $0$，代表这往前继承长段时只需要考虑 $M$，这个用桶维护搞一搞即可。

注意：

- $M$ 不一定是质数，所以只能用 exgcd 来求逆元。
- 用哈希和预处理 $10$ 的幂注意是在 $P$ 还是 $D$ 的意义下。

::::success[正确代码]
```
#include<bits/stdc++.h>
#define int long long
#define inf 0x3f3f3f3f3f3f3f3f
using namespace std;

const int maxn=1e5+5;
const int mod=1e9+7;

int T,len;
int d,tmpd,p,M,dp[maxn][2];
int Hash[maxn],pow_10[maxn],pw[maxn];
int inv,calc[maxn*10][2];
int tot;
string s;

void exgcd(int &x,int &y,int a,int b) {
	
	if(b==0) {
		
		x=1,y=0;
		return;
	}
	exgcd(y,x,b,a%b);
	y-=a/b*x;
}

void init() {
	
	pow_10[0]=1%tmpd;
	for(int i=1;i<=len;i++) 
		pow_10[i]=pow_10[i-1]*10%tmpd;
	pw[0]=1%p;
	for(int i=1;i<=len;i++)
		pw[i]=pw[i-1]*10%p;
	if(M>1) {		
		int tmp;
		exgcd(inv,tmp,10,M);
	}else inv=0;
	return;
}

void WorkHash() {
	
	Hash[0]=0;
	for(int i=1;i<=len;i++)
		Hash[i]=(Hash[i-1]*10+(s[i]-'0'))%M;
	int pwinv=1;
	for(int i=1;i<=len;i++) {
		
		if(M>1) inv=(inv%M+M)%M,pwinv=pwinv*inv%M;
		Hash[i]=Hash[i]*pwinv%M;
	}
	return;
}

int solve() {
	
	memset(calc,0,sizeof(calc));
	tmpd=tot=0;
	cin>>s>>d;
	s=" "+s;
	tmpd=d;
	len=s.size()-1;
	p=1;//只有2和5的因子
	
	while(d%2==0) d/=2,p*=2;
	while(d%5==0) d/=5,p*=5;
	
	M=d;//无2和5的因子
	init();
	WorkHash();
	
	for(int i=1;i<=len;i++) dp[i][0]=dp[i][1]=0;
	dp[0][1]=1;
	
	for(int i=1;i<=len;i++) {
		
		int sum=(s[i]-'0')%tmpd,sump=(s[i]-'0')%p;
		
		for(int j=i-1;j>=max(i-20,0ll);j--) {
			
			if(sum==0) {//最后20位直接判断整除d
				
				dp[i][1]=(dp[i][1]+dp[j][0])%mod;
				dp[i][1]=(dp[i][1]+dp[j][1])%mod;
			}
			else {
				dp[i][0]=(dp[i][0]+dp[j][1])%mod;
			}
			
			if(j>0) {//往前拓展1位，继续求余数
				
				sum=(sum+pow_10[i-j]*(s[j]-'0'))%tmpd;
				sump=(sump+pw[i-j]*(s[j]-'0'))%p;
			}
		}
		
		if(i-21>=0) {//判断，避免减出负数
			
			int pos=Hash[i-21];
			calc[pos][0]=(calc[pos][0]+dp[i-21][0])%mod;
			calc[pos][1]=(calc[pos][1]+dp[i-21][1])%mod;
			tot=(tot+dp[i-21][1])%mod;//统计所有距离当前为至少为21的位置j的dp[j][1]的和，方便后面的dp[i][0]计算
		}
		
		if(sump==0) {//整个串能被P整除
			
			dp[i][1]=(dp[i][1]+calc[Hash[i]][0])%mod;
			dp[i][1]=(dp[i][1]+calc[Hash[i]][1])%mod;
			dp[i][0]=(dp[i][0]+(tot-calc[Hash[i]][1])%mod+mod)%mod;//这一段不是D的倍数，代表整个串不能被M整除，就是贡献没有calc[Hash[i]][1]这一段
		}
		else dp[i][0]=(dp[i][0]+tot)%mod;
		
	}
	return (dp[len][0]+dp[len][1])%mod;//最后一段是+最后一段不是
}
signed main() {
	
	cin>>T;
	for(int i=1;i<=T;i++) {
		
		printf("Case #%lld: %lld\n",i,solve());
	}
	return 0;
}
```
::::

校内模拟赛好恶心。
