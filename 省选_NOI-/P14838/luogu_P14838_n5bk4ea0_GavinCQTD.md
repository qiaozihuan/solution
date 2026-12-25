易发现对于 $1 \leq i \leq n$，都要保证 $a_i + a_{i+1} = 2^k$。题目要求为 $2$ 的奇次幂，若 $n$ 是偶数时，要求无法达到，所以 $n$ 必须是奇数。

对于正整数 $x$，若希望 $x + y = 2^k$，可以选取一个最小的 $k$，使得 $2^k > x$，然后取 $y = 2^k - x$。记 $f(x)$ 为固定 $x$ 下的 $y$。

则从 $m$ 出发，依次取 $f(m)$、$f(f(m))$、……。由于每一步都将当前数配成恰好一个 $2$ 的幂，因此这条链保证相邻和为 $2$ 的幂。

令 $u$ 代表去掉所有 $2$ 因子后的 $m$，则以 $u$ 为初始值时，该迭代链最终会到达 $1$，且收敛迅速。我们不妨设需要 $stp$ 步到达 $1$。

将从 $m$ 到 $1$ 的链向两侧对称展开，可以构造一个包含 $m$ 的环，环长为 $2 \times stp + 1$，且环上任意相邻两项和都为 $2$ 的幂。故最短能包含 $u$ 的奇环长度为 $2 \times stp + 1$。

若给定 $2 \times stp + 1 \leq n$，可以把该最短环按需在某处插入成对的数（例如插入两个 $p$，保证 $p + p = 2^k$）来扩展到任意更大的奇 $n$，同时保持相邻和为 $2$ 的幂性质，从而得到合法序列。因此 $2 \times stp + 1 \leq n$ 则可构造。

还有一个小细节，我们把所有 $a_i$ 写成形如 $x_i \times 2^{s_i}$ 的形式。这里我们引入 `v2` 函数这一概念，碍于篇幅不多讲，具体可以看[这篇文章](https://zhuanlan.zhihu.com/p/345495764)。$v_2(m)$ 必须是偶数，否则无解。因为题中要求所有相邻和的 `v2` 总和（即指数之和）为奇数。若 $v_2(m)$ 为奇数，会和环上其他 `v2` 的分布产生矛盾，故 $v_2(m)$ 必须是偶数。

```cpp
/******************************
 - @GavinCQTD
******************************/

#include <iostream>
#include <cassert>
using namespace std;
using ll = long long;
using ull = unsigned long long;
using ld = long double;

// #define LOCAL

// #START - misc/io.hpp
#include <iostream>
namespace Gavin{
    namespace Misc{
        namespace FastIO{
#ifndef LOCAL
            constexpr auto maxn=1<<20;
            char in[maxn],out[maxn],*p1=in,*p2=in,*p3=out;
            #define getchar() (p1==p2&&(p2=(p1=in)+fread(in,1,maxn,stdin),p1==p2)?EOF:*p1++)
            #define flush() (fwrite(out,1,p3-out,stdout))
            #define putchar(x) (p3==out+maxn&&(flush(),p3=out),*p3++=(x))
            class Flush{public:~Flush(){flush();}}_;
#endif
            namespace Internal{
                template<typename type>
                inline type read(type &x){
                    x=0;bool flag(0);char ch=getchar();
                    while(!isdigit(ch)) flag^=ch=='-',ch=getchar();
                    while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
                    return flag?x=-x:x;
                }
                template<typename type>
                inline void write(type x){
                    x<0?x=-x,putchar('-'):0;
                    static short Stack[50],top(0);
                    do Stack[++top]=x%10,x/=10;while(x);
                    while(top) putchar(Stack[top--]|48);
                }
                inline char read(char &x){do x=getchar();while(isspace(x));return x;}
                inline char write(const char &x){return putchar(x);}
                inline void read(char *x){static char ch;read(ch);do *(x++)=ch;while(!isspace(ch=getchar())&&~ch);}
                template<typename type>inline void write(type *x){while(*x)putchar(*(x++));}
                inline void read(std::string &x){static char ch;read(ch),x.clear();do x+=ch;while(!isspace(ch=getchar())&&~ch);}
                inline void write(const std::string &x){for(int i=0,len=x.length();i<len;++i)putchar(x[i]);}
                template<typename type,typename...T>inline void read(type &x,T&...y){read(x),read(y...);}
                template<typename type,typename...T>
                inline void write(const type &x,const T&...y){write(x),putchar(' '),write(y...),sizeof...(y)^1?0:putchar('\n');}
                template<typename type>
                inline void put(const type &x,bool flag=1){write(x),flag?putchar('\n'):putchar(' ');}
            }
#ifndef LOCAL
            #undef getchar
            #undef flush
            #undef putchar
#endif
        }
    }
}
// #END - misc/io.hpp

using namespace Gavin::Misc::FastIO::Internal;

ll calc(ull u){
    ll stp=0;
    while(u!=1){
        int bl=64-__builtin_clzll(u);
        ull pw=1ULL<<bl;
        u = pw - u;
        stp++;
    }
    return 2*stp+1;
}

int t,n;
ull m;

void solve(){
    read(n,m);

    if((n&1U)==0U){
        put("NO");
        return;
    }

    int r=__builtin_ctzll(m);
    if(r&1){
        put("NO");
        return;
    }

    ull u=m>>r;
    ll need=calc(u);
    if((ll)n>=need){
        put("YES");
    }
    else{
        put("NO");
    }
}

int main() {
    read(t);

    for(int i=1;i<=t;i++){
        solve();
    }

    return 0;
}

```
