首先你有一个很弱智的 dp。设 $f_{i,l,r}$ 表示你在第 $i$ 次选择 $l,r$ 有多少中方案。

然后你对一层打一个表，容易发现以下性质:

$$f_{i,l,r}=f_{i,l-1,r}+f_{i,l,r-1}+f_{i,l-1,r-1}$$

这个结论是好证明的。考虑中间那个区间被算了两次。

$$f_{i,1,j}=\sum f_{i-1}-\sum_{l>j,r>j}f_{i-1,l,r}$$

这个结论应该也是好证明的。你若选择 $[1,j]$，你前面不能选择的就是后面那部分。

那么考虑用这个性质优化这个dp。容易发现你只需要记录 $dp_{i,1}$ 就可以知道整个矩阵的信息，然后你在记录一个前缀和就可以 $O(m)$ 转移了。

时间复杂度 $O(nm)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define lc x << 1
#define rc x << 1 | 1
#define pii pair<int,int >
#define fir first
#define sec second
#define ll long long
#define i128 __int128

struct FastIO{
	#define IOSIZE 1048576
	char in[IOSIZE],*p,*pp,out[IOSIZE],*q,*qq,ch[20],*t,b,K,prs;
	FastIO():p(in),pp(in),q(out),qq(out+IOSIZE),t(ch),b(1),K(6){}
	~FastIO(){fwrite(out,1,q-out,stdout);}
	inline char gc(){return p==pp&&(pp=(p=in)+fread(in,1,IOSIZE,stdin),p==pp)?b=0,EOF:*p++;}
	inline void pc(char x){q==qq&&(fwrite(out,1,q-out,stdout),q=out),*q++=x;}
}io;

ll read(){
    ll x = 0,f = 1,ch = io.gc();
    while(ch < 48 || ch > 57){
        if(ch == '-')f = -1;
        ch = io.gc();
    }
    while(ch > 47 && ch < 58)x = x * 10 + ch - 48,ch = io.gc();
    return x * f;
}

void write(ll x){
	if(x < 0){io.pc('-');x = -x;}
	if(x > 9)write(x / 10);
	io.pc(x % 10 + 48);
}
const int MX = 1e7 + 7;
int MOD = 998244353;
ll f[2][MX],sum[2][MX];
int main(){
	int n,m;ll las = 0;
	cin >> n >> m >> MOD;
	las = (1ll * m * (m - 1) / 2) % MOD + m;
	las %= MOD;
	for(int i = 1;i <= m;i++)f[1][i] = 1;
	for(int i = 1;i <= m;i++)sum[1][i] = sum[1][i - 1] + f[1][i]; 
	for(int t = 2;t <= n;t++){
		int u = t & 1,v = u ^ 1;
		ll tot = 0;
		for(int i = m,tmp = 1;i >= 1;i--,tmp++){
			f[u][i] = (MOD + las - tot) % MOD + MOD;
			f[u][i] %= MOD;
			tot += (sum[v][m] - sum[v][i - 1] - tmp * f[v][m] + tmp * f[v][tmp]) % MOD + MOD % MOD;
		}
		for(int i = 1;i <= m;i++)sum[u][i] = (sum[u][i - 1] + f[u][i]) % MOD;
		las = 0;
		for(int i = 1,tmp = m;i <= m;i++,tmp--){
			las = las + sum[u][m] - sum[u][i - 1] - tmp * f[u][m] + tmp * f[u][m - i + 1];
			las = (las % MOD + MOD) % MOD;
		}
	}
	cout << las << '\n';
	return 0;
}
```
