## 0

由于发明这个太难了，只记录做法。

离散化使 $V=O(n)$。

## init

按二进制位从高到低，每一轮维护当前位为 1 的个数前缀和，然后保留原顺序并将当前位为 0 的拉出来放到当前位为 1 的前面，时间复杂度 $O(n\log n)$。

需要支持小空间维护 01 数组前缀和，按 $w$ 分块可做到空间复杂度 $O(\frac{n\log n}{w})=O(n)$。

## rnk

按位求解，容易根据当前位的值及当前位 1 的个数求出贡献及变换后的区间。

## kth

按位求解，容易根据当前位 1 的个数求出当前位的值及变换后的区间与排名。

## code

因为这题压空间，可能不是很美观。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define LB lower_bound
#define pct __builtin_popcountll
using namespace std;
namespace ax_by_c{
typedef unsigned long long ull;
typedef unsigned int uint;
constexpr int N=4e6+5;
constexpr int LN=__lg(N)+1;
constexpr int M=(N>>6)+1;
constexpr uint mask_=0x5f3759dfu;uint seed_,lst_;inline uint rnd(){seed_^=lst_^mask_,seed_^=seed_<<13,seed_^=seed_>>7,seed_^=seed_<<17,seed_^=lst_^mask_;return seed_;}
struct DS1{
int n,m,s[M];ull b[M];
inline void Init1(int n_){rep(i,0,m=(n=n_)>>6)s[i]=b[i]=0;}
inline void set(int x){b[x>>6]|=1ull<<(x&63);}
inline void Init2(){s[0]=0;rep(i,1,m)s[i]=s[i-1]+pct(b[i-1]);}
inline int Q(int x){return pct(b[x>>6]&(2ull<<(x&63))-1)+s[x>>6];}
};
struct DS2{
int n;uint hsh[N],a[N],b[N];DS1 f[LN];int g[LN];
inline void Init(int n_){
    rep(i,1,n=n_)hsh[i]=a[i]=rnd();sort(hsh+1,hsh+1+n);copy_n(hsh+1,n,b+1);
    rep(i,1,n)hsh[a[i]=LB(hsh+1,hsh+1+n,a[i])-hsh]--;copy_n(b+1,n,hsh+1);
    per(j,LN-1,0){
        f[j].Init1(n);int cc[2]={0,n};rep(i,1,n)if(a[i]>>j&1)f[j].set(i);else cc[0]++;
        g[j]=cc[0],f[j].Init2();per(i,n,1)b[cc[a[i]>>j&1]--]=a[i];copy_n(b+1,n,a+1);
    }
}
inline uint kth(int l,int r,int k){
    l--;int res=0;per(j,LN-1,0){
        const int ql=f[j].Q(l),qr=f[j].Q(r),c=r-l-qr+ql;
        if(c>=k)l-=ql,r-=qr;else l=g[j]+ql,r=g[j]+qr,res|=1u<<j,k-=c;
    }
    return hsh[res];
}
inline int rnk(int l,int r,uint k){
    l--;int res=0;k=LB(hsh+1,hsh+1+n,k)-hsh;per(j,LN-1,0){
        const int ql=f[j].Q(l),qr=f[j].Q(r),c=r-l-qr+ql;
        if(k>>j&1)l=g[j]+ql,r=g[j]+qr,res+=c;else l-=ql,r-=qr;
    }
    return res+1;
}
}qwq;
int n,m;uint rres;
void main(){
    scanf("%d%d%u",&n,&m,&seed_);qwq.Init(n);
    rep(_,1,m){
        uint o=rnd()&1,l=rnd()%n+1,r=rnd()%n+1;if(l>r)swap(l,r);
        if(o){
            uint k=rnd()%(r-l+1)+1;
            lst_=qwq.kth(l,r,k);
        }
        else{
            uint k=rnd();
            lst_=qwq.rnk(l,r,k)-1;
        }
        rres^=lst_;
    }
    printf("%u\n",rres);
}
}
int main(){
    auto _Tbe=TIME;
    ax_by_c::main();
    auto _Ted=TIME;
    cerr<<"\nTIME:"<<_Ted-_Tbe<<'\n';
    return 0;
}
/*
ulimit -v 1048576;ulimit -s 1048576
g++ -O2 -std=c++14 -static A.cpp -o A.exe
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined A.cpp -o A.exe
size A.exe
./A.exe
./A.exe < A.in > A.out
g++ -O2 -std=c++14 -static A.cpp -o A.exe;size A.exe;./A.exe < A.in > A.out
*/
```
:::
