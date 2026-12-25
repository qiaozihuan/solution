除数为 $k$ 个 $1$ 时，不存在很优美的整除性质，但是我们知道，除数为 $k$ 个 $9$ 时存在优美的整除性质：若一个数 $N$ 可被 $k$ 个 $9$ 形成的正整数整除，则从低位开始，每 $k$ 位分一段，其每段对应的数之和可被 $k$ 个 $9$ 整除。在 $10^k$ 进制下容易证明这个结论。

于是我们令 $N\gets 9N$，需要找到最大的 $k$ 使得新的 $N$ 可被 $k$ 个 $9$ 整除。

考虑从大到小枚举 $k$，设 $f(k)=9R(k)$，再设 $N$ 按照上述分段方式求得的各段和为 $g(N,k)$，尝试判定是否存在 $m$ 满足 $mf(k)=g(N,k)$。由于每一段对应的数都不大于 $f(k)$，故 $g(N,k)\le \frac nkf(k)$，也即 $m\in[1,\frac nk]$，可能的 $m$ 的个数仅有 $\frac nk$ 个。

同时注意到 $f$ 和 $g$ 的真实值难以快速计算，考虑利用哈希思想，将等式两侧同时对一个大质数 $p$ 取模再判断是否相等（等价于 base 等于 $10$），则通过预处理 $N$ 各个前缀的哈希值，可以 $O(1)$ 计算 $f(k)$，$O(\frac nk)$ 计算 $g(N,k)$，再 $O(\frac nk)$ 枚举 $m$ 判断即可。

总复杂度是调和级数，为 $O(|N|\log|N|)$。

等号成立的限制事实上相当严格，因此只需取一个模数即可通过本题。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define pii pair<int,int>
#define mp make_pair
#define fir first
#define sec second
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define lowbit(i) (i&-i)
#define int long long
#define qingbai qwq
using namespace std;
typedef long long ll;
const int N=5e5+5,mo=998244353;
const double PI=acos(-1);
void read(int &p){
    int x=0,w=1;
    char ch=getchar();
    while(!isdigit(ch)){
        if(ch=='-')w=-1;
        ch=getchar();
    }
    while(isdigit(ch)){
        x=(x<<3)+(x<<1)+ch-'0';
        ch=getchar();
    }
    p=x*w;
}
int T;
string s;
int n,a[N],hsh[N],pw[N],kh[N];
int geth(int le,int ri){
    return (hsh[ri]-hsh[le-1]*pw[ri-le+1]%mo+mo)%mo;
}
void solve(){
    cin>>s,n=s.size();
    pw[0]=1;
    rep(i,1,n)
        a[i]=s[n-i]-'0',pw[i]=pw[i-1]*10%mo,kh[i]=(kh[i-1]*10+9)%mo;
    int tol=0;
    rep(i,1,n){
        a[i]=a[i]*9+tol;
        tol=a[i]/10,a[i]%=10;
    }
    if(tol)a[++n]=tol;
    reverse(a+1,a+n+1);
    rep(i,1,n)
        hsh[i]=(hsh[i-1]*10+a[i])%mo;
    repp(k,n,2){
        int ri=n,le=n-k+1,nwh=0,cnts=0;
        while(ri>=1){
            nwh+=geth(max(le,0ll),ri),nwh%=mo;
            ri=le-1,le=ri-k+1,cnts++;
        }
        rep(m,1,cnts){
            if(m*kh[k]%mo!=nwh)continue;
            printf("%lld\n",k);
            return;   
        }
    }
    puts("1");
}
signed main(){
    read(T);
    while(T--)
        solve();
    return 0;
}
```
