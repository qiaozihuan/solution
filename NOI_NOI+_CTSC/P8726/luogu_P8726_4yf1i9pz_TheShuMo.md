数据提供者来写篇题解。

题意容易读懂，显然可以打出 $O(n^2)$ 的暴力 dp。

DP 的转移方程式就是 

$$f_i=\max^{i-1}_{j=1} (\lfloor \frac{f_j}{2} \rfloor+t_i\times t_j-w_j)$$

代码如下：
```cpp
#include<bits/stdc++.h>
#define int long long
#define pb push_back
namespace IO {
    #define int long long
    #define gh getchar
    inline int read(){char ch=gh();int x=0;bool t=0;while(ch<'0'||ch>'9')   t|=ch=='-',ch=gh();while(ch>='0'&&ch<='9') x=x*10+(ch^48),ch=gh();return t?-x:x;}
    inline char getc(){char ch=gh();while(ch<'a'||ch>'z') ch=gh();return ch;}
    inline void write(int x){if(x < 0){putchar('-');x = -x;}if(x > 9){write(x / 10);}putchar((x % 10 + '0'));}
}
using namespace IO;
using namespace std;
const int Maxn = 100010;
int f[Maxn];
int t[Maxn], w[Maxn];
signed main(){
    int n; cin >> n;
    for(int i = 1; i <= n; i++) cin >> t[i];
    for(int i = 1; i <= n; i++) cin >> w[i]; memset(f, 0xcf, sizeof f);
    f[1] = 0;
    for(int i = 1; i <= n; i++){
        for(int j = 1; j < i; j++){
            f[i] = max(f[i], f[j] / 2 + (t[i] * t[j]) - w[j]);
        }
    }int mx = f[0];
    for(int i = 1; i <= n; i++) mx = max(mx, f[i]);
    cout << mx << endl;
}
```
可是 $n =5\times 10^5$，$O(n^2)$ 的算法显然无法通过。

考虑优化，观察上面式子发现其中只有 $t_i$ 是与之有关的，而且是一次。然后就转化为 $k=t_j,b=\lfloor\frac{f_j}{2}\rfloor-w_j$ 的一次函数。并求在 $t_i$ 点上的最大值。

采用李超线段树来维护。

代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define mp make_pair
#define ls u <<1
#define rs u << 1 |1
#define mid (l + r >> 1)
namespace IO {
    #define int long long 
    #define gh getchar
    inline int read(){char ch=gh();int x=0;bool t=0;while(ch<'0'||ch>'9')   t|=ch=='-',ch=gh();while(ch>='0'&&ch<='9') x=x*10+(ch^48),ch=gh();return t?-x:x;}
    inline char getc(){char ch=gh();while(ch<'a'||ch>'z') ch=gh();return ch;}
    inline void write(int x){if(x < 0){putchar('-');x = -x;}if(x > 9){write(x / 10);}putchar((x % 10 + '0'));}
}
using namespace IO;
using namespace std;
const int Maxn = 500010, mt = 2e4;
int f[Maxn];
int k[Maxn], b[Maxn]; int mx[Maxn << 2], c;
int g(int i, int x){
    return (k[i] * x + b[i]);
}
int t[Maxn], w[Maxn];
void upd(int u, int l, int r, int now){
    if(l == r){
        if(g(now, l) > g(mx[u], l)) mx[u] = now; return;
    }
    if(g(now,mid) > g(mx[u], mid)){
        if(k[now] > k[mx[u]]){
            upd(ls,l,mid,mx[u]);
        }else upd(rs,mid+1,r,mx[u]); mx[u] = now;
    }else {
        if(k[now] <= k[mx[u]]){
            upd(ls, l, mid, now);
        }else upd(rs, mid+1,r,now);
    }
}
int qry(int u, int l, int r, int d){
    if(l == r) return g(mx[u], d);
    int res = g(mx[u], d);
    if(d <= mid) return max(res, qry(ls, l, mid, d));
    else return max(res, qry(rs,mid+1,r,d)); 
}
signed main(){
    int n; cin >> n;
    for(int i = 1; i <= n; i++){
        cin >> t[i];
    }
    for(int i = 1; i <= n; i++) cin >> w[i]; 
    b[0] = -1e18; k[1] = t[1]; b[1] = -w[1]; upd(1,0,mt,1);
    for(int i = 2; i <= n; i++){
        f[i] = qry(1,1,mt,t[i]);
        k[i] = t[i]; b[i] = f[i] / 2 - w[i];
        upd(1,0,mt,i);
    }int mx = f[0];
    for(int i = 1; i <= n; i++) mx = max(mx, f[i]);
    cout << mx << endl;
}
 ```
 
 upd.2024.7.13更改了代码并通过了hack。
