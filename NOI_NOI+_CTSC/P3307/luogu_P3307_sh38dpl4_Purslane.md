# Solution

可能是为数不多的自己做出来的黑题吧。

不过这道题没啥难度，恶心在于多合一。 /tuu

## Step 1

首先考虑计算有多少种符合条件的珠子。我们要人工除序，所以也就是求

$$\sum_{i=1}^a \sum_{j=i}^a \sum_{k=j}^a [(i,j,k)=1]$$

我们用莫比乌斯反演拆开得到

$$\sum_{d=1}^a \mu(d) \sum_{i=1}^{\lfloor \frac{a}{d} \rfloor} \sum_{j=i}^{\lfloor \frac{a}{d} \rfloor} \sum_{k=j}^{\lfloor \frac{a}{d} \rfloor} 1$$

后面这个东西又可以写作（令 $h = \lfloor \frac{a}{d} \rfloor$）

$$\sum_{i=1}^h \sum_{j=1}^i \sum_{k=1}^j 1$$

然后逐个计算求和号，最终答案是 $\frac{h(h+1)(h+2)}{6}$。于是可以线性筛预处理，用整除分块算出来。我们把答案记为 $cnt$。

## Step 2

考虑使用 Burnside 引理。首先看看是否满足使用条件。置换只有旋转，那么他们显然构成了一个群；如果一种染色方法合法，那么转一转肯定也合法，因此满足映射在置换作用下封闭。因此可以使用 Burnside 引理。

考虑设置换 $g$ 的不动点个数为 $s(g)$。我们发现，事实上相当于求长度为 $(n,dpos(g))$ 的相邻不相同的环的个数。（$dpos$ 表示旋转移动的长度）。

因此最终答案是

$$\frac{1}{n}\sum_{i=1}^n f((n,i))$$

其中 $f(x)$ 就是长度为 $x$ 的环的没有任何要求的答案。

显然你不能枚举 $i$。考虑记录每个 $(n,i)$ 被计算了多少次。那么求和部分可以化简为

$$\sum_{d|n} f(d) \varphi(\frac{n}{d})$$

我们可以预处理 $n$ 的质因数，在枚举 $n$ 所有的因子的同时完成 $\varphi$ 的计算。复杂度为 $O(d(n))$，肯定在范围内（查表知在题目条件下这个量级是十万）。

## Step 3

考虑计算 $f(len)$。假设我们钦定了第一个位置的颜色，有 $cnt$ 种方案。但是我们想要最后一个数不是我们开始的第一种。

因此来一个二元递推。设 $\alpha_n$ 表示填到第 $n$ 个珠子，它和第一个珠子一样的方案数，$\beta_n$ 表示和第一个珠子不一样的方案数。刚开始 $\alpha_1=cnt$，$\beta_1=0$。容易写出递推式：

$$\alpha_{n+1}=\beta_n$$
$$\beta_{n+1}=(cnt-1)\alpha_{n}+(cnt-2)\beta_n$$

我们想要求解 $\beta$，因此带换一下得到

$$\beta_{n+1}=(cnt-1)\beta_{n-1}+(cnt-2)\beta_n$$

特征方程为 $x^2-(cnt-2)x+(1-cnt)=0$。两个根分别为 $-1$ 和 $cnt-1$。把前两个数带进去，得到

$$\beta_n=(cnt-1)(-1)^n+(cnt-1)^n$$

感觉做完了。

## Step 4

你发现自己喜提 91 分。因为这种 $n$ 大于模数的题目要小心。因此有可能 $(10^9+7)|n$。这时候我们发现不存在逆元！就不能把除掉。

不过问题不大。我们发现 $n$ 里面顶多含有一个模数。所以你求出答案对于 $(10^9+7)^2$ 取模的值，如果 $n$ 是模数的倍数让二者同时除以模数即可。

总体复杂度大概是 $O(A)-O(\sqrt A \log A+d(n)\log n \log A)$。那么多老哥的原因是防止溢出用了龟速乘。

写的可能有点民科，见谅。

代码：
```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e7+10,MODD=1000000000+7,MOD=1ll*(1000000000+7)*(1000000000+7);
int T,n,a,ans,_6;
int mu[MAXN];
bool flg[MAXN];
int mod(int x) {
	if(x<0) x=x+MOD;
	return (x>=MOD)?x-MOD:x;	
}
int Mul(int a,int b) {
	b%=MOD,b=mod(b),a%=MOD,a=mod(a);
	int res=0;
	while(b) {
		if(b&1) res=mod(res+a);
		a=mod(a+a),b>>=1;
	}
	return res;
}
int qpow(int base,int p) {
	int ans=1;
	while(p) {
		if(p&1) ans=Mul(ans,base);
		base=Mul(base,base),p>>=1;
	}
	return ans;
}
int Qpow(int base,int p) {
	int ans=1;
	while(p) {
		if(p&1) ans=ans*base%MODD;
		base=base*base%MODD,p>>=1;
	}
	return ans;
}
vector<int> pr;
void init(int Mx) {
	mu[1]=1;
	ffor(i,2,Mx) {
		if(!flg[i]) pr.push_back(i),mu[i]=-1;
		for(auto v:pr) {
			if(i*v>Mx) break;
			flg[i*v]=1;
			if(i%v==0) {mu[i*v]=0;break;}
			mu[i*v]=-mu[i];	
		}
	}
	ffor(i,2,Mx) mu[i]+=mu[i-1];
	return ;
}
vector<pair<int,int>> zys;
void solve(int dep,int d,int phi,int n,int cnt) {
	if(dep==zys.size()) {
		int res=0;
		if((n/d)%2) res=1-cnt; else res=cnt-1;
		res+=qpow(cnt-1,n/d),res%=MOD;
		ans=(ans+Mul(phi%MOD,res))%MOD;
		return ;
	}
	int mul=1;
	ffor(i,0,zys[dep].second) {
		if(i==0) solve(dep+1,d,phi,n,cnt);
		else solve(dep+1,d*mul,phi*mul/zys[dep].first*(zys[dep].first-1),n,cnt);
		mul*=zys[dep].first;	
	}
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T; init(10000000); _6=qpow(6,MODD*(MODD-1)-1);
	while(T--) {
		cin>>n>>a;
		int cnt=0;
		int l=1;
		while(l<=a) {
			int r=a/(a/l),v=a/l;
			cnt=cnt+Mul(Mul(Mul(Mul(v,v+1),v+2),_6),mu[r]-mu[l-1]),cnt%=MOD;
			l=r+1;
		}
		cnt%=MOD,cnt+=MOD,cnt%=MOD;
		if(n==1) {cout<<cnt<<'\n'; continue;}
		if(a==1) {cout<<0<<'\n'; continue;}
		int N=n; zys.clear();
		for(auto v:pr) if(n%v==0) {
			int cnt=0;
			while(n%v==0) n/=v,cnt++;
			zys.push_back({v,cnt});
		}
		if(n!=1) zys.push_back({n,1}); n=N;
		ans=0;
		solve(0,1,1,n,cnt);
		if(n%MODD) ans%=MODD,ans*=Qpow(n%MODD,MODD-2),ans%=MODD,ans+=MODD,ans%=MODD,cout<<ans<<'\n';
		else ans/=MODD,n/=MODD,ans%=MODD,ans*=Qpow(n%MODD,MODD-2),ans%=MODD,ans+=MODD,ans%=MODD,cout<<ans<<'\n';
	}
	return 0;
}
```
