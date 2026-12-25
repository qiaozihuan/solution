现在是 $2024$ 年，评测机速度大幅提升。

假设我们可以以某种手段计算出每个字符串的所有哈希值，并将它们存入桶中。记 $f_{i,j}$ 表示第 $i$ 个字符串有 $f_{i,j}$ 个为 $j$ 的哈希值。注意到期望的线性性，答案即为：

$$\sum_{j=0}^{P-1}\frac{x^n-\prod_{i=1}^n(x-f_{i,j})}{x^n}$$

暴力统计可以获得 $70$ 分，使用多项式多点求值可以通过。但是注意到数据范围较小、模数较小的特点，我们可以循环展开并多次乘法后才进行一次取模，可以通过这道题。


```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int N=7e4+3,P=65537;
template<class T1,class T2>void add(T1 &x,T2 y){if((x+=y)>=P)x-=P;}
template<class T1,class T2>void dlt(T1 &x,T2 y){if((x-=y)<0)x+=P;}
int K,n;
int h[31][N];
string s;
int main(){
    int u,v,w,x,y,z;
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>K>>n;
    for(int i=1;i<=n;++i){
        cin>>s;int len=s.size();
        for(int k=0;k<K;++k){
            ll w=0;
            int j=0;
            for(;j+14<len;j+=15){
                w=(w*k+s[j]-96);
                w=(w*k+s[j+1]-96);
                w=(w*k+s[j+2]-96)%P;
                w=(w*k+s[j+3]-96);
                w=(w*k+s[j+4]-96);
                w=(w*k+s[j+5]-96)%P;
                w=(w*k+s[j+6]-96);
                w=(w*k+s[j+7]-96);
                w=(w*k+s[j+8]-96)%P;
                w=(w*k+s[j+9]-96);
                w=(w*k+s[j+10]-96);
                w=(w*k+s[j+11]-96)%P;
                w=(w*k+s[j+12]-96);
                w=(w*k+s[j+13]-96);
                w=(w*k+s[j+14]-96)%P;
            }
            for(;j<len;++j)w=(w*k+s[j]-96)%P;
            ++h[i][w];
        }
    }
    auto fp=[&](ll a,ll b=P-2){ll ans=1;for(;b;b>>=1,a=a*a%P)if(b&1)ans=ans*a%P;return ans;};
    int ans=0,inv=fp(fp(K,n));
    for(int i=0;i<P;++i){
        int res=1;
        for(int j=1;j<=n;++j)
            res=1ll*res*(K-h[j][i])%P;
        ans=((ans+1-1ll*res*inv)%P+P)%P;
    }
    printf("%d\n",ans);
    return 0;
}
```
