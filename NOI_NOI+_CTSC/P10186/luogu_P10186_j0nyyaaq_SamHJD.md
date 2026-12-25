## [[YDOI R1] Lattice](https://www.luogu.com.cn/problem/P10186)

### Description

有一个 $n\times n$ 的间隔固定的点阵，左下角在坐标轴原点，对于每一个 $y=kx,k\in(0,\infin)$，其价值为经过的点的数量的平方。求所有 $y=kx$ 价值和。

### Solution

显然可以将 $k$ 分为 $(0,1),1,(1,\infin)$ 分开求解，其中 $(0,1).(1,\infin)$ 的答案相等，$y=x$ 的答案为 $n^2$。下面求解 $k\in(0,1)$ 中的答案。

枚举这条直线经过的第一个点，其坐标 $(x,y)$ 需满足 $\gcd(x,y)=1$，这条直线经过的点数则为 $\lfloor\dfrac{n}{x}\rfloor$，则答案为：

$$\sum\limits_{x=2}^{n}\sum\limits_{y=1}^{x-1}[\gcd(x,y)=1]\times\lfloor\dfrac{n}{x}\rfloor$$

其中 $\sum\limits_{y=1}^{x-1}[\gcd(x,y)=1]=\varphi(x)$，于是原式等于：

$$\sum\limits_{x=2}^{n}\varphi(x)\times\lfloor\dfrac{n}{x}\rfloor$$

对 $\lfloor\dfrac{n}{x}\rfloor$ 数论分块：

$$\lfloor\dfrac{n}{l}\rfloor\times\sum\limits_{x=l}^{r}\varphi(x)$$

杜教筛预处理出 $\varphi(i)$ 的前缀和便可计算，最终答案为上式乘 $2$ 加上 $n^2$。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
template<typename T>
inline void read(T &x) {
	x=0;int f=1;char c=getchar();
	for(;!isdigit(c);c=getchar())if(c=='-')f=-1;
	for(;isdigit(c);c=getchar())x=x*10+c-'0';
	x*=f;
}
const int N=1145141,MOD=1e9+7;
int p[N],phi[N],vis[N],cntp,n,ans;
map<int,int> rem,remphi;
void init(int n){
    phi[1]=1;
    for(int i=2;i<=n;++i){
        if(!vis[i]){
            p[++cntp]=i;
            phi[i]=i-1;
        }
        for(int j=1;j<=cntp&&i*p[j]<=n;++j){
            vis[i*p[j]]=1;
            if(i%p[j]!=0) phi[i*p[j]]=phi[i]*phi[p[j]];
            else{phi[i*p[j]]=phi[i]*p[j];break;}
        }
    }
    for(int i=2;i<=n;++i) phi[i]=(phi[i]+phi[i-1])%MOD;
}
int getphi(int x){
    if(x<N) return phi[x];
    if(rem[x]) return remphi[x];
    rem[x]=1;
    int res=x*(x+1)/2%MOD,l,r;
    for(l=2;l<=x;l=r+1){
        r=x/(x/l);
        res=(res-(r-l+1)*getphi(x/l)%MOD+MOD)%MOD;
    }
    remphi[x]=res;
    return res;
}
signed main(){
    read(n);
    init(1145141);
    int l,r;
    for(l=2;l<=n;l=r+1){
        r=n/(n/l);
        ans=(ans+(getphi(r)-getphi(l-1)+MOD)%MOD*(n/l)%MOD*(n/l)%MOD)%MOD;
    }
    ans=(ans*2%MOD+n*n%MOD)%MOD;
    printf("%lld",ans);
    return 0;
}
```
