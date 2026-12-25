从起点走，一次走到终点的概率：$P = \frac{\binom{\sum d}{d_1 \cdots d_n}}{n ^ {\sum d}} \times (1 - p)^{\sum d}$。

定义 $F$ 为散入天际后到达终点的期望步数，则 $ans = (1 - P)(\frac{1}{p} + F)$，这个可以用去掉终点（$\frac{1}{p} + F$）减去走到终点后散入天际（$P(\frac{1}{p} + F)$） 的容斥理解。$\frac{1}{p}$ 是几何分布的期望。

记从第 $i$ 个点直接到终点的概率是 $Q_i$，把算 $P$ 的式子中的 $d_i$ 改成 $d_i - a_i$ 就行，注意如果 $d$ 不偏序 $a$ 则概率为 $0$。

则从第 $i$ 个点到终点的期望步数 $f_i = (1 - Q_i)(\frac{1}{p} + F)$。

由 $F = \sum \frac{p_if_i}{p} $，得 $\sum_i p_i(1-Q_i)(\frac{1}{p} + F) = pF$。

容易移项解出 $F$ 然后推出 $ans$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define fi first
#define se second

using namespace std;

const int N = 1e7 + 10,M = 1e4 + 10,mod = 998244353,B = 1e8,D = 1e7;

int fac[N],invfac[N],n,k,d[M],a[M][105],p[M],q[M];

int fpow(int x,int y){
    int ans = 1;
    while(y){
        if(y & 1) ans = ans * x % mod;
        x = x * x % mod,y >>= 1;
    }return ans;
}

void init(){
    fac[0] = invfac[0] = 1;
    for(int i = 1;i <= 1e7;i ++) fac[i] = fac[i - 1] * i % mod;
    invfac[D] = fpow(fac[D],mod - 2);
    for(int i = 1e7 - 1;i >= 1;i --) invfac[i] = invfac[i + 1] * (i + 1) % mod;
}

int C(int x,int y){
     if(x < y) return 0;
    return fac[x] * invfac[y] % mod * invfac[x - y] % mod;
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);

    cin >> n >> k;
    init();

    for(int i = 1;i <= n;i ++) cin >> d[i];
    int sump = 0;
    for(int i = 1;i <= k;i ++){
        for(int j = 1;j <= n;j ++) cin >> a[i][j];
        cin >> p[i];
        p[i] = p[i] * fpow(B,mod - 2) % mod,sump = (sump + p[i]) % mod;
    }

    int cntd = 0,P = 1;for(int i = 1;i <= n;i ++) cntd += d[i];
    for(int i = 1,j = cntd;i <= n;i ++) P = P * C(j,d[i]) % mod,j -= d[i];
    P = P * fpow(1 - sump + mod,cntd) %  mod * fpow(fpow(n,cntd),mod - 2) % mod;
    int cnt = 0,mul = 0;
    for(int i = 1;i <= k;i ++){
        q[i] = 1;
        int sum = 0,flag = 0;
        for(int j = 1;j <= n;j ++){
            sum += d[j] - a[i][j];
            if(d[j] < a[i][j]) {flag = 1;break;}
        } 
        if(!flag) for(int j = 1,k = sum;j <= n;j ++){
        q[i] = q[i] * C(k,d[j] - a[i][j]) % mod,k -= (d[j] - a[i][j]);
        }else q[i] = 0;
        if(!flag)q[i] = q[i] * fpow(1 - sump + mod,sum) %  mod * fpow(fpow(n,sum),mod - 2) % mod;
        cnt += p[i] * fpow(sump,mod - 2) % mod * (1 - q[i]) % mod * fpow(sump,mod - 2) % mod;
        cnt = (cnt % mod + mod) % mod;
        mul += p[i] * fpow(sump,mod - 2) % mod * (1 - q[i]) % mod;
        mul = (mul % mod + mod) % mod;
    }
    int F = fpow(1 - mul + mod,mod - 2) * cnt % mod;
    F = (F % mod + mod) % mod;
    int ans = (1 - P) * (fpow(sump,mod - 2) + F) % mod;
    cout << (ans % mod + mod) % mod;
    
	return 0;
}
```
