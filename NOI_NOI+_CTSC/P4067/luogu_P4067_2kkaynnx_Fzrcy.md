> 题意简述：求 $\sum_{i=0}^{n-1} \sum_{j=0}^{m-1} \operatorname{max} ((i \operatorname{xor} j)-k,0)$。

显然只有 $i \operatorname{xor} j \ge k$ 时对答案有贡献，因此答案可以改为：

$$(\sum_{i=0}^{n-1}\sum_{j=0}^{m-1}i \operatorname{xor} j [i \operatorname{xor} j\ge k])-(\sum_{i=0}^{n-1}\sum_{j=0}^{m-1}[i \operatorname{xor} j\ge k])$$

因此我们只需统计满足 $i \operatorname{xor} j\ge k$ 的点对异或值以及个数即可。

考虑数位 dp，设 $f_{i,j,k,l}$ 表示当前考虑到第 $i$ 位，已经填过的数 $x$ 是否紧贴 $n-1$，已经填过的数 $y$ 是否紧贴 $m-1$，当前异或值是否紧贴 $k$，将剩下未填的数填完的满足限制的方案数，$g_{i,j,k,l}$ 与 $f_{i,j,k,l}$ 类似，只不过存储的前 $i$ 位的异或和。

然后枚举 $x$、$y$ 填哪些数转移即可，具体可以看代码，这里不再阐述。

```cpp
// qwq
#include <bits/stdc++.h>
#define RG register
#define R RG int
#define inl inline
using ll=long long;
using namespace std;
struct info{ll num,sum;};
constexpr int N=70;
ll mo,dn[N],dm[N],dk[N];
info f[N][2][2][2];
bool ban[N][2][2][2];
info dfs(R now,bool onN,bool onM,bool nb){
    if(now==0)return {1,0};
    info& ret=f[now][onN][onM][nb];
    if(ban[now][onN][onM][nb])return ret;
    R xn=0,yn=(onN?dn[now]:1);
    R xm=0,ym=(onM?dm[now]:1);
    for(R x=xn;x<=yn;x++){
        for(R y=xm;y<=ym;y++){
            R d=x^y;if(nb&&d<dk[now])continue;
            info v=dfs(now-1,onN&&x==dn[now],onM&&y==dm[now],nb&&d==dk[now]);
            v.sum+=(1ll<<now-1)%mo*d%mo*v.num;
            (ret.num+=v.num)%=mo,(ret.sum+=v.sum)%=mo;
        }
    }
    return ban[now][onN][onM][nb]=1,ret;
}
void sol(){
    memset(ban,0,sizeof ban);
    memset(f,0,sizeof f);ll n,m,k;
    scanf("%lld%lld%lld%lld",&n,&m,&k,&mo);n--,m--;
    for(R i=0;i<60;i++)dn[i+1]=n>>i&1,dm[i+1]=m>>i&1,dk[i+1]=k>>i&1;
    info ans=dfs(60,1,1,1);
    printf("%lld\n",(ans.sum%mo-k%mo*ans.num%mo+mo)%mo);
}
int main(){
    int T;scanf("%d",&T);
    while(T--)sol();
    return 0;
}
```
