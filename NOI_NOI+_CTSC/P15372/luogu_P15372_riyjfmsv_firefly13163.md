# 前言

流萤赛高！！！

这里是一只一般路过的流萤厨子、睡到宇宙热寂的退役老登。

本题解参考[__ Aha __](https://www.luogu.com.cn/user/936717)老师的题解（[这里](https://www.luogu.com.cn/article/ozor1a8o)），旨在提供更加详细的内容。

# 正文

## 什么是欧拉函数

欧拉函数：$\varphi(x)$ 表示不超过 $x$ 且与 $x$ 互质的正整数个数。

这里我们给出题目要用到的一种欧拉函数的表示方式：

令 $n=\prod_{i=1}^{k}p_{i}^{a_i}$，其中，$p$ 表示 $n$ 的素因数，则有：

$$
\varphi(n)=n\prod_{i=1}^{k}(1-\frac{1}{p_i})
$$

:::info[证明]

这里我们采用概率事件的理念理解一下求解的过程：

对于每个素因数 $p$，在定义域内取到其倍数的概率是 $\frac{1}{p}$。

记“取到素因数 $a$ 的倍数”为事件 $A$，“取到素因数 $b$ 的倍数”为事件 $B$，$P(A)=\frac{1}{a}$,$P(B)=\frac{1}{b}$，显然，同时取到 $a,b$ 的倍数只可能是取到了 $ab$ 的倍数，其概率为 $P(AB)=\frac{1}{ab}=P(A)\cdot P(B)$，$A,B$ 相互独立，则 $\overline{A},\overline{B}$ 同样相互独立。

推广一下，对于 $n$ 的任意素因数，未取到其倍数与未取到其他素因数倍数的情况均独立，因此我们可以直接将所有未取到素因数 $p$ 的概率 $1-\frac{1}{p}$ 相乘，得到：“在定义域内，取不到任意一个素因数的倍数”的概率，即为：$\prod_{i=1}^{k}(1-\frac{1}{p_i})$，最后乘上 $n$ 得到数量：$\varphi(n)=n\prod_{i=1}^{k}(1-\frac{1}{p_i})$。

:::

## 什么是莫比乌斯函数

莫比乌斯函数的定义域也是正整数。

莫比乌斯函数：$\mu(x)$ 只有三种取值：

$x=1$ 时，$\mu(x)=1$。

令 $x=\prod_{i=1}^{k}p_{i}^{a_i}$，若 $\exists i$ 使得 $a_i>1$，则 $\mu(x)=0$，否则 $\mu(x)=(-1)^k$。

## 关于 $\Psi(x, y)$

关于 $\Psi(x, y)= \sum_{d \mid \gcd(x, y)} \frac{\mu^2(d)}{\varphi(d)}$，我们可以对它进行一些化简。

沿用一下原题解的定义，令 $g(n)=\sum_{d\mid n}\frac{\mu^2(d)}{\varphi(d)}$，我们观察一下 $\mu(d)$ 的性质，欸，若 $d$ 的唯一分解中存在指数大于1的，这一项就直接等于 $0$ 了。

那我们引入 $n$ 的素因数集合 $P$，即写出 $n$ 的唯一分解，$n=\prod_{i=1}^{k}p_{i}^{a_i}$，$P=\left\{p_1,p_2,\dots ,p_k\right\}$。

此时，取值不为 $0$ 的 $d$ 可以看作是从集合 $P$ 中选取若干个素因数 $p$ 相乘得到的。

我们重新写一下，非零项中，分子里的莫比乌斯函数经过平方后都是1，有：$g(n)=\sum_{d=\prod p,p\in P}\frac{1}{\varphi(d)}$。

此时我们要处理分母中的欧拉函数了。

欸，欧拉函数有一个很有用的性质：积性。

:::info[积性函数]

若对所有互质整数 $a,b$，满足 $f(ab)=f(a)f(b)$，则称函数 $f$ 为积性函数。

欧拉函数显然满足积性，对于原函数 $\varphi(n)$，可以考虑加入一个新的因数 $p'^{k}$ 得到 $n'$，此时 $\varphi(p'^{k})=p'^{k}(1-\frac{1}{p'})$，$p'$ 与 $n$ 的其他素因数均互质，将 $p'^{k}$ 代入 $\varphi(n)$ 的表达式可得证。

:::

欸，那我们把分母里的欧拉函数展开，有：

$g(n)=\sum_{d=\prod p,p\in P}\frac{1}{\prod \varphi(p)}$，再展开就是：$\sum_{d=\prod p,p\in P}\prod \frac{1}{(p-1)}$。

这个东西就相当于从素因数集合中选出所有的子集，对于每个子集 $S$，得到 $\prod_{p\in S}\frac{1}{p-1}$，最后加起来。

那我们根据乘法原理和一点点学习二项式的经验，将求和变成连乘 $\prod_{p\in P}(1+\frac{1}{p-1})$，“1”表示不选，“$\frac{1}{p-1}$”表示选择乘上去，这个式子的展开式可以不重不漏地表示和式中的每一项，因为通过组合是否选择 $p$，可以凑出所有 $n$ 的只由素因数相乘得到的因数 $d$。

ok，我们已经得到了 $g(n)=\prod_{p\in P}(1+\frac{1}{p-1})=\prod_{p\in P}\frac{p}{p-1}$，那最后一个式子是什么呢？不难发现，这是 $n$ 的欧拉函数取倒数之后乘上一个 $n$，即 $\frac{n}{\varphi(n)}$。

那么就得到了 $\Psi(x, y)=g(\gcd(x, y))=\frac{\gcd(x, y)}{\varphi(\gcd(x, y))}$。

## 关于 $E(l, r)$

$E(l, r)$ 给的定义太抽象了，我的超级智慧（手玩）告诉我 $E(l, r)=\varphi(\prod_{i=l}^{r}s_i)$，那该如何严谨地证明呢？

欸，先猜后证，这时候要上数学归纳法了。

:::info[数学归纳法]

通过证明初始情况下成立，并证明可以某状态可以由其局部状态证明成立（本题中，体现为分治结构），从而证明命题对全局状态均成立。

:::

首先对于 $l=r$，命题成立，$E(l,l)=\varphi(s_l)$。

对于 $l<r$，我们令 $\prod_{i=l}^{m}s_i=A,\prod_{i=m+1}^{r}=B$。

假设 $E(l,m)$ 和 $E(m+1,r)$ 均满足命题，即 $E(l,m)=\varphi(A),E(m+1)=\varphi(B)$，那么 $E(l,r)=\frac{\varphi(A)\varphi(B)\gcd(A, B)}{\varphi(\gcd(A, B))}$。

实际上右式就是 $\varphi(AB)$，即 $\varphi(\prod_{i=l}^{r}s_i)$。

:::info[证明]

我们令 $P_A,P_B$ 分别表示 $A,B$ 的素因数集合，$P_A\cup P_B$ 就是 $AB$ 的素因数集合，$P_A\cap P_B$ 就是 $\gcd(A, B)$ 的素因数集合。

对 $A$：$\varphi(A)=A\prod_{p\in P_A}(1-\frac{1}{p})$

对 $B$：$\varphi(B)=B\prod_{p\in P_B}(1-\frac{1}{p})$

直接将 $\varphi(A)$ 和 $\varphi(B)$ 相乘，得到的并不是 $\varphi(AB)$，因为 $\varphi(A)$ 和 $\varphi(B)$ 可能存在交集。

我们考虑容斥掉并集，这一重复算的部分可以用 $\gcd(A, B)$ 表示，$\varphi(\gcd(A, B))=\gcd(A, B)\prod_{p\in P_A\cap P_B}(1-\frac{1}{p})$。

我们要将这一部分除掉，但是直接除以 $\varphi(\gcd(A, B))$ 会多除一个 $\gcd(A, B)$，故最后乘上一个 $\gcd(A, B)$，有 $\varphi(AB)=\frac{\varphi(A)\varphi(B)\gcd(A, B)}{\varphi(\gcd(A, B))}$。

$A,B$ 互质时，$\gcd(A, B)$ 与 $\varphi(\gcd(A, B))$ 均为1，成立。

:::

## 关于 $k^{E(l, r)} \pmod{10^9+7}$

这个式子经过化简，就是 $k^{\varphi(\prod_{i=l}^rs_i)} \pmod{10^9+7}$。

模数是一个质数，但是我们知道指数的取模是要用到扩展欧拉定理的，在这里，由于底数 $k<10^9+7$，故必然互质，可以写成 $k^{\varphi(\prod_{i=l}^rs_i\pmod {10^9+6})} \pmod{10^9+7}$。

:::info[扩展欧拉定理]

对于 $a^k\pmod{m}$：

若 $\gcd(a, m)=1$，则 $a^k\equiv a^{k\bmod\varphi(m)}$。

若 $\gcd(a, m)\neq1$ 且 $k<\varphi(m)$，则无法对指数进行化简。

若 $\gcd(a, m)\neq1$ 且 $k\geq\varphi(m)$，则 $a^k\equiv a^{(k\bmod\varphi(m))+\varphi(m)}$。

本题中 $\varphi(10^9+7)=10^9+6$。

:::

我们在计算欧拉函数的时候会进行除法，但是 $10^9+6$ 并不是一个质数，这导致一些除数没有逆元。

## 关于数的表示方法

如何维护？

此时发挥惊人的注意力，注意到 $10^9+6=2\times500000003$，这两个数是互质的，那么我们可以维护结果对 $2$ 和 $5\times10^8+3$ 的取模后的结果，通过中国剩余定理还原出对 $10^9+6$ 取模后的结果。

这里我使用的是[扩展中国剩余定理(EXCRT)](https://www.luogu.com.cn/problem/P4777)，它可以解决模数不互质的情况，同时个人感觉也更好理解，可以去原题看一看。

具体的，令结果为 $x$，我们已知 $x\equiv m\pmod{2}$ 和 $x\equiv n\pmod{5\times10^8+3}$，可以解出 $x\bmod (\operatorname{lcm}(2,5\times10^8+3)=10^9+6)$ 的结果。

欸，此时我们转到了对两个非质数模数取模的结果上，但此时仍然不能直接求逆元，$s$ 的值域达到了 $10^9$，直接套快速幂是错误的。

这时候考虑上一点手法。

我们将一个数用两种方法进行表示：

1. $a_1\times 2^{k_1}$，这个数在模2下存在逆元，当且仅当$k_1=0$。
2. $a_2\times 500000003^{k_2}$，同样的，这个数在模$500000003$ 下存在逆元，当且仅当 $k_2=0$。

第一种表示方法不需要记录 $a_1$，因为只需要通过 $k_1$ 就能知道逆元的取值。

第二种表示方法需要记录 $a_2$，此时，如果 $k_2>0$，则逆元为 $0$；如果 $k_2=0$，则逆元为 $a_2$。

此时再合并两个数，就可以直接用快速幂求逆元了。

具体的，两个数相乘，$a$ 相乘，$k$ 相加；一个数除以另一个数，此时两个数 $a_2$ 均小于 $5\times10^8+3$，一定存在逆元，指数 $k$ 相减。

## 关于扫描线

对于一对询问 $l,r$，我们要求 $\varphi(\prod_{i=l}^rs_i)$。

令 $P$ 表示 $\prod_{i=l}^rs_i$ 的质因数集合，结果就是 $\prod_{i=l}^rs_i\times\prod_{p\in P}\frac{p-1}{p}$。

发现每种质因数 $p$ 只会贡献一次 $\frac{p}{p-1}$。

我们将询问挂到右端点上，从左往右扫，经过位置 $i$，就分解出 $s_i$ 的所有质因数，去掉上一个位置的贡献，挂到 $i$ 上。

具体的，对于某个质因数 $p$，$lst_p$ 表示扫描过程中 $p$ 最后一次出现的位置，在 $lst_p$ 处乘上一个 $\frac{p}{p-1}$，在当前位置上乘上一个 $\frac{p-1}{p}$，再将 $lst_p$ 记为 $i$。

## 关于分解质因数

对于一个数，分解质因数的时间复杂度是根号级别的。

我们要对 $n$ 个数分解质因数，$n$ 的数量级是 $10^5$，值域 $V$ 的数量级是 $10^9$，复杂度 $O(n\sqrt{V})$ 最坏会达到 $3\times 10^9$，这还只是分解质因数的复杂度。

预先筛一遍质数，运算次数也在 $3\times 10^8$ 左右，难以通过。

对于一个数 $x$，它不可能存在两个大于 $\sqrt{x}$ 的质因数，我们在分解质因数的过程中，动态地设置退出条件，使得枚举到的质数的平方始终小于当前的 $x$，那么只要 $x$ 存在一个质因数，单次分解质因数的复杂度就会大大降低。

但这样的算法是会被大质数卡掉的，对于一个数量级在 $10^9$ 的大质数，值域上的根号仍然会跑满。

因此我们先用Miller-Rabin素性测试判断质数。

:::info[Miller-Rabin素性测试]

如何判断一个数是否是质数。

根据费马小定理，我们知道若存在质数 $p$，取 $a$ 满足 $\gcd(a, p)=1$，那么 $a^{p-1}\equiv1\pmod{p}$。

但是存在一些和数同样满足这样的性质，这样的合数叫卡尔米切尔数。

因此 $p$ 满足费马测试仅是 $p$ 是质数的必要不充分条件。

而根据二次探测定理，若存在质数 $p$，且 $a^2\equiv1\pmod{p}$，则 $a\equiv1\pmod{p}$ 或 $a\equiv-1\pmod{p}$。

证明是简单的，由 $a^2\equiv1\pmod{p}$，$(a+1)(a-1)\equiv0\pmod{p}$，$p$ 不可能分解为两个小于 $p$ 的数的乘积，故 $p$ 必然整除 $(a+1)$ 或 $(a-1)$。

那么我们考虑这样测试 $n$ 是否是质数：

此时 $n$ 已经通过了费马测试。

我们对其进行多轮测试，每轮随机取一个底数 $a$。

先将 $n-1$ 写成 $d\times2^r$ 的形式，那么若 $n$ 是质数，则 $a^{d\times2^r}=a^{n-1}\equiv1\pmod{n}$。

那么根据二次探测原理 $a^{d\times2^{r-1}}$ 模 $n$ 会等于 $1$ 或 $n-1$。

我们从 $a^d$ 开始推，构造出一个序列 $\left\{a^{d\times2^0},a^{d\times2^1},\dots ,a^{d\times2^r}\right\}$。推到 $a^{d\times2^r}$ 时模 $n$ 的结果就是 $1$。我们假设 $a^{d\times 2^k}\equiv1\pmod{n}$，$k$ 为满足要求的最小整数，则 $a^{d\times 2^{k-1}}$ 模 $n$ 必然等于 $n-1$，$k=0$ 时也满足条件。

如果我们发现 $a^{d\times 2^{k-1}}$ 模 $n$ 的结果不是 $n-1$，那显然 $n$ 是一个合数。

反之，$n$ 通过了这轮测试。

为什么 Miller-Rabin 测试的准确率高呢，有一个结论是对于任意一个奇合数，在区间 $[2,n-1]$ 中，至少有 $\frac{3}{4}$ 的数能证明 $n$ 是合数。

证明什么的根本不会啊（惭愧），有没有群论巨犇（逃）。

那么 $k$ 轮测试后，误判的概率已经降到了 $(\frac{1}{4})^k$，可以视作确定性算法。

:::

这样差不多就可以通过了，如果还不放心，可以用 Phollard-Rho 分解质因数，这里不讲（实际是不会）。

## 关于代码

长得有点丑，见谅。

:::info[代码]

代码真的很丑。

:::

:::info[在这里]
```cpp
/*

01010101  01010  10101	 010101  01010101  0      1	    1
1           1	 0    0  1		 1		   1       0   0
01010101	0	 10101	 010101  01010101  0	    1 1
1			1	 01		 1		 1         1 	     0	
0		  	0	 1 01	 0		 0         0	     1
1		  10101  0  0101 101010  1         1010101   0

*/

#include <iostream>
#include <cstring>
#include <cstdio>
#include <algorithm>
#include <map>
#include <unordered_map>
#include <set>
#include <vector>
#include <queue>
#include <stack>
#include <random>
#include <time.h>
#include <array>
#include <iomanip>
#include <bitset>
#define pi pair<int,int>
#define fi first
#define se second
#define pc(x) __builtin_popcount(x)
// #define arr array<int,3>
// #define un unsigned
// #define ui unsigned int
#define int long long
// #define ll long long
// #define int short
// #define int __int128
// #define ll __int128
// #define i128 __int128
// #define db double
#define db long double
// #define re register

// #define IOSIZE (1<<20)
// char buf[IOSIZE],*p1=buf,*p2=buf;
// #define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,IOSIZE,stdin),p1 == p2)?EOF:*p1++)
// #define pc(x) putchar(x);
// inline int read(){int x=0;char c=gc();while(c<'0'||c>'9')c=gc();while(c>='0'&&c<='9')x=(x<<3)+(x<<1)+c-48,c=gc();return x;}
// inline void write(int x){if(x>9)write(x/10);pc(x%10+'0');}

using namespace std;

const int N=1e5+10,mod=1e9+7,MOD=5e8+3;

int n,m,a[N],p[N],minp[N],tot,ans[N],pos[N];
vector<pi> fac[N];
unordered_map<int,int> mp;
mt19937 rng(time(0));

struct que{
    int l,k,id;
};
vector<que> q[N];

inline int fastpow(int a,int b,int mod){
    int res=1;
    while(b){
        if(b&1){
            res=res*a%mod;
        }
        a=a*a%mod;
        b>>=1;
    }
    return res;
}

inline int inv(int a,int mod){
    return fastpow(a,mod-2,mod);
}

inline int get2(int x){
    return __builtin_ctz(x);
}

inline int exgcd(int a,int b,int &x,int &y){
    if(!b){
        x=1;
        y=0;
        return a;
    }
    int d=exgcd(b,a%b,y,x);
    y-=(a/b)*x;
    return d;
}

struct element{

    int v=1,k1=0,k2=0;

    element(){}

    element(int x){
        k2=get2(x);
        if(x%MOD==0){
            k1=1;
            x/=MOD;
        }
        v=x%MOD;
    }

    element operator * (const element &b) const{
        element res;
        res.v=v*b.v%MOD;
        res.k1=k1+b.k1;
        res.k2=k2+b.k2;
        return res;
    }

    element operator / (const element &b) const{
        element res;
        res.v=v*inv(b.v,MOD)%MOD;
        res.k1=k1-b.k1;
        res.k2=k2-b.k2;
        return res;
    }

    inline int get(){
        int res=0;
        int m=k2?0:1,n=k1?0:v;
        int x,y;
        exgcd(2,MOD,x,y);
        res=(2*(n-m)*x+m)%(mod-1);
        return res<0?res+mod-1:res;
    }

};

inline bool judge(int x){
    if(x==2||x==3){
        return true;
    }
    if(x==1||x%2==0){
        return false;
    }
    int d=x-1,r=0;
    while(!(d&1)){
        d>>=1;
        r++;
    }
    int k=10;
    while(k--){
        int a=rng()%x+1;
        if(a==1){
            continue;
        }
        if(fastpow(a,x-1,x)!=1){
            return false;
        }
        int X=fastpow(a,d,x);
        if(X==1){
            continue;
        }
        bool flag=false;
        for(int tim(1);tim<r;++tim){
            X=X*X%x;
            if(X==x-1){
                flag=true;
                break;
            }
        }
        if(!flag){
            return false;
        }
    }
    return true;
}

inline void init(){
    for(int i(2);i<N;++i){
        if(!minp[i]){
            minp[i]=i;
            p[++tot]=i;
            pos[i]=tot;
        }
        for(int j(1);j<=tot&&i*p[j]<N;++j){
            minp[i*p[j]]=p[j];
            if(i%p[j]==0){
                break;
            }
        }
    }
}

inline void calc(int id){
    int x=a[id];
    if(judge(x)){
        fac[id].push_back({x,1});
        return;
    }
    for(int i(1);p[i]*p[i]<=x;++i){
        if(x>1&&x<N){
            if(minp[x]){
                i=pos[minp[x]];
            }
        }
        if(x%p[i]==0){
            int cnt=0;
            while(x%p[i]==0){
                x/=p[i];
                cnt++;
            }
            fac[id].push_back({p[i],cnt});
        }
        if(p[i]*p[i]>=x){
            break;
        }
    }
    if(x!=1){
        fac[id].push_back({x,1});
    }
}

struct Segment_tree{

    #define ls(x) x<<1
    #define rs(x) x<<1|1
    #define val(x) tr[x].val
    
    struct node{
        element val;
    }tr[N<<2];

    inline void pushup(int p){
        val(p)=val(ls(p))*val(rs(p));
    }

    inline void build(int p,int pl,int pr){
        if(pl==pr){
            val(p)=(element)(a[pl]);
            return;
        }
        int mid=pl+pr>>1;
        build(ls(p),pl,mid);
        build(rs(p),mid+1,pr);
        pushup(p);
    }

    inline void modify(int p,int pl,int pr,int pos,element k,bool flag){
        if(pl==pr){
            if(flag){
                val(p)=val(p)*k;
            }
            else{
                val(p)=val(p)/k;
            }
            return;
        }
        int mid=pl+pr>>1;
        if(pos<=mid){
            modify(ls(p),pl,mid,pos,k,flag);
        }
        else{
            modify(rs(p),mid+1,pr,pos,k,flag);
        }
        pushup(p);
    }

    inline element query(int p,int pl,int pr,int l,int r){
        if(l<=pl&&r>=pr){
            return val(p);
        }
        int mid=pl+pr>>1;
        if(r<=mid){
            return query(ls(p),pl,mid,l,r);
        }
        if(l>mid){
            return query(rs(p),mid+1,pr,l,r);
        }
        return query(ls(p),pl,mid,l,r)*query(rs(p),mid+1,pr,l,r);
    }

    #undef ls
    #undef rs
    #undef val

}seg;

inline void sol(){
    init();
    mp.reserve(N<<1);
    cin>>n>>m;
    for(int i(1);i<=n;++i){
        cin>>a[i];
        calc(i);
    }
    for(int i(1),l,r,k;i<=m;++i){
        cin>>l>>r>>k;
        q[r].push_back((que){l,k,i});
    }
    seg.build(1,1,n);
    for(int i(1);i<=n;++i){
        for(auto x:fac[i]){
            int p=x.fi;
            element P(p),P_1(p-1);
            if(mp[p]){
                seg.modify(1,1,n,mp[p],P,1);
                seg.modify(1,1,n,mp[p],P_1,0);
            }
            mp[p]=i;
            seg.modify(1,1,n,i,P_1,1);
            seg.modify(1,1,n,i,P,0);
        }
        for(auto t:q[i]){
            int l=t.l,r=i,k=t.k;
            ans[t.id]=fastpow(k,seg.query(1,1,n,l,r).get(),mod);
        }
    }
    for(int i(1);i<=m;++i){
        cout<<ans[i]<<'\n';
    }
    return;
}

signed main(){
    // freopen("test.in","r",stdin);
    // freopen("test.out","w",stdout);
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    // cout<<setiosflags(ios::fixed)<<setprecision(2);
    // init();
    int T;
    // cin>>T;
    T=1;
    while(T--){
        sol();
    }
    return 0;
}
```

:::

# 后记

## 关于OI

组合没学好，被 noip 击杀了，这应该是最后一篇题解了（除非有流萤宝宝或者之后打赢复活赛）。

高一到高二，怎么一下就燃尽了呢？

## 关于流萤

一个很好很好的女孩，真的是很好很好的女孩。

如果可以，愿我们在清醒的现实再会。
