## P13445 [GCJ 2009 #3] Alphabetomials

::::info[点击查看题目描述]

定义一个只含有小写字母的字符串 $f=a_1a_2\cdots a_k$ 为一个单项式，对另一个只含有小写字母的字符串 $S$，定义 $f(S) = \prod\limits_{i=1}^k \text{cnt}(S,a_i)$，其中 $\text{cnt}(S,a_i)$ 表示字符 $a_i$ 在 $S$ 中的出现次数。注意，$f$ 中可以有重复字符。$f$ 的长度称为 $f$ 的次数。

若干个单项式 $f_1,f_2,\cdots,f_m$ 之间可以用加号连接，形成多项式 $g$。对只含有小写字母的字符串 $S$，定义 $g(S) = \sum\limits_{i=1}^m f_i(S)$。

现在给定 $n$ 个字符串 $S_1,S_2,\cdots,S_n$ 和一个字符串多项式 $p$。定义 $h(d)$ 为：从 $S_1,S_2,\cdots,S_n$ 中选出 $d$ 个字符串（允许相同）并顺次拼接，得到字符串 $S$，对所有 $n^d$ 种取法，计算 $p(S)$，则 $h(d)$ 就是这些 $p(S)$ 的和。

给定 $k$，我们要输出 $h(1),h(2),\cdots,h(k)$ 的值，对 $10009$ 取模。

多组数据，满足 $T \le 100$，$n \le 100$，$k \le 10$，$p$ 最多由 $5$ 个单项式组成，每个单项式次数最高为 $4$，$S_1,S_2,\cdots,S_n$ 的长度均不超过 $50$。

::::

### 解题思路

首先，既然多项式的值是若干个单项式的和，那么我们可以对每个单项式分别考虑，并将它们的答案求和。

现在考虑求出一个单项式的答案。为方便起见，我们给 $S_1,S_2,\cdots,S_n$ 分别添加一个特殊字符，如果这个单项式的次数小于 $4$，那么就在单项式的后面添上这个特殊字符直到次数达到 $4$。由于固定 $d$ 之后，每一种拼接方式中特殊字符对答案的贡献都是一致的，因此可以很轻松地将这部分多贡献的答案除掉（$10009$ 是质数）。

故只需解决这个单项式次数等于 $4$ 的情况。考察 $f(S) = \prod\limits_{i=1}^4 \text{cnt}(S,a_i)$ 这个式子，会发现它和乘法原理相似。于是我们可以换一种定义 $f(S)$ 的方法：$f(S)$ 为从 $S$ 中分别选一个字符 $a_1,a_2,a_3,a_4$ 的方案数。回到原题，就是有 $d$ 个位置，每个位置需要放一个 $S_1,S_2,\cdots,S_n$ 中的一个字符串，在所有 $n^d$ 中放法中，选一个 $a_1,a_2,a_3,a_4$ 的方案数之和。

换一个枚举顺序，考虑先确定选出的 $a_1,a_2,a_3,a_4$ 是在哪个位置里，然后再考虑哪些字符串放到这个位置才能满足可以选出这些字符。$a_1,a_2,a_3,a_4$ 在哪个位置一共有贝尔数 $B(4)=15$ 中本质不同的情况，枚举完这些情况后，还要做的就是处理出：对 $S_1,S_2,\cdots,S_n$ 中的每个字符串，选出 $f$ 中的一个字符子集的方案数之和。最后统计答案的时候，不要忘记乘上将这些 $a_1,a_2,a_3,a_4$ 所在位置放进 $d$ 个位置里的方案数，以及剩下的普通位置每个位置都可以放 $n$ 个字符串中的一个，还要除以特殊字符造成的额外贡献。

综上，时间复杂度 $O(T \times \text{term}(p) \times (B(\deg(p)) + n \times 2^{\deg(p)} + k))$，其中 $\text{term}(p)$ 为 $p$ 的项数，$\deg(p)$ 为 $p$ 的次数。这点数据范围跑起来毫无压力。

::::info[点击查看代码]

