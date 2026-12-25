## 题目大意

给定一个数字串 $k$ 和 $n$ 个可用数字串 $A_i$。  
要求用这些数字串拼接出一个没有前导 $0$ 的数字，使得该数字严格小于 $k$，求方案数对 $998244353$ 取模。


## 思路

首先先去除长度大于 $L$ 的不合法 $a_i$ ，还剩 $cnt$ 个

比较两个十进制数的大小，可以先比较长度：

若 $X$ 的长度小于 $k$ 的长度 $L$，则必然有 $X < k$，此时直接 $dp$ 去做就行了。

设 $dp[len]$ 表示用给定数字串拼出长度为 $len$ 的数字的方案数。转移方程为：

$$
dp[len] = \sum_{i=1}^{cnt} dp[len - la_i] \quad (\text{ } la_i \le len)
$$

其中，$la_i$ 为$a_i$ 的长度。

若长度相等，则需逐位比较字典序。

因此我们只需要考虑 $X$ 的长度等于 $k$ 的长度即可。

我们记 $dp[len]$ 为构造一个的长度为 $len$ 的序列的方案数。

我们发现，当二者长度相等时，只需要在合法的 $X$ 中找到一个 $X_i < k_i$ 的数位 $i$ 后面就可以随便接上，所以我们考虑 $X$ 第一个小于 $k$ 是哪一位。

记这一位为 $pos$ ，那么一定有 $pos$ 前的 $X$ 与 $k$ 完全相同，$pos$ 后的方案数直接可以用 $dp$ 数组来表示。

记 $f_p$ 表示组出 $k$ 的前 $p$ 位的方案数，发现转移要计算 $a_i$ 和 $k$ 的一段后缀的最长公共前缀，直接哈希计算即可。

## 复杂度分析

- 预处理哈希：$O(L + \sum \left | a_i \right | )$。
- 完全背包 ：$O(cnt \times L)$。
- 长度等于 $L$ 的匹配：每个位置尝试所有数字串，每次 $LCP$ 通过二分加哈希计算。
- 总复杂度 $O(L \times cnt \times \log L)$。

整体复杂度在可接受范围内，我的代码需要轻微卡常，哈希使用自然溢出即可。

## 代码
```cpp
#include<bits/stdc++.h>

#define ll long long
#define ull unsigned long long

int read(){
    int val = 0;
    char c = getchar();
    while(!isdigit(c)) c = getchar();
    while(isdigit(c)){
        val = (val << 3) + (val << 1) + (c ^ 48);
        c = getchar();
    }
    return val;
}

using namespace std;

const int MAXN = 2e3 + 5, MAXL = 1e4 + 5, MAXA = 1e3 + 5;
const ull base = 131;
const int MOD = 998244353;

int n, L;

char k[MAXL];
char a[MAXN][MAXA];

int la[MAXN];

bool vis[MAXN];

int cnt;
int dp[MAXL], f[MAXL];

ull hk[MAXL], pw[MAXL], ha[MAXN][MAXA];

int get(int i, int pos){
    int len = min(la[i], L - pos + 1);
    if(a[i][1] != k[pos]) return 0;
	ull hpos = hk[pos - 1];
    int l = 0, r = len, ans = 0;
    while(l <= r){
        int mid = l + r >> 1;
        ull h1 = ha[i][mid];
        ull h2 = hk[pos + mid - 1] - hpos * pw[mid];
        if(h1 == h2){
            ans = mid;
            l = mid + 1;
        }else{
            r = mid - 1;
        }
    }
    return ans;
}

int main(){
    n = read();
    scanf("%s", k + 1);
    L = strlen(k + 1);
    pw[0] = 1;
    for(int i = 1; i <= L; i++){
        hk[i] = hk[i - 1] * base + (k[i] - '0');
        pw[i] = pw[i - 1] * base;
    }
    cnt = 0;
    char tmp[MAXA];
    for(int i = 1; i <= n; i++){
        scanf("%s", tmp + 1);
        int len = strlen(tmp + 1);
        if(len <= L){
            cnt++;
            for(int j = 1; j <= len; j++) a[cnt][j] = tmp[j];
            la[cnt] = len;
            vis[cnt] = (len == 1 && tmp[1] == '0');
            for(int j = 1; j <= len; j++){
                ha[cnt][j] = ha[cnt][j - 1] * base + (a[cnt][j] - '0');
            }
        }
    }
    dp[0] = 1;
    for(int len = 1; len <= L; len++){
        ll sum = 0;
        for(int i = 1; i <= cnt; i++){
            if(la[i] <= len){
                sum += dp[len - la[i]];
            }
        }
        dp[len] = sum % MOD;
    }
    ll ans = 0;
    //长度小于 L 
    for(int l = 1; l < L; l++){
        ll g = 0;
        if(l == 1){
            for(int i = 1; i <= cnt; i++) g += la[i] == 1;
        }else{
            for(int i = 1; i <= cnt; i++){
                if(!vis[i] && la[i] <= l){
                    g += dp[l - la[i]];
                }
            }
        }
        ans = (ans + g) % MOD;
    }
    //长度等于 L 
    if(L == 1){
        for(int i = 1; i <= cnt; i++){
            if(la[i] == 1 && a[i][1] < k[1]) ans++;
        }
    }else{
        f[0] = 1;
        for(int pos = 1; pos <= L; pos++){
            if(f[pos - 1] == 0) continue;
            int fp = f[pos - 1];
            for(int i = 1; i <= cnt; i++){
                if(pos == 1 && vis[i]) continue;
                if(la[i] > L - pos + 1) continue;
                int nxt = nxt = pos + la[i] - 1;
                int lcp = get(i, pos);
                if(lcp >= la[i]){
                    f[nxt] = (f[nxt] + fp) % MOD;
                }else{
                    if(a[i][lcp + 1] < k[pos + lcp]){
                        ans = (ans + 1ll * fp * dp[L - nxt]) % MOD;
                    }
                }
            }
        }
    }
    printf("%lld", ans);
    
    return 0;
}
```
