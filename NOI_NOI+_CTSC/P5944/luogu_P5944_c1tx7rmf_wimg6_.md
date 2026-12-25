注意到，一个人第 $i$ 轮的时候出圈等价于 $K\equiv f_i \pmod {n-j+1}$，其中 $f_i$ 表示第一轮该人所报的数。

为什么？首先，显而易见地，第 $i$ 轮时还会剩下 $n-i+1$ 个人。而一个人在第 $i$ 圈报到了 $K$，也就说明他在剩余 $n-i+1$ 个人的时候会报到 $K$，也就是 $K\equiv f_i \pmod {n-i+1}$。

其次，如何说明这个人不会在报到 $i$ 前出圈？我们不妨假设他会在第 $j(1\leq j<i)$ 轮出圈，那么就有 $K\equiv f_i \pmod {n-i+1}$ 并且 $K\equiv f_i \pmod {n-j+1}$。利用裴蜀定理，我们可以写出 $K=f_i+J(n-j+1)=f_i+I(n-i+1)$ 的形式，显然 $J=I\times \dfrac{n-i+1}{n-j+1}$。而 $j<i$，那么 $\dfrac{I\times (n-i+1)}{n-j+1}\notin \mathbb{Z}$ 也即 $J\notin \mathbb{Z}$，故假设不成立。

那么我们直接解 $K\equiv f_i \pmod {n-i+1}\ (1\leq i\leq n)$ 即可，之后用 `exCRT` 就可以轻松解决了！

```cpp
#include<bits/stdc++.h>
using namespace std;
long long n,s=1,now=1,ans,a[30],r[30],w[30],t[30],vis[30];
void exgcd(long long a,long long b,long long &d,long long &x,long long &y){
    if(!b){
        d=a,x=1,y=0;
        return ;
    }
    exgcd(b,a%b,d,y,x);
    y-=x*(a/b);
}
long long excrt(){
    long long m=w[1],p=r[1],d,x,y,f;
    for(long long i=2;i<n;i++){
        exgcd(m,w[i],d,x,y);
        if((r[i]-p)%d) return -1;
        //if(i==3) printf("%lld %lld\n",r[i]-p,d);
        f=w[i]/d,x*=(r[i]-p)/d;
        x%=f,x+=f,x%=f;
        p+=m*x;m/=d,m*=w[i],p%=m;
    }
    p%=m,p+=m,p%=m;
    if(!p) return m;
    return p;
}
int main(){
    scanf("%lld",&n);
    for(long long i=1;i<=n;i++)
        scanf("%lld",&a[i]),t[a[i]]=i,w[i]=n-i+1;
    for(long long i=1;i<n;i++)
        while(1){
            if(vis[now]){
                now%=n,now++;
                continue;
            }
            if(now==t[i]){
                r[i]=s,vis[t[i]]=1,s=1;
                break;
            }
            s++,now%=n,now++;
        }
    //for(long long i=1;i<=n;i++)
    //    printf("%lld ",r[i]);
    ans=excrt();
    if(ans==-1) return !printf("NIE");
    return !printf("%lld",ans);
}
```

**更新日志**

更新了取模的格式。
