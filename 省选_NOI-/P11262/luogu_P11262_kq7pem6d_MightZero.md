本题解参考了官方题解的解法。

### Solution

首先，对于判断两个序列重排后能否相等，可以使用和哈希；即对于序列 $A=\{a_1,a_2,\cdots,a_n\}$，设 $H(A)=\sum_{i=1}^{n}{a_i^M}$，$M$ 为常量；在不考虑碰撞的情况下，$A=B$ 当且仅当 $H(A)=H(B)$。

对于题目给出的查询，先假设两个序列相似；由于两个相似的序列重排后最多只有一个元素不同，可以设重排后两个序列分别为 $A=\{a_1,a_2,\cdots,a_{L-1},x\}$ 和 $B=\{a_1,a_2,\cdots,a_{L-1},y\}$。考虑求出 $A$ 与 $B$ 中所有元素的异或和，由于异或的性质，最终的结果必定是 $x\oplus y$。因为 $x\neq y$，$x\oplus y$ 的二进制表示中必然有某一位为 $1$；考虑这个 $1$ 的意义：它只会出现在 $x$ 与 $y$ 二者之一中。那么为了得到 $x$ 或 $y$ 之一，只需要任取 $x\oplus y$ 中某个为 $1$ 的二进制位，求 $A$ 和 $B$ 中所有这一个二进制位为 $1$ 的数的异或和，同样由于异或的性质，所有的 $a_i$ 都会被消去，而由于 $x$ 与 $y$ 中只有一个数的这一个二进制位的值为 $1$，最后剩下的就是 $x$ 或 $y$ 之一。将结果与前面得到的 $x\oplus y$ 异或即可得到另一个数。

得到 $x$ 和 $y$ 后，判定剩余的数是否相等就很简单了：判断 $H(A)-H(\{x\})$ 是否等于 $H(B)-H(\{y\})$ 即可。由于求出的 $x,y$ 顺序不固定，需要交换两者再做一次判定。（异或和本身也可以当作哈希来判定相等，但是碰撞概率比较高）

具体实现上可以通过预处理前缀异或和将单次查询复杂度优化到近似 $O(1)$。

### Code

```cpp
#include<bits/stdc++.h>
#define loop(x,l,r) for(ll (x) = (l);(x)<=(r);++(x))
#define rloop(x,l,r) for(ll (x) = (r);(x)>=(l);--(x))
#define elif else if
using namespace std;
using ll = long long;
using ull = unsigned ll;
inline ll read()
{
    ll x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x*=10;x+=ch-'0';ch=getchar();}
    return x*f;
}
inline void write(ll x)
{
    if(x<0){putchar('-');x=-x;}
    if(x%10==x){putchar(x+'0');return;}
    write(x/10);putchar(x%10+'0');
}
const ll N=2e5+5,M=7,C=32;
ll n,q,a[N];
ull ph[N];
ll pxc[N][C],px[N];
ull mpw(ll a,ll x)
{
    ull res=1,tmp=a;
    while(x)
    {
        if(x&1)res=res*tmp;
        tmp=tmp*tmp,x>>=1;
    }
    return res;
}
signed main()
{
    n=read(),q=read();
    loop(i,1,n)a[i]=read();
    loop(i,1,n)
    {
        ph[i]=ph[i-1]+(mpw(a[i],M));
        px[i]=px[i-1]^a[i];
        loop(j,0,C-1)
        {
            pxc[i][j]=pxc[i-1][j];
            if(a[i]&(1LL<<j))pxc[i][j]^=a[i];
        }
    }
    while(q--)
    {
        ll la=read(),ra=read(),lb=read(),rb=read();
        ll xr=px[ra]^px[la-1]^px[rb]^px[lb-1];
        if(!xr)
        {
            puts("NE");
            continue;
        }
        ll va,vb;
        loop(j,0,C-1)if(xr&(1LL<<j))
        {
            va=pxc[ra][j]^pxc[la-1][j]^pxc[rb][j]^pxc[lb-1][j];
            break;
        }
        vb=xr^va;
        ull pwa=mpw(va,M),pwb=mpw(vb,M);
        if((ph[ra]-ph[la-1]-pwa==ph[rb]-ph[lb-1]-pwb)||(ph[ra]-ph[la-1]-pwb==ph[rb]-ph[lb-1]-pwa))puts("DA");
        else puts("NE");
    }
    return 0;
}
```
