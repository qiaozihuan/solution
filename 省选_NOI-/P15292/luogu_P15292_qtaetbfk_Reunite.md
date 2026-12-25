先把 $A,B$ 两个位置插入到 $a_1$ 前面，顺序任意，作为强制钦定方便后续处理，然后 $n\leftarrow n+2$。考虑 dp，最朴素的思想是，设 $f_{i,j}$ 为当前完成到任务 $i$，另一个人还在 $a_j$ 的位置的最优解，转移是显然的。

$$f_{i,j}+|a_{i+1}-a_i|\rightarrow f_{i+1,j}$$

$$f_{i,j}+|a_{i+1}-a_j|\rightarrow f_{i+1,i}$$

注意到上面两个式子都有一些没利用到的性质，第一个类似直接继承，第二个的结果状态与 $j$ 无关，直接做很浪费。我们考虑能不能仅对第二个式子 dp，也就是对真正的状态变化的端点做。考虑优化，引入一个非常经典的思想：预支贡献。重新设计状态 $f_i$ 表示 **$[i,n]$ 都由一个人完成，且 $i-1$ 一定由另一个人完成**，不难发现这个状态完美利用了上面两个式子的特点。转移为：

$$f_i -|a_{j-1} -a_j|+|a_{i-1}-a_j| \rightarrow f_j $$

$$f_2=\sum_{i=3}^n |a_{i}-a_{i-1}|$$

注意到 $|a_{j-1}-a_j|$ 与 $i$ 无关，提到右边去，对值域拆去 $|a_{i-1}-a_j|$，即可把 $i,j$ 相关的项彻底分离。离散化后用前后缀的树状数组优化即可做到 $O(n\log_2 n)$。

目前是最优解兼最短解。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <cmath>
#define ll long long
using namespace std;

int n,m;
int a[300005];
int b[300005];
int c[300005];
ll f[300005];
ll t1[300005];
ll t2[300005];

inline void in(int &n){
    n=0;
    char c=getchar();bool ok=(c=='-');
    while(c<'0' || c>'9') c=getchar(),ok|=(c=='-');
    while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
    n=ok?-n:n;
    return ;
}

inline void add1(int x,ll k){while(x) t1[x]=min(t1[x],k),x^=x&-x;return ;}
inline void add2(int x,ll k){while(x<=m) t2[x]=min(t2[x],k),x+=x&-x;return ;}
inline ll ask1(int x){ll s=1e18;while(x<=m) s=min(s,t1[x]),x+=x&-x;return s;}
inline ll ask2(int x){ll s=1e18;while(x) s=min(s,t2[x]),x^=x&-x;return s;}

int main(){
    in(n);
    n+=2;
    in(a[1]),in(a[2]);
    for(int i=3;i<=n;i++) in(a[i]);
    for(int i=1;i<=n;i++) b[i]=a[i];
    sort(b+1,b+1+n);
    m=unique(b+1,b+1+n)-b-1;
    for(int i=1;i<=n;i++) c[i]=lower_bound(b+1,b+1+m,a[i])-b;
    memset(f,0x3f,sizeof(f));
    memset(t1,0x3f,sizeof(t1));
    memset(t2,0x3f,sizeof(t2));
    f[2]=0;
    ll ans=1e18;
    for(int i=3;i<=n;i++) f[2]+=abs(a[i]-a[i-1]);
    add1(c[1],f[2]+a[1]);
    add2(c[1],f[2]-a[1]);
    for(int i=3;i<=n;i++){
        f[i]=min(ask1(c[i])-a[i],ask2(c[i])+a[i])-abs(a[i-1]-a[i]);
        add1(c[i-1],f[i]+a[i-1]);
        add2(c[i-1],f[i]-a[i-1]);
    }
    for(int i=2;i<=n;i++) ans=min(ans,f[i]);
    printf("%lld\n",ans);

    return 0;
}
```
