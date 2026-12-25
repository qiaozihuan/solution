## 做法

首先考虑这个权值什么时候最小。

+ 若存在 $c_i=1$，那么把这个数放到开头，权值可以取到 $0$。
+ 若 $k=1$，权值只能取 $n-1$。
+ 对于上述两中情况外的一般情况，我们可以使得权值等于 $1$。

简单解释一下，考虑现在把一个数 $x$ 放在第一个，然后把另一个数 $y$ 放在第二个。只需要保证后边的数不出现 $\overline{xy}$ 这种结构，这是能轻易做到的。

现在考虑计数，我们枚举第一个数 $x$ 和第二个数 $y$。对于 $x$ 和 $y$ 以外的数我们先看作是一样的，共有 $n'=n-c_x-c_y$ 个。

现在我们把剩余的 $c_x-1$ 个 $x$ 和 $c_y-1$ 个 $y$ 插到 $n'+1$ 个空里。我们先插 $x$，这个时候可以随便插，然后插 $y$，这个时候不能随便插，它不能插在 $x$ 的后面。然后我们发现 $y$ 可选择的空和 $x$ 是相同的，所以这一部分的方案数就是：

$$\dbinom{n'+c_x-1}{c_x-1}\times\dbinom{n'+c_y-1}{c_y-1}$$

::::info[提示]

有 $n$ 个相同球，放进 $m$ 个不同盒子里，盒子可空，方案数是：

$$\dbinom{n+m-1}{n}$$

解释：现在 $m$ 个盒子变成 $m-1$ 个隔板，所以就是把 $m-1$ 个隔板和 $n$ 个球排成一排的方案数，也就是 $n+m-1$ 个位置里面选 $n$ 个放球，剩下的放隔板。
::::

现在考虑这 $n'$ 个数排列的方案数，如果所有这 $n$ 个数（包括 $x$ 和 $y$）排成一排，那么方案数是：

$$\dfrac{n!}{\Pi_{i=1}^{k} c_i!}$$

解释：分子是 $n$ 的全排列，然后每种数之间不做区分，所以对于每个种类 $i$，要除以 $c_i!$。

我们预处理上式的分母，但是算这 $n'$ 个数的方案数时不包括 $c_x!$ 和 $c_y!$，再乘上它们就行了。

预处理 $\Pi_{i=1}^{k} c_i!$ 这个东西的逆元记为 $I$，这 $n'$ 个数排列的方案数就是：

$$n'!\times I\times c_x!\times c_y!$$

---

还有另外一种情况，就是第一个数和第二个数相等，这个情况比较好处理，只要后面不出现连续的 $x$ 即可。

假设剩余的数 $n'=n-c_x$。把种类 $x$ 剩余的 $c_x-2$ 个数插到空里，这个时候 $x$ 不能连续，所以每一个空只能放一个，而且头上的空不能放，否则会和一开始的两个 $x$ 连起来。此时方案数是 $\dbinom{n'}{c_x-2}$，然后还需要乘上剩余的 $n'$ 个数，这一部分的方案数是 $n'!\times I\times c_x!$。

---

我们发现直接枚举前两个数会超时。但是其实只要 $c_x$ 和 $c_y$ 确定了，方案数就确定了，由于 $n=\sum c_i\le 10^7$，所以不同的 $c_i$ 的值肯定不多。注意到 $1+2+...+5000>10^7$，所以 $c_i$ 不同的值不会超过 $5000$ 个。

接下来就简单了，先统计每种 $c_i$ 出现次数 $cnt_{c_i}$，然后计算方案数的时候乘以一个系数就行了。

具体来说：

+ 对于开头是 $c_x$ 和 $c_y$ 的情况，如果 $c_x \ne c_y$ 则系数是 $cnt_{c_x}\times cnt_{c_y}$。如果 $c_x = c_y$ 则系数是 $cnt_{c_x}\times (cnt_{c_x}-1)$，因为此时 $x$ 和 $y$ 不能相等。

+ 对于开头是两个 $c_x$ 的情况，系数就是 $cnt_{c_x}$。

## 代码
直接放赛时代码吧。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=10000005,mod=998244353;
int n,k,c[200005],ans;
int fac[N],inv[N];
int ksm(int a,int b) {
	int res=1;
	while(b) {
		if(b&1) res=res*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return res;
}
int C(int n,int m) {
	return fac[n]*inv[m]%mod*inv[n-m]%mod;
}
int tot;//出现了多少种c
unordered_map<int,int>mp;
int cnt[10005];//第i种c出现次数
int a[10005];//第i中c具体是多少
int solve() {
	memset(a,0,sizeof a);
	memset(cnt,0,sizeof cnt);
	ans=n=tot=0,mp.clear();
	cin>>k;
	int I=1,fl=0;
	for(int i=1; i<=k; ++i) {
		cin>>c[i];
		n+=c[i];
		I=I*ksm(fac[c[i]],mod-2)%mod;
		if(c[i]==1) ++fl;
	}
	if(k==1) return 1;
	if(fl) return fl*fac[n-1]%mod*I%mod;
	for(int i=1; i<=k; ++i) {
		if(!mp[c[i]]) mp[c[i]]=(++tot),a[tot]=c[i];
		++cnt[mp[c[i]]];
	}
//	cout<<n<<"\n";
	for(int i=1; i<=tot; ++i) {
		int x=a[i];
		for(int j=1; j<=tot; ++j) {
			int y=a[j];
			int nn=n-x-y,ccnt;
			if(i==j&&cnt[i]==1) continue;
			if(i==j) ccnt=cnt[i]*(cnt[i]-1)%mod;
			else ccnt=cnt[i]*cnt[j]%mod;
			int tmp=C(nn+x-1,x-1)*C(nn+y-1,y-1)%mod*fac[nn]%mod*I%mod*fac[x]%mod*fac[y]%mod;
//			cout<<x<<" "<<y<<": "<<tmp<<" * "<<ccnt<<"\n";
			ans=(ans+tmp*ccnt%mod)%mod;
		}
		if(x>=2) {
			int nn=n-x;
			if(nn>=x-2) {
				int tmp=C(nn,x-2)*fac[nn]%mod*I%mod*fac[x]%mod;
//				cout<<x<<":"<<tmp<<" * "<<cnt[i]<<"\n";
				ans=(ans+tmp*cnt[i]%mod)%mod;
			}
		}
	}
	return ans;
}
/*
1 3 2 3 2

*/
signed main() {
	fac[0]=1;
	for(int i=1; i<N; ++i) fac[i]=fac[i-1]*i%mod;
	inv[N-1]=ksm(fac[N-1],mod-2);
	for(int i=N-2; i>=0; --i) inv[i]=inv[i+1]*(i+1)%mod;
	std::ios::sync_with_stdio(0),cin.tie(0);
	int T=1;
	cin>>T;
//	T=1;
	while(T--)cout<<solve()<<"\n";
	return 0;
}
```

## 后记

当时打开这道题目的题解区，看到的题解都感觉很复杂，于是我想要尝试写一篇最直接、最不绕弯、最实在的题解。然而写着写着发现想把所有东西解释清楚挺困难的……真的挺困难的。
