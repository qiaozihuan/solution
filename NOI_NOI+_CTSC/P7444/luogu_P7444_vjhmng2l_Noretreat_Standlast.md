简单题，但是卡常，困难题。

以下记原数组为 $p$，输入数组为 $a$。

首先我们考虑对输入的 $a$ 数组进行一次后缀和，记后缀和数组为 $num$，那么我们发现，$num_i$ 表示满足 $mex(p_l,p_{l+1},\dots,p_r) \ge i$ 的对 $(l,r)$ 的数量，也就是满足 $0$ 到 $i-1$ 都出现了的区间数量。

这个值等价于我们将 $0$ 到 $i-1$ 依次插入，假设最左边的数在 $L$ 出现，最右边在 $R$ 出现，那么这个值就是 $L \times (n-R+1)$。

这个乘积式给了我们两个启发：

设 $dp_{i,l,r}$ 表示你插入了 $i$ 以及之前的数，在序列中最左边一个数是 $l$，最右边一个数是 $r$。

1. 一个 $l$ 对应一个 $r$，所以我们可以把状态改成 $dp_{i,l}$，表示插入 $i$ 个数，左端点为 $l$。

2. 对于一个 $i$ 来说，它合法的 $l$ 必须是 $num_{i+1}$ 的因数，并且 $l$ 和 $n-r+1$ 中至少有一个是 $num_{i+2}$ 的因数，原因是你加入一个数至多只会动 $l,r$ 中的一个。

我们来分析一下 2. 中合法的 $l$ 的个数，不妨假设相同的那个是 $l$，那么必须满足 $l\mid a_i$，也就是说只有 $d(a_i)$ 个 $l$，其中 $d$ 表示约数个数。而我们知道，$\sum\limits_{i=1}^{n} a_i = \frac{n\times(n+1)}{2}$，且 $d(a_i)$ 是 $\sqrt a_i$ 级别的，可以推出所有 $d(a_i)$ 之和是 $O(n \times \sqrt n)$ 级别的。

我们写出我们的第一发代码，提交，80pts！

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace __gnu_pbds;
using namespace std;
#define ll long long
const ll mod=998244353;
ll n,a[500005];
long long num[500005];
gp_hash_table<int,int> dp[2];
void help(int &x){(x>=mod?x-=mod:x=x);return;}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(ll i=0; i<n; i++) cin>>a[i],num[i]=a[i];
	a[n]=num[n]=1;
	for(ll i=n-1; i>=0; i--) num[i]+=num[i+1];
	for(ll i=1; i<=n; i++) if(1ll*i*(n-i+1)==num[1]) dp[0][i]=1;
	for(ll i=0; i<n; i++){
		for(auto p:dp[i&1]){
			ll l=p.first,r=n-num[i+1]/l+1;
			if(a[i+1]==0) help(dp[i+1&1][l]+=1ll*p.second*(r-l+1-(i+1))%mod);
			else{
				if(a[i+1]%l==0&&n-num[i+2]/l+1>=1) help(dp[i+1&1][l]+=p.second);
				if(a[i+1]%(n-r+1)==0&&num[i+2]/(n-r+1)<=n) help(dp[i+1&1][l-a[i+1]/(n-r+1)]+=p.second);
			}
		}//有两种方式计算 r，一种用 sum，一种用 a，我这里有混用
		dp[i&1].clear();
	}
	cout<<dp[n&1][1];
	return 0;
}
```

## 卡常

现在来到了最难受的卡常部分！

首先，我们把 gp_hash_table 换成 vector 记录下标，再加上一个 bool 数组记录是否出现过。并删除 dill，加上快读，加上取模优化为 if 和 减，加上 register，我们发现依旧是 80pts！

然后我们把 vector 换成常规数组，我们发现跑出来不超过 $1.2$ 秒了，但依旧跑不过去！

然后我们惊喜地发现，我们每次清空 dp 值太没道理了！我们选择在加入一个数的时候才清空 dp，这样我们还能省掉一次取模（因为 0 加上某个数肯定是不用取模的）。

然后加入，快了 100ms，通过了此题，最慢点 850ms。

[提交记录](https://www.luogu.com.cn/record/248482985)

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace IO {
	const int IN_LEN = 1 << 22 | 1;
	char buf[IN_LEN], *s, *t;
	#define gc (s == t && (t = (s = buf) + fread(buf, 1, IN_LEN, stdin)), s == t ? -1 : *s++)
	template <typename T>
	inline void read(T &x) {
		static char ch, ff;
		for(ch = gc, ff = 0; !isdigit(ch); ch = gc)
			ff |= ch == '-';
		for(x = 0; isdigit(ch); ch = gc)
			x = (x << 3) + (x << 1) + (ch ^ 48);
		ff && (x = -x);
		return;
	}
	template <typename T, typename ...t>
	void read(T&x, t& ...y) {
		read(x), read(y...);
		return;
	}
	template <typename T>
	inline void print(T x) {
		static int pr, pri[105], temp;
		pr = 0, temp = x;
		if(x < 0)
			fputc('-', stdout), x = -x;
		if(!x) {
			fputc(48, stdout);
			return;
		}
		while(x)
			pri[++pr] = x % 10, x /= 10;
		for(; pr; pr--)
			fputc(pri[pr] + 48, stdout);
		x = temp;
		return;
	}
	template <typename T, typename ...t>
	void print(T&x, t& ...y) {
		print(x), fputc(' ', stdout), print(y...);
		return;
	}
}
using IO::read;
using IO::print;
const int mod=998244353;
int n;
long long a[500005];
long long num[500005];
// gp_hash_table<int,int> dp[2];
int dp[2][500005];
bool vis[2][500005];
int v[2][500005],cnt[2];
void help(int &x){if(x>=mod) x-=mod;return;}
signed main(){
	read(n);
	for(register int i=0; i<n; i++) read(a[i]),num[i]=a[i];
	a[n]=num[n]=1;
	for(register int i=n-1; i>=0; i--) num[i]+=num[i+1];
	for(register int i=1; i<=n; i++) if(1ll*i*(n-i+1)==num[1]) dp[0][i]=1,v[0][++cnt[0]]=i;
	for(register int i=0; i<n; i++){
		for(register int ad=1; ad<=cnt[i&1]; ad++){
			int x=v[i&1][ad];
			long long l=x,r=n-num[i+1]/l+1;
			if(a[i+1]==0&&(r-l-i)){
				help(dp[i&1^1][l]+=1ll*dp[i&1][x]*(r-l-i)%mod);
				if(vis[i&1^1][l]==false) v[i&1^1][++cnt[i&1^1]]=l,vis[i&1^1][l]=true;
			}
			else if(a[i+1]){
				if(a[i+1]/l*l==a[i+1]){
					help(dp[i&1^1][l]+=dp[i&1][x]);
					if(vis[i&1^1][l]==false) v[i&1^1][++cnt[i&1^1]]=l,vis[i&1^1][l]=true;
				}
				int vl=a[i+1]/(n-r+1);
				if(vl*(n-r+1)==a[i+1]){
					help(dp[i&1^1][l-vl]+=dp[i&1][x]);
					if(vis[i&1^1][l-vl]==false)
						v[i&1^1][++cnt[i&1^1]]=l-vl,vis[i&1^1][l-vl]=true;
				}
			}
		}
		// dp[i&1].clear();
		for(register int ad=1; ad<=cnt[i&1]; ad++){
			int x=v[i&1][ad];
			dp[i&1][x]=0,vis[i&1][x]=false;
		}
		cnt[i&1]=0;
	}
	print(dp[n&1][1]);
	return 0;
}
```
