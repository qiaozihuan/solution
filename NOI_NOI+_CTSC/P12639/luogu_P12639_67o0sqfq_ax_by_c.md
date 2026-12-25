将 `>` 容斥为 `?` 减去 `<`，把 `?` 边断掉得到森林。将森林中每棵树的根节点连向超级原点，方案数为新树拓扑序个数，熟知答案为 $\frac{n!}{\prod sz_i}$。将当前点对应新树上 $sz$ 压入 dp 状态，容斥系数压入转移系数即可。时间复杂度同树上背包 $O(n^2)$。

代码比较抽象因为尝试卡最优解失败了。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
using namespace std;
namespace ax_by_c{
typedef long long ll;
constexpr ll mod=1e9+7;
constexpr int N=3005;
inline int frint(){int n=0;char c=getchar();while(c<'0'||'9'<c)c=getchar();while('0'<=c&&c<='9')n=n*10+c-48,c=getchar();return n;}
inline char frc(){char c=getchar();while(c!='<'&&c!='>')c=getchar();return c;}
void wrll(ll x){if(x>9)wrll(x/10);putchar(x%10+48);}
ll iv[N];inline void Init(int n){iv[1]=1;rep(i,2,n)iv[i]=iv[mod%i]*(mod-mod/i)%mod;}
int n,fa[N],sz[N];char a[N];
ll f[N][N],f_[N];
void main(){
    n=frint();rep(i,2,n)fa[i]=frint(),a[i]=frc();
    Init(n);rep(i,1,n)sz[i]=1,f[i][1]=1;
    per(v,n,2){
        rep(i,1,sz[v])f[v][i]=f[v][i]*iv[i]%mod;
        int u=fa[v];
        if(a[v]=='<'){rep(p,1,sz[u])rep(q,1,sz[v])f_[p+q]+=f[u][p]*f[v][q]%mod;}
        else{rep(p,1,sz[u])rep(q,1,sz[v]){const ll t=f[u][p]*f[v][q]%mod;f_[p]+=t,f_[p+q]-=t;}}
        sz[u]+=sz[v];rep(i,1,sz[u])f[u][i]=f_[i]%mod,f_[i]=0;
    }
    ll ans=0;rep(i,1,n)ans+=f[1][i]*iv[i]%mod;ans=(ans%mod+mod)%mod;rep(i,1,n)ans=ans*i%mod;
    wrll(ans),putchar('\n');
}
}
int main(){
    auto _Tst=TIME;
    ax_by_c::main();
    auto _Ted=TIME;
    cerr<<"\nTIME:"<<_Ted-_Tst<<'\n';
    return 0;
}
/*
ulimit -s 262144
g++ -O2 -std=c++14 -static A.cpp -o A.exe
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined A.cpp -o A.exe
./A.exe
*/
```
:::
