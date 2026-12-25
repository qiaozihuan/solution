555，考场F了30pts，作题解以寄之。

容易发现当所有的 $x_i'$ 和所有的 $y_i'$ 相等时 $\max({|x_i'|+|y_i'|})$ 最小。那么我们可以枚举 $m\mod n$ 的值，记为 $i$，然后考虑对每一个 $i$ 计算出最小的 $m$，即计算出最小的 $j$，使得 $m=jn+i$。

以下记 $sx_i$ 为 $x_i$ 的前缀和，$sy_i$ 为 $y_i$ 的前缀和。

因为 $\sum \limits_{i=0}^{m-1} (x_i'+x_{i \bmod n})=x$

所以 $x'=\frac{x-j*sx_n-sx_i}{j*n+i}$。

同理 $y'=\frac{y-j*sy_n-sy_i}{j*n+i}$。

此时我们已经满足了前两个条件，接下来会发现第三个不等式转化为了以下的形式：$|x'|+|y'|\leq k$。

把 $x'$ 和 $y'$ 带入，会发现为绝对值不等式的形式。

$$|j*sx_n+sx_i-x|+|j*sy_n+sy_i-y|\leq k*(j*n+i)$$

把 $j$ 当作主元，枚举两个绝对值内的正负性，直接求解即可。时间复杂度 $O(n)$

**Tips: 注意不要使用负数除法，建议使用 double 的运算代替负数除法。**

Code:
```cpp
#include<bits/stdc++.h>
#define within :
#define LJY main
using namespace std;
typedef long long ll;
const int N=1e5+5;
inline int read(){
  char ch=getchar();int x=0,f=1;
  while(ch<'0'||ch>'9'){if(ch=='-') f=-1;ch=getchar();}
  while(ch>='0'&&ch<='9')
    x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
  return x*f;
}
const ll inf=9e18;
struct Segment{ll l,r;
bool empty(){return l>r;}};
//线段结构体，用来进行不等式的解的存储
Segment sol(ll k,ll b){
  if(k<0) return Segment{0,(ll)floor((double)(-b)/k)};
  if(k>0) return Segment{(ll)ceil((double)-b/k),inf};
  if(b>=0) return {0,inf};
  else return {inf,0};
}
//求kx+b>=0一类不等式的整数解
Segment operator&(Segment a,Segment b){return Segment{max(a.l,b.l),min(a.r,b.r)};}
ll n,k,x,y,a[N],b[N],sa[N],sb[N],ans;
void ljy(){
  //代码中下标整体右移了一位
  n=read();k=read();x=read();y=read();
  for(int i=1;i<=n;i++) a[i]=read(),b[i]=read();
  ans=inf;
  if(x==0&&y==0){puts("0");return;}
  for(int i=1;i<=n;i++){
    sa[i]=sa[i-1]+a[i];
    sb[i]=sb[i-1]+b[i];
  }//计算前缀和
  for(int i=0;i<n;i++){
    ll k1=sa[n],b1=sa[i]-x;
    ll k2=sb[n],b2=sb[i]-y;
    ll k3=k*n,b3=k*i;
    Segment p1=sol(k1,b1)&sol(k2,b2)&sol(k3-k1-k2,-b1-b2+b3);
    //两个均非负
    Segment p2=sol(-k1,-b1)&sol(k2,b2)&sol(k3+k1-k2,b1-b2+b3);
    
    Segment p3=sol(k1,b1)&sol(-k2,-b2)&sol(k3-k1+k2,-b1+b2+b3);
    //一负一正的两种情况
    Segment p4=sol(-k1,-b1)&sol(-k2,-b2)&sol(k3+k1+k2,b1+b2+b3);
    //两个均非正
    if(!p1.empty()) ans=min(ans,p1.l*n+i);
    if(!p2.empty()) ans=min(ans,p2.l*n+i);
    if(!p3.empty()) ans=min(ans,p3.l*n+i);
    if(!p4.empty()) ans=min(ans,p4.l*n+i);
  }if(ans!=inf) printf("%lld\n",ans);
  else puts("-1");
}
signed LJY(){int T=read();while(T--) ljy();return 0;}
```
