显然 $R(k)=\frac{10^k-1}{9}$，而 $R(k)\mid N$ 等价于 $10^k-1\mid 9N$，令 $N\leftarrow 9N$ 把这个 $9$ 去掉。  
不妨考虑如何判断 $9\mid N$，根据小学课本可以得到这个等价于 $9\mid f(N)$，其中 $f(N)$ 表示 $N$ 的数位和。  
那么 $10^k-1\mid N$ 有没有类似性质呢？有的兄弟有的。设： 
$$N=\sum_{i\ge0}a_{k,i}10^{ki},f_k(N)=\sum_{i\ge0}a_{k,i}$$  
$f_k(N)$ 可以理解为 $N$ 在 $10^k$ 进制下的数位和，那么 $10^k-1\mid N$ 等价于 $10^k-1\mid f_k(N)$。  
为啥呢？你发现 $N=\sum_{i\ge0}a_{k_i}(10^{ki}-1)+f_{k}(N)$，  
而 $10^k-1\mid 10^{ki}-1$，就能得到上面那个结论。  
显然直接求 $f_k(N)$ 也是困难的，考虑哈希。  
定义哈希函数 $h(x)=x\bmod P$，那么只需要判断是否存在一个 $y$ 满足：
$$\left(\sum_{i\ge0}h(a_i)\right)\equiv y\times h(10^k-1)\pmod P$$  
就行。  
$P$ 可以取 $998244353$。  
这个 $y$ 可以暴力枚举，上界在 $\frac{|N|}{k}$ 左右。  
时间复杂度是 $O(\sum|N|\log|N|)$。  
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e6+5;
#define ll long long
#define ull unsigned long long
namespace Pinball{
    const int P = 998244353, B = 10;
    string s;
    int n;
    int hs[N], pw[N], p9[N];
    int hash(int l, int r){return (hs[r] - (ll)hs[l - 1] * pw[r - l + 1] % P + P) % P;}
    bool check(int len){
        int sum = 0;
        for (int i = 2 * n;i >= len;i -= len) sum = (sum + hash(i - len + 1, i)) % P;
        for (int i = 1;i <= n / len + 5;i++){
            if ((ll)p9[len] * i % P == sum) return 1;
        }
        return 0;
    }
    void Purgatory(){ 
        cin >> s;
        reverse(s.begin(), s.end());
        for (int i = 0, j = 0;i < s.size();i++){
            int a = s[i] - '0';
            a *= 9;
            a += j;
            j = a / 10;
            a %= 10;
            s[i] = (char)(a + '0');
            if (i == s.size() - 1 && j) s += "0";
        }
        n = s.size();
        for (int i = 1;i <= n;i++) s += "0";
        reverse(s.begin(), s.end());
        s = ' ' + s;
        pw[0] = 1;
        for (int i = 1;i <= n * 2;i++){
            hs[i] = ((ll)hs[i - 1] * B + s[i] - '0') % P;
            pw[i] = (ll)pw[i - 1] * B % P;
            p9[i] = ((ll)p9[i - 1] * 10 + 9) % P;
        }
        for (int i = n;i;i--){
            if (check(i)){
                cout << i << '\n';
                return;
            }
        }
        cout << "hyw\n";
    }
}
signed main(){
    cin.tie(0)->sync_with_stdio(false);
    int T = 1;
    cin >> T;
    while (T--) Pinball::Purgatory();
}
```
