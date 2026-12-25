假设只有一个求和，对于 $i\in[0,n)$，我们可以把 $i\operatorname{xor}x$ 分为 $\operatorname{popcount(i)}$ 个区间：枚举 $i,x$ 的 LCP，在 $x$ 的某个为 $1$ 的位上钦定 $i$ 为 $0$，更低的位自由。则异或 $x$ 后更低的位仍然自由选，这一位及以上固定。

类似地，钦定 $i$ 的第 $a$ 位和 $j$ 的第 $b$ 位，不妨设 $a\geq b$，则 $a$ 位及以上固定，$a-1\sim b$ 位 $i$ 可以自由选，$b$ 位以下 $i,j$ 都自由选。异或 $x$ 后，可以视作 $a-1$ 位以下都自由选，每个数会被算 $2^b$ 次。注意到这个区间只和 $\max(a,b)$ 和 $[a\ne b]$ 有关，因此最后只有 $O(\log n)$ 次区间求和。枚举 $\max(a,b)$，假设 $a>b$，则每个 $b$ 产生 $2^b$ 次，这个区间被算的次数就是 $m$ 低于 $a$ 位的部分，$a<b$ 同理，$a=b$ 单独算。

约数个数前缀和是经典问题，容易 $O(\sqrt n)$ 整除分块。更好的做法是启动 DIVCNT1，有 $O(\sqrt[3]n\log n)$ 做法。总复杂度 $O(\sqrt[3]n\log^2n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=998244353;
int ans,top;
long long n,m,x;
struct vec{
  long long x,y;
}st[1005];
int f(long long n,long long ans=0){
  long long bn=sqrt(n),bn1=cbrt(n),x=n/bn,y=bn+1;
  top=0,st[++top]=(vec){1,0},st[++top]=(vec){1,1};
  while(1){
    vec l=st[top],r=st[--top];
    while((x+l.x)*(y-l.y)>n)ans+=x*l.y+(l.x-1)*(l.y+1)/2,x+=l.x,y-=l.y;
    if(y<=bn1)break;
    while((x+r.x)*(y-r.y)<=n)l=r,r=st[--top];
    while(1){
      vec mid=(vec){l.x+r.x,l.y+r.y};
      if((x+mid.x)*(y-mid.y)>n)r=mid,st[++top]=r;
      else{
        if(n*r.x<=(x+mid.x)*(x+mid.x)*r.y)break;
        l=mid;
      }
    }
  }
  for(int i=1;i<y;i++)ans+=n/i;
  return (2*ans-bn*bn)%mod;
}
int main(){
  cin>>n>>m>>x,n++,m++;
  for(int i=max(__lg(n),__lg(m));i>=0;i--){
    if(n>>i&1||m>>i&1)ans=(ans+((n>>i&1)*(m&((1ll<<i)-1))+(m>>i&1)*(n&((1ll<<i)-1)))%mod*(f((n^m^x^1ll<<i)|((1ll<<i)-1))-f(((n^m^x^1ll<<i)|((1ll<<i)-1))-(1ll<<i))+mod))%mod;
    if(n>>i&1&&m>>i&1)ans=(ans+(1ll<<i)%mod*(f((n^m^x)|((1ll<<i)-1))-f(((n^m^x)|((1ll<<i)-1))-(1ll<<i))+mod))%mod;
  }
  return cout<<ans<<'\n',0;
}
```
