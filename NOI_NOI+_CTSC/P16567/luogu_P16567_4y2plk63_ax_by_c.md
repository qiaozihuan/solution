若 $2a_1\ge a_n$，则只有 $b_n$ 被限制。再枚举 $b_0$（$a_0=1$），并预处理 $1\sim i$ 选了 $j$ 个数的方案数 $f_{i,j}$，即可使用组合数计算。其实是把对 $b_n$ 出现次数的枚举消掉了，可以用上指标求和或组合意义理解。

于是将 $a$ 取后缀 min 按照 $2a_l\ge a_r$ 贪心分段，段之间枚举 $b_{l-1}$ 的倍数用上述做法转移，时间复杂度 $O(V\log^2V)$。进行了一些卡常。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
using namespace std;
namespace c0dE1ng{
constexpr int mod=998244353,N=2e5+5,LN=19;
int frint(){int n=0;char c=getchar();while(!isdigit(c))c=getchar();while(isdigit(c))n=n*10+c-48,c=getchar();return n;}
void wrint(int x){if(x>9)wrint(x/10);putchar(x%10+48);}
void inc(int &x,int y){x+=y,x-=x>=mod?mod:0;}
int n,a[N],CC[LN][N],F[LN][N],o[N],f[N],g[N];
void main(){
    n=frint();rep(i,1,n)a[i]=frint();per(i,n-1,1)a[i]=min(a[i],a[i+1]);
    CC[0][0]=1;rep(i,1,n){CC[0][i]=1;rep(j,1,min(LN-1,i))CC[j][i]=CC[j][i-1],inc(CC[j][i],CC[j-1][i-1]);}
    F[1][1]=1;rep(i,1,LN-2)rep(x,1,a[n])for(int y=x*2;y<=a[n];y+=x)inc(F[i+1][y],F[i][x]);
    for(int x=a[n],k=n;x>=1;x--){while(k>1&&a[k-1]>=x)k--;o[x]=k;}
    a[0]=f[1]=1;rep(i,0,n-1){
        int j=i+1;while(j<n&&a[i+1]*2>=a[j+1])j++;
        copy_n(f+1,a[i],g+1);int l=j-i;
        rep(x,1,a[i]){
            for(int y=x*2,t=2;y<=a[j];y+=x,t++){
                if(y<=a[i]){
                    rep(p,2,LN-1)if(F[p][t])
                    inc(g[y],f[x]*1ll*F[p][t]%mod*CC[p-1][l]%mod);
                    else break;
                }
                else{
                    int v=l-(j-max(i+1,o[y])+1);
                    rep(p,2,LN-1)if(F[p][t]){
                        int w=0;if(p-1<=l){w+=CC[p-1][l];
                        if(p-1<=v)w+=mod-CC[p-1][v];}
                        inc(g[y],f[x]*1ll*F[p][t]%mod*w%mod);
                    }else break;
                }
            }
        }
        rep(x,1,a[j])f[x]=g[x],g[x]=0;i=j-1;
    }
    int ans=0;rep(i,1,a[n])inc(ans,f[i]);wrint(ans),putchar('\n');
}
}
int main(){
    // [[maybe_unused]]auto bot1=freopen("ascend.in","r",stdin);
    // [[maybe_unused]]auto bot2=freopen("ascend.out","w",stdout);
    auto _Tbe=TIME;c0dE1ng::main();auto _Ted=TIME;
    return cerr<<"\nTIME:"<<_Ted-_Tbe<<"ms\n",0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static ascend.cpp -o %;size %;./%
958434638
*/
```
