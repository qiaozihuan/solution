来一点恶心丑陋的做法。

设 $f_{n,l,r}$ 表示考虑前 $n$ 个，第 $n$ 个刷在区间 $\left[l,r\right]$ 上的方案数。考虑容斥。不考虑题目限制，则 $f_{n,l,r}=f_{n-1,1,m}$。减去两侧不交区间的贡献：

$$f_{n,l,r}=f_{n-1,1,m}-\sum_{i=l}^{l-1} \sum_{j=i}^{l-1} f_{n,i,j}+\sum_{i=r+1}^m \sum_{j=i}^m f_{n,i,j}$$

记：$g_{n,l,r}=\sum_{i=l}^r\sum_{j=i}^r f_{n,i,j}$，于是有：

$$f_{n,l,r}=f_{n-1,1,m}-g_{n,1,l-1}-g_{n,r+1,m}$$

$$g_{n,l,r}=\sum_{i=l}^r\sum_{j=i}^r f_{n-1,1,m}-g_{n,1,i-1}-g_{n,j+1,m}$$

$$g_{n,l,r}=\frac{(r-l+1)(r-l+2)}{2}f_{n-1,1,m}-\sum_{i=l}^r g_{n,1,i-1}(r-i+1)-\sum_{i=l}^r g_{n,j+1,m}(i-l+1)$$

第一块式子容易维护，后面两块拆为：

$$(r+1)\sum_{i=l}^r g_{n,1,i-1}+\sum_{i=l}^r g_{n,1,i-1}i+(1-l)\sum_{i=l}^r g_{n,j+1,m}+\sum_{i=l}^r g_{n,j+1,m}i$$

于是只用维护前后缀。转移的时候前缀和优化即可。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e7+3;
int P;
template<class T1,class T2>void add(T1 &x,T2 y){if((x+=y)>=P)x-=P;}
template<class T1,class T2>void dlt(T1 &x,T2 y){if((x-=y)<0)x+=P;}
int n,m;
int f[N],g[N],s1[N],s2[N],s3[N],s4[N];
static inline void up(int &x){if(x<0)x+=P;}
int main(){
    int u,v,w,x,y,z;
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>m>>P;
    for(int i=1;i<=m;++i){
        f[i]=1ll*i*(i+1)/2%P;
        int k=m-i+1;
        g[i]=1ll*k*(k+1)/2%P;
    }
    for(int k=2;k<=n;++k){
        int sum=f[m];
        for(int i=1;i<=m;++i){
            s1[i]=(s1[i-1]+f[i-1])%P;
            s2[i]=(s2[i-1]+1ll*f[i-1]*i)%P;
            s3[i]=(s3[i-1]+g[i+1])%P;
            s4[i]=(s4[i-1]+1ll*g[i+1]*i)%P;
        }
        for(int i=1;i<=m;++i){
            f[i]=1ll*i*(i+1)/2%P*sum%P;
            f[i]=(f[i]-(i+1ll)*s1[i]+s2[i]-s4[i])%P;
            up(f[i]);
            int k=m-i+1;
            g[i]=1ll*k*(k+1)/2%P*sum%P;
            g[i]=(g[i]-(m+1ll)*(s1[m]-s1[i-1])+s2[m]-s2[i-1]+(i-1ll)*(s3[m]-s3[i-1])-(s4[m]-s4[i-1]))%P;
            up(g[i]);
        }
    }
    printf("%d\n",f[m]);
    return 0;
}
```
