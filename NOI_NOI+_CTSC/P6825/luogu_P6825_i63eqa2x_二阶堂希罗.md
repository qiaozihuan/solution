$$\sum_{i = 1}^n \sum_{j = 1}^n \gcd(i,j)^{i + j}$$

$$=\sum_{k=1}^{n}\sum_{i=1}^{\lfloor \frac{n}{k}\rfloor}\sum_{j=1}^{\lfloor \frac{n}{k}\rfloor}[\gcd(i,j)=1]k^{k(i+j)}$$

$$=\sum_{k=1}^{n}\sum_{d=1}^{\lfloor \frac{n}{k}\rfloor}\mu(d)\sum_{i=1}^{\lfloor \frac{n}{kd}\rfloor}\sum_{j=1}^{\lfloor \frac{n}{kd}\rfloor}(k^{kd})^{(i+j)}$$

我们针对 $\sum_{i=1}^{\lfloor \frac{n}{kd}\rfloor}\sum_{j=1}^{\lfloor \frac{n}{kd}\rfloor}(k^{kd})^{(i+j)}$ 进行化简，化简后的结果为：

$$\sum_{i=1}^{\lfloor \frac{n}{kd}\rfloor}\sum_{j=1}^{\lfloor \frac{n}{kd}\rfloor}(k^{kd})^{(i+j)}=(\sum_{i=1}^{\lfloor \frac{n}{kd}\rfloor}k^{kd})^2$$

也就是一个等比数列求和的平方。

等比数列直接套公式会多一个 $\log p$，注意到等比数列可以倍增求和，但是本题 $\log^2$ 故不再阐述。

解决了这两个求和符号，前面的 $k,d$ 可以直接枚举，时间复杂度是调和级数的 $n\ln n$。线性筛筛出 $\mu$，即可求出答案。

::::info[代码]

```cpp
```cpp
#include<iostream>
#include<cstdio>
#define int long long
using namespace std;
int t,n,mod,p[1500005],tot,mu[1500005],add[1500005];
bool isp[1500005];
inline int f_pow(int a,int b){
    int res=1;
    while(b>0){
        if(b&1) res*=a,res%=mod;
        a*=a,a%=mod,b>>=1;
    }
    return res;
}
inline void getprime(){
    for(int i=2;i<=1500000;i++) isp[i]=1;mu[1]=1;
    for(int i=2;i<=1500000;i++){
        if(isp[i]) p[++tot]=i,mu[i]=-1;
        for(int j=1;j<=tot&&i*p[j]<=1500000;j++){
            isp[i*p[j]]=0;mu[i*p[j]]=mu[i]*mu[p[j]];
            if(i%p[j]==0){
                mu[i*p[j]]=0;
                break;
            }
        }
    }
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    cin>>t;
    getprime();
    while(t--){
        cin>>n>>mod;int ans=0;
        for(int k=1;k<=n;k++) add[k]=f_pow(k,k);
        for(int k=1;k<=n;k++){
            int p=1;
            for(int d=1;d<=n/k;d++){
                p*=add[k];p%=mod;
                if(mu[d]==0) continue;
                int cnt=(f_pow(p,n/(k*d))-1)*f_pow(p-1,mod-2);
                if(p==1) cnt=n/(k*d);
                cnt=(cnt%mod+mod)%mod;
                ans+=mu[d]*(p*cnt%mod)*(p*cnt%mod)%mod;ans%=mod;
            }
        }
        cout<<(ans+mod)%mod<<'\n';
    }
    return 0;
}
```

```

::::
