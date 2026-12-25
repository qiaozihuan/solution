考虑我们已经有了 $m$ 在 $n$ 进制下的数组 $d$，如何确定最终答案呢？   
考虑 dp。记 $f_{i,0/1}$ 表示从高位往低位枚举的最小代价，$f_{i,0}$ 表示到第 $i$ 位且不进位，$f_{i,1}$ 表示到第 $i$ 位且进位。那么有以下转移：
$$
f_{i,0} = \begin{cases}
f_{i-1,0}+d_i,& d_i+1=n \\
\min(f_{i-1,0}+d_i,f_{i-1,1}+d_i+1),& \text{otherwise.}
\end{cases}\\
f_{i,1} = \begin{cases}
\min(f_{i-1,0}+n-d_i,f_{i-1,1}),& d_i+1=n \\
\min(f_{i-1,0}+n-d_i,f_{i-1,1}+m-d_i-1),& \text{otherwise.}
\end{cases}
$$
最后答案就是 $\min(f_{n,0},f_{n,1}+1)$（解释在代码里）。     
那如何获得数组 $d$ 呢？直接用高精除低精即可，对于 $n=1$ 时特判即可。复杂度 $O(|m|\log_nm)$ 左右，稳稳通过。
```cpp
//#pragma GCC optimize(3)
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define fi first
#define se second
#define ull unsigned long long
#define pb push_back
using namespace std;
const int N = 33333,inf = 1e18;
int m,c[N],mod[N],cnt;
string s;
struct A{
    int n,a[N];
    void operator/(int m){
        int d=0;
        for(int i = 1;i <= n;i ++)  c[i]=0;
        for(int i = 1;i <= n;i ++){
            c[i]=(d*10+a[i])/m;
            d=(d*10+a[i])%m;
        }
        int nc=1;
        mod[++cnt]=d;
        while(c[nc]==0 && nc < n) nc++;
        for(int i = 1;i <= n;i ++)  a[i]=0;
        int k=0;
        for(int i = nc;i <= n;i ++) {
            a[++k]=c[i];
        }
        n=k;
    }
    void operator=(A y){
        n=y.n;
        for(int i = 1;i <= n;i ++)  a[i]=y.a[i];
    }
}x;
signed main() {
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> s >> m;
    if(m==1){
        cout << s;
        exit(0);
    }
    x.n=s.size();
    s=" "+s;
    for(int i = 1;i <= x.n;i ++){
        x.a[i]=s[i]-'0';
    }
    while(x.n && x.a[1]){
        x/m;
    }
    int dp0=0,dp1=inf;
    for(int i = 1;i <= cnt;i ++){
        //选择1：当前位不进位花费 d
        //选择2：当前位进位，花费 m-d
        int nxt0=dp0+mod[i],nxt1=dp0+m-mod[i];
        if(mod[i]+1==m){// 如果刚好等于 m，说明可以用 0 个当前砝码，并且再进位 1
            nxt1=min(nxt1,dp1);
        }else{
            nxt0=min(nxt0,dp1+mod[i]+1);//选择1：当前位不进位，花费 d+1
            nxt1=min(nxt1,dp1+m-mod[i]-1);//选择2：当前位进位，花费 m-d-1
        }
        dp0=nxt0,dp1=nxt1;
    }
    cout << min(dp0,dp1+1);
    return 0;
} 
```
