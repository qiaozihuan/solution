先考虑有标号无根树计数，设 $f(n,0/1/2)$ 表示根的颜色为红、蓝、黄，且**子树**大小为 $n$ 的方案数，$g(n,i)$ 表示选出 $i$ 个子树且子树大小的总和为 $n$ 的方案数，$h(n,i)$ 表示选出 $i$ 个子树且子树大小的总和为 $n$ 、子树的根的颜色不为的黄色方案数。

显然 $f(n,0)=\sum_{i=0}^{3}g_{n-1,i}$,，$f(n,1)=\sum_{i=0}^{2}g_{n-1,i}$，$f(n,2)=\sum_{i=0}^{2}h_{n-1,i}$，然后用 $f(n,i)$ 来更新 $g$ 和 $h$，这里以 $g$ 为例，根据隔板法，从 $n$ 个数中选出 $k$ 个数的方案数为 $\binom{n+k-1}{k}$，则 $g(a,b)=g(a,b)+\sum g(a-in,b-i)\binom{f(n,0)+f(n,1)+f(n,2)+i-1}{i}$。

然后考虑**无标号无根树**计数：考虑以重心为根，每个子树的大小均小于等于 $n/2$，然后若 $n$ 为偶数，则子树大小为 $n/2$ 的情况会重复计数，再减去即可。

```cpp
// qwq
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
constexpr int N=5002;
int f[N][3],g[N][5],h[N][4],n,mo,inv[6];
inline void suf(int &x,int y){(x+=y)>=mo&&(x-=mo);}
inline void sub(int &x,int y){(x-=y)<0&&(x+=mo);}
int main(){
    cin>>n>>mo,g[0][0]=h[0][0]=1,inv[1]=1;
    for(int i=2;i<6;i++)inv[i]=(ll)inv[mo%i]*(mo-mo/i)%mo;
    for(int m=1;m<=n/2;m++){
        for(int j:{0,1,2})
            suf(f[m][1],g[m-1][j]),
            suf(f[m][2],h[m-1][j]);
        f[m][0]=(f[m][1]+g[m-1][3])%mo;
        //for(int j:{0,1,2})cout<<f[m][j]<<' ';
        int x[5],w=(f[m][0]+f[m][1])%mo; x[0]=1;
        for(int i=0;i<3;i++)x[i+1]=(ll)x[i]*(w+i)%mo*inv[i+1]%mo;//,cout<<x[i+1]<<' ';
        for(int i=3;i;i--)for(int j=n-1;j>=m;j--)
            for(int s=1,k=j/m;s<=i&&s<=k;s++)
                suf(h[j][i],(ll)h[j-s*m][i-s]*x[s]%mo);//,cout<<h[i][j]<<' ';
        w=(w+f[m][2])%mo; x[0]=1;
        for(int i=0;i<4;i++)x[i+1]=(ll)x[i]*(w+i)%mo*inv[i+1]%mo;//,cout<<x[i+1]<<' ';
        for(int i=4;i;i--)for(int j=n-1;j>=m;j--)
            for(int s=1,k=j/m;s<=i&&s<=k;s++)
                suf(g[j][i],(ll)g[j-s*m][i-s]*x[s]%mo);//,cout<<g[i][j]<<' ';
        //cout<<endl;
    }
    int ans=0;
    for(int i=0;i<=3;i++)
        suf(ans,(2ll*g[n-1][i]%mo+h[n-1][i])%mo);
    suf(ans,g[n-1][4]);
    //cout<<ans<<endl;
    if(n%2==0){
        int tmp=(f[n/2][0]+f[n/2][1])%mo;
        tmp=((ll)tmp*(tmp-1)/2ll%mo+(ll)tmp*f[n/2][2]%mo)%mo;
        sub(ans,tmp);
    }
    cout<<ans<<endl;
    return 0;
}
```
