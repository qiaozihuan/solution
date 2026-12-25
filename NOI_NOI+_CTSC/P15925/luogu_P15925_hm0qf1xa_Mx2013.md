模拟赛里出了这个题。

感谢 @[li_ji_feng](luogu://user/1129250)。

模拟赛有几档部分分。

### 部分分一

$n\le4$，我们直接暴力 DFS。

### 部分分二

所有值均为 $0$，考虑直接做不好做，容斥一下，用总共的减去存在相邻的，不难发现相邻组数相同的方案数相同，那么枚举有 t 组相同。

$n$ 选 $t$ 有 $C_n^t$ 种，任意交换为 $t!$，然后考虑填空位，任意全排在除掉相同数字导致的重复为 $\frac {(2n-2t)!}{2^{n-t}}$，然后放钦定的 $t$ 个，及 $2n$ 个空位里放 $t$ 个二格骨牌方案数，DP 即可。

代码如下：
```
#include<iostream>
#include<vector>
#define int long long
using namespace std;
int a[205],cntt;
int fac[205];
int f[205][105];
int flag[205];
int mod=1e9+7;
int ksm(int a,int b){
	int res=1;
	while(b){
		if(b&1) res=res*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return res;
}
int C(int n,int m){
	return fac[n]*ksm(fac[m]*fac[n-m]%mod,mod-2)%mod;
}
int get(int x){
	return fac[x]*ksm(ksm(2,x/2),mod-2)%mod;
}
int anss=0;
signed main(){
	freopen("introversion.in","r",stdin);
	freopen("introversion.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int t;
	cin>>t;
	fac[0]=1;
	for(int i=1;i<=200;i++){
		fac[i]=fac[i-1]*i%mod;
	}
	for(int i=0;i<=100;i++) f[i][0]=1;
	for(int i=2;i<=200;i++){
		for(int j=0;j<=i/2;j++){
			f[i][j]=(f[i-1][j]+f[i-2][j-1])%mod;
		} 
	}
	while(t--){
		int n;
		cntt=0;
		cin>>n;
		for(int i=1;i<=2*n;i++){
			cin>>a[i];
			if(a[i]==0) cntt++;
		}
		if(cntt==2*n){
			int ans=get(2*n);
			for(int i=1;i<=n;i++){
				int cho=C(n,i);
				if(i%2==0) ans+=fac[i]*f[2*n][i]%mod*get(2*n-2*i)%mod*cho%mod;
				else ans=(ans-fac[i]*f[2*n][i]%mod*get(2*n-2*i)%mod*cho%mod+mod);
				ans%=mod;
			}
			cout<<ans<<"\n";
			continue;
		}
	}
	return 0;
}
```

### 部分分三

空位数 $\le12$，暴力 DFS 枚举，考虑两种情况，两个空位相邻与一个空位与一个钦定相邻即可。代码简单，不放了。

### 正解

考虑部分分二，三带来的启示。容斥+DP。对两个空位相邻与一个空位与一个钦定相邻这两种情况分别考虑。

设 $f_{i,j,k}$ 表示前 $i$ 个位置，有 $j$ 个两个空位相邻与 $k$ 个一个空位与一个钦定相邻。

转移很简单：

$j+1$：$f_{i+2,j+1,k}=f_{i,j,k}*(cnt_0-j)$。

$cnt_0$ 表示出现 $0$ 次的数的个数，作为考虑放两个空位转移系数。

$k+1$：$f_{i+2,j,k+1}=f_{i,j,k}$。

普通：$f_{i+1,j,k}=f_{i,j,k}$。

最后没考虑的随便填就行。

ljf 大神的代码：

```
#include<bits/stdc++.h>
using namespace std;

inline int read();

const int N = 210,mod = 1e9 + 7;

int T, n, a[N], cnt[N];
int f[N][N][N];//i,j,k:第i位，填了j个00和k个0x 
int fac[N], invpw2[N];

inline int ksm(int a, int b, int p) {
	int ans = 1;
	while(b){
		if(b & 1) ans = 1ll * ans * a % p;
		a=1ll * a * a % p;
		b >>= 1;
	}
	return ans;
}

inline void add(int &a, int b) {
	a += b;
	if(a >= mod) a -= mod;
	return ;
}

int main() {
	freopen("introversion.in","r",stdin);
	freopen("introversion.out","w",stdout);
	T = read();
	fac[0] = 1;
	for(int i = 1; i < N; ++ i) fac[i] = 1ll * fac[i - 1]* i % mod;
	for(int i = 0, pw2 = 1;i < N; ++i, pw2 = 1ll * pw2 * 2 % mod) invpw2[i] = ksm(pw2, mod-2, mod);
	while(T--) {
		n = read();
		for(int i = 1; i <= n; ++ i) cnt[i] = 0;	
		n <<= 1;
		int A = n >> 1, B = 0;
		for(int i = 1; i <= n; ++ i) {
			a[i] = read();
			if(a[i] == 0) continue;
			cnt[a[i]] ++;
			if(cnt[a[i]] == 1) A --, B ++;
			else if(cnt[a[i]]==2) B --;
		}
		for(int i = 0; i <= n; ++ i) for(int j = 0; j <= A; ++ j) for(int k = 0; k <= B;++ k) f[i][j][k] = 0;
		f[0][0][0] = 1;
		for(int i = 0; i <= n; ++ i) for(int j = 0; j <= A; ++ j) for(int k = 0; k <= B; ++ k) {
			if(i + 1 <= n) add(f[i + 1][j][k], f[i][j][k]);
			if(i + 2 <= n&& j + 1 <= A&& (a[i + 1] | a[i + 2]) == 0) add(f[i + 2][j + 1][k], 1ll * (A - j) * f[i][j][k] % mod);
			if(i + 2 <= n&& k + 1 <= B&& ((a[i + 1] == 0&& a[i + 2] != 0)|| (a[i + 1] != 0&& a[i + 2]== 0))&& cnt[a[i + 1] | a[i + 2]] == 1) add(f[i + 2][j][k + 1], f[i][j][k]);//需要判断cnt 
		}
		int ans = 0;
		for(int j = 0; j <= A; ++ j) for(int k = 0; k <= B; ++ k) {
			int zf=((j + k) & 1? (mod - f[n][j][k]) % mod: f[n][j][k]), xs = 1ll * fac[2 * (A - j) + (B - k)] * invpw2[A - j] % mod;
			add(ans, 1ll * zf * xs % mod);
		}
		printf("%d\n", ans);
	}
	return 0;
}

inline int read() {
	int x = 0, f = 1;
	char c = getchar();
	while(!isdigit(c)) {
		if(c == '-') f = -1;
		c=getchar();
	}
	while(isdigit(c)) {
		x = (x << 1) + (x << 3) + (c ^ 48);
		c = getchar();
	}
	return x * f;
}

```
