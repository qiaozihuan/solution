考虑先选上所有数，然后按绝对值从大到小能丢则丢一些物品，使得重量 $\in[l,l+m)$。

结论：此时在此基础上，做值域为 $[l-2m^2,l+2m^2]$ 的背包 DP 即可得到正确答案。

由于我们丢物品是按绝对值从大到小丢，所以如果一个重量在 DP 中出现两次，后面那次肯定不优。

考虑最优解在当前选法上的调整方法，一定存在一种顺序使得重量始终 $\in[l-m,l+m]$（因为值域 $\le |m|$）。假设当前重量为 $i$ 的物品选了 $b_i$ 个，最优解选了 $c_i$ 个，则因为每个重量只出现一次，所以 $\sum|b_i-c_i|\le 2m$，故 DP 的值域就可以优化到 $[l-2m^2,l+2m^2]$。

使用单调队列优化多重背包，时间复杂度 $\mathcal O(m^3)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define fo(i,x,y) for(int i=(x);i<=(y);++i)
#define fu(i,x,y) for(int i=(x);i<(y);++i)
#define fd(i,x,y) for(int i=(x);i>=(y);--i)
using namespace std;
const int N=605,M=N*N;
const ll inf=1e18;
int m,V,q[M];ll l,a[N],b[N],f[M],g[M];
int cs[N][N];
void ins(int x,ll y,int z){
	fo(i,0,2*V)g[i]=f[i];
    if(x<0){
        fd(j,2*V,2*V+x+1){
            int h=1,t=0;
            for(int k=j;k>=0;k+=x){
                while(h<=t&&(k-q[h])/x>y)++h;
                if(h<=t)g[k]=max(g[k],f[q[h]]+((q[h]-k)/x)*z);
                //z=1,-
                while(h<=t&&f[q[t]]+(q[t]/x)*z<f[k]+(k/x)*z)--t;
                q[++t]=k;
            }
        }
    }
    else{
        fu(j,0,x){
            int h=1,t=0;
            for(int k=j;k<=2*V;k+=x){
                while(h<=t&&(k-q[h])/x>y)++h;
                if(h<=t)g[k]=max(g[k],f[q[h]]-((q[h]-k)/x)*z);
                while(h<=t&&f[q[t]]-(q[t]/x)*z<f[k]-(k/x)*z)--t;
                q[++t]=k;
            }
        }
    }
	fo(i,0,2*V)f[i]=g[i];
}
int main(){
    scanf("%d%lld",&m,&l);
    ll mn=0,mx=0,L=0;
    fo(i,-m,m){
        scanf("%lld",&a[i+m]);
        if(i<0)mn+=a[i+m]*i;
        else mx+=a[i+m]*i;
        L+=a[i+m]*i;b[i+m]=a[i+m];
    }
    if(l<mn||l>mx)return puts("impossible"),0;
    if(L>l){
        fd(i,m,1){
            ll t=min(b[i+m],(L-l)/i);
            b[i+m]-=t;L-=t*i;
        }
    }
    else{
        fo(i,-m,-1){
            ll t=min(b[i+m],(L-l)/i);
            b[i+m]-=t;L-=t*i;
        }
    }
    V=2*m*m;
    fo(i,0,2*V)f[i]=-inf;
    f[L-l+V]=0;
    fo(i,-m,m)f[L-l+V]+=b[i+m];
    fo(i,-m,m){
        ins(i,a[i+m]-b[i+m],i>0?1:-1);
        ins(-i,b[i+m],i>0?1:-1);
    }
    if(f[V]<0)puts("impossible");
    else printf("%lld",f[V]);
}
```