```cpp
#include <bits/stdc++.h>
using namespace std;
const int mod=10009;
void add(int &x,int y){x+=y;if(x>=mod)x-=mod;}
inline int qpow(int x,int y=mod-2,int md=mod)
{
	static int ret;ret=1;
	while(y){if(y&1)ret=ret*x%md;x=x*x%md;y>>=1;}
	return ret;
}
void freopen(string file){freopen((file+".in").c_str(),"r",stdin);freopen((file+".out").c_str(),"w",stdout);}
int n,k,cas,ans[15];
string S,s[105];
int cnt[105][27];
int val[105][16];
int sum[16];
template<int N>
struct Combination
{
	int fac[N+1],inv[N+1];
	Combination(){fac[0]=1;for(int i=1;i<=N;i++)fac[i]=fac[i-1]*i%mod;inv[N]=qpow(fac[N]);for(int i=N-1;i>=0;i--)inv[i]=inv[i+1]*(i+1)%mod;}
	int operator () (int n,int m){return (m<0||m>n)?0:fac[n]*inv[m]%mod*inv[n-m]%mod;}
};
Combination<105> C;
int res[15];
void work(string S)
{
	int num=0;
	while(S.size()<4) S+="{",num++;
	memset(val,0,sizeof(val));
	memset(res,0,sizeof(res));
	memset(sum,0,sizeof(sum));
	for(int i=1;i<=n;i++) for(int j=0;j<16;j++)
	{
		val[i][j]=1;
		for(int k=0;k<4;k++) if(j>>k&1) val[i][j]=val[i][j]*cnt[i][S[k]-'a']%mod;
		add(sum[j],val[i][j]);
	}
	// 枚举这些字符可能出现在哪些位置里，相同的位置用相同的数字表示。等价类个数是贝尔数量级
	int v1111=sum[15];
	int v1112=sum[7]*sum[8]%mod;
	int v1121=sum[11]*sum[4]%mod;
	int v1211=sum[13]*sum[2]%mod;
	int v2111=sum[14]*sum[1]%mod;
	int v1122=sum[3]*sum[12]%mod;
	int v1212=sum[5]*sum[10]%mod;
	int v1221=sum[9]*sum[6]%mod;
	int v1123=sum[3]*sum[4]%mod*sum[8]%mod;
	int v1213=sum[5]*sum[2]%mod*sum[8]%mod;
	int v1231=sum[9]*sum[2]%mod*sum[4]%mod;
	int v2113=sum[6]*sum[1]%mod*sum[8]%mod;
	int v2131=sum[10]*sum[1]%mod*sum[4]%mod;
	int v2311=sum[12]*sum[1]%mod*sum[2]%mod;
	int v1234=sum[1]*sum[2]%mod*sum[4]%mod*sum[8]%mod;
	for(int i=1;i<=k;i++)
	{
		if(i>=1) add(res[i],C(i,1)%mod*C.fac[1]%mod*qpow(n,i-1)%mod*v1111%mod);
		if(i>=2) add(res[i],C(i,2)%mod*C.fac[2]%mod*qpow(n,i-2)%mod*(v1112+v1121+v1211+v2111+v1122+v1212+v1221)%mod);
		if(i>=3) add(res[i],C(i,3)%mod*C.fac[3]%mod*qpow(n,i-3)%mod*(v1123+v1213+v1231+v2113+v2131+v2311)%mod);
		if(i>=4) add(res[i],C(i,4)%mod*C.fac[4]%mod*qpow(n,i-4)%mod*v1234%mod);
	}
	for(int i=1;i<=k;i++) add(ans[i],res[i]*qpow(qpow(i,num))%mod);
}
void solve()
{
	memset(ans,0,sizeof(ans));
	memset(cnt,0,sizeof(cnt));
	cin>>S>>k>>n;S+="+";
	for(int i=1;i<=n;i++)
	{
		cin>>s[i];s[i]+="{";
		for(char c:s[i]) cnt[i][c-'a']++;
	}
	string tmp="";
	for(char c:S)
	{
		if(c=='+') work(tmp),tmp="";
		else tmp+=c;
	}
	printf("Case #%d:",++cas);
	for(int i=1;i<=k;i++) printf(" %d",ans[i]);
	printf("\n");
}
int main()
{
	int t;
	cin>>t;
	while(t--) solve();
}
```

::::
