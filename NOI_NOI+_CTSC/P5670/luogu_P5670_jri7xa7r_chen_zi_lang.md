# 题解：P5670 秘籍-反复异或

# [题目传送门](https://www.luogu.com.cn/problem/P5670)

## 一、题面描述

维护一个长度为 $n$ 的序列，支持：

1. `1 l r x`：将 $[l,r]$ 内的所有数加上 $x$；
2. `2 l r`：查询 $[l,r]$ 内所有数的异或和，并只保留后 $m$ 个二进制位（即对 $2^m$ 取模）。

:::info[数据范围]
$1 \le n,q \le 10^5$，$1 \le m \le 10$，$0 \le a_i,x < 2^m$。
:::

## 二、思路解析

区间加和区间异或和放在一起，第一反应肯定是线段树维护区间异或和再套区间加法。但异或和不满足区间加法，$(a+x)\oplus(b+x)$ 跟 $a\oplus b$ 之间没有简单的平移关系，所以直接维护是行不通的。

那 $m \le 10$ 意味着什么？注意到值域只有 $2^m \le 1024$，所有数都落在 $[0, 2^m-1]$ 里，至多 $1024$ 种取值。

再结合异或的抵消性质 $a\oplus a=0$，一个区间内每个数出现次数的奇偶性，就决定了该区间的异或和，具体出现几次并不重要。

所以我们可以维护一个长度为 $2^m$ 的状态桶，第 $i$ 位为 $1$ 表示数值 $i$ 出现了奇数次，为 $0$ 表示偶数次。

于是，三种操作在桶上都可以非常自然地处理：

- 合并两个区间：按位异或，奇 $+$ 奇 $=$ 偶，奇 $+$ 偶 $=$ 奇；
- 区间加 $x$：每个数都加 $x$，相当于桶在模 $2^m$ 的环上循环平移 $x$ 位；
- 查询：桶里为 $1$ 的下标就是出现了奇数次的数，把它们全异或起来。

这些操作只需要桶套线段树就完事了，但麻烦的是怎么存这个桶。

一开始肯定想直接开个 `bool` 数组，但 `bool` 在我们~亲爱的~ C++ 里占 $1$ 字节，光这一项就 $400005 \times 1024 \approx 400$ MB，显然会 MLE。

相比之下，用 `bitset<1024>` 来存就优美多了，每个节点只占 128 字节，总共约 50 MB，内存只有原来 bool 数组写法的 $\frac{1}{8}$，MLE 解决了。但 `bitset` 没有内置循环平移，只能手写，得扫 1024 个位；查询时合并结果桶也要逐位访问，每次位访问都是重载函数调用；区间合并也在底层逐位循环。常数叠起来太大，TLE 几乎是必然的。

所以我们只能手写 bitset。考虑用 64 位无符号整数数组存，1024 位就是 16 个 64 位整数。合并两个桶直接按 64 位异或，不用逐位更新。循环平移因为长度是 2 的幂，取模可以换成按位与，块内移位用位运算拼接。查询时也不用把 1024 位走完，先找到最低位的 1，把它消掉，只遍历真正出现了奇数次的元素。

:::info[PS：有关 `__builtin_ctzll` 函数]
`__builtin_ctzll(x)` 返回 `unsigned long long` 类型 $x$ 最低位 $1$ 的下标（即末尾连续 $0$ 的个数）。$x=0$ 时行为未定义，所以只能对非零值调用。
:::

这样一来，合并转化为一条 64 位的异或操作，平移操作变成块内位运算的拼接，查询也只用碰真正出现了奇数次的元素，原来那三个拖慢常数的问题全都被我们解决了。

再往下就是纯卡常部分了，手写快读快写、~万恶的~指令集，能压一点是一点，毕竟：  
  
![](https://cdn.luogu.com.cn/upload/image_hosting/zust95yl.webp)

## 三、代码

:::info[版本 $1$：bool 数组（MLE $30$ pts）]
[record](https://www.luogu.com.cn/record/310071642)  
最直观的想法，用 bool 数组模拟，`bool` 在内存里占 $1$ 字节，$400005 \times 1024 \approx 400$ MB，本题内存限制为 $256$ MB，在这样的内存限制下显然是会爆掉的。。。
```cpp
#include <bits/stdc++.h>
using namespace std;
int n,m,q,len,f[400005];
bool tree[400005][1024];
void init(int rt,int l,int r){
    if(l==r){
        int x;
        cin>>x;
        tree[rt][x]=1;
        return;
    }
    int mid=(l+r)>>1;
    init(rt<<1,l,mid),init(rt<<1|1,mid+1,r);
    for(int i=0;i<len;i++)tree[rt][i]=tree[rt<<1][i]^tree[rt<<1|1][i];
}
void shift(bool *a,int v){//循环平移 v 位
    bool b[1024];
    for(int i=0;i<len;i++)b[(i+v)%len]=a[i];
    for(int i=0;i<len;i++)a[i]=b[i];
}
void push_down(int rt){
    if(f[rt]){
        shift(tree[rt<<1],f[rt]),shift(tree[rt<<1|1],f[rt]);
        f[rt<<1]=(f[rt<<1]+f[rt])%len,f[rt<<1|1]=(f[rt<<1|1]+f[rt])%len;
        f[rt]=0;
    }
}
void update(int rt,int l,int r,int L,int R,int v){
    if(L<=l&&r<=R){
        shift(tree[rt],v),f[rt]=(f[rt]+v)%len;
        return;
    }
    push_down(rt);
    int mid=(l+r)>>1;
    if(L<=mid)update(rt<<1,l,mid,L,R,v);
    if(R>mid)update(rt<<1|1,mid+1,r,L,R,v);
    for(int i=0;i<len;i++)tree[rt][i]=tree[rt<<1][i]^tree[rt<<1|1][i];
}
void query(int rt,int l,int r,int L,int R,bool *res){
    if(L<=l&&r<=R){
        for(int i=0;i<len;i++)res[i]^=tree[rt][i];
        return;
    }
    push_down(rt);
    int mid=(l+r)>>1;
    if(L<=mid)query(rt<<1,l,mid,L,R,res);
    if(R>mid)query(rt<<1|1,mid+1,r,L,R,res);
}
int main(){
    ios::sync_with_stdio(false);//IO优化
    cin.tie(nullptr);
    cout.tie(nullptr);
    cin>>n>>m>>q;
    len=1<<m;
    init(1,1,n);
    while(q--){
        int op,l,r;
        cin>>op>>l>>r;
        if(op==1){
            int x;
            cin>>x;
            update(1,1,n,l,r,x);
        }else{
            bool res[1024]={0};
            query(1,1,n,l,r,res);
            int ans=0;
            for(int i=0;i<len;i++)if(res[i])ans^=i;
            cout<<ans<<endl;
        }
    }
    return 0;
}
```
:::

:::info[版本 $2$：STL bitset（TLE $40$ pts）]
[record](https://www.luogu.com.cn/record/310073009)  
换成 `bitset<1024>` 后每个节点只占 $128$ 字节，总内存降到 $50$ MB，MLE 解决了。但循环平移要手写 $1024$ 次循环，查询时 `res[i]` 每次都是重载函数调用，合并也在底层循环，常数巨大，直接 TLE。
```cpp
#include <bits/stdc++.h>
using namespace std;
int n,m,q,len,f[400005];
bitset<1024>tree[400005];
inline void shift(bitset<1024>&a,int v){//循环平移 v 位
    if(!v)return;
    if(len==1024){//满位情况可以直接移位
        a=(a<<v)|(a>>(1024-v));
        return;
    }
    bitset<1024>b;
    for(int i=0;i<len;i++)b[(i+v)%len]=a[i];
    a=b;
}
inline void push_down(int rt){
    if(f[rt]){
        shift(tree[rt<<1],f[rt]),shift(tree[rt<<1|1],f[rt]);
        f[rt<<1]=(f[rt<<1]+f[rt])%len,f[rt<<1|1]=(f[rt<<1|1]+f[rt])%len;
        f[rt]=0;
    }
}
void init(int rt,int l,int r){
    if(l==r){
        int x;
        cin>>x;
        tree[rt][x]=1;
        return;
    }
    int mid=(l+r)>>1;
    init(rt<<1,l,mid),init(rt<<1|1,mid+1,r);
    tree[rt]=tree[rt<<1]^tree[rt<<1|1];
}
void update(int rt,int l,int r,int L,int R,int v){
    if(L<=l&&r<=R){
        shift(tree[rt],v),f[rt]=(f[rt]+v)%len;
        return;
    }
    push_down(rt);
    int mid=(l+r)>>1;
    if(L<=mid)update(rt<<1,l,mid,L,R,v);
    if(R>mid)update(rt<<1|1,mid+1,r,L,R,v);
    tree[rt]=tree[rt<<1]^tree[rt<<1|1];
}
void query(int rt,int l,int r,int L,int R,bitset<1024>&res){
    if(L<=l&&r<=R){
        res^=tree[rt];
        return;
    }
    push_down(rt);
    int mid=(l+r)>>1;
    if(L<=mid)query(rt<<1,l,mid,L,R,res);
    if(R>mid)query(rt<<1|1,mid+1,r,L,R,res);
}
int main(){
    ios::sync_with_stdio(false);//IO优化
    cin.tie(nullptr);
    cout.tie(nullptr);
    cin>>n>>m>>q;
    len=1<<m;
    init(1,1,n);
    while(q--){
        int op,l,r;
        cin>>op>>l>>r;
        if(op==1){
            int x;
            cin>>x;
            update(1,1,n,l,r,x);
        }else{
            bitset<1024>res;
            query(1,1,n,l,r,res);
            int ans=0;
            for(int i=0;i<len;i++)if(res[i])ans^=i;
            cout<<ans<<endl;
        }
    }
    return 0;
}
```
:::

:::info[版本 $3$：手写 bitset（AC $100$ pts）]{open}
用 `unsigned long long` 数组手写 bitset，$1024$ 位就是 $16$ 个 `ull`。合并直接按 $64$ 位异或，循环平移用块内移位拼接，查询用 `__builtin_ctzll` 只遍历出现了奇数次的元素。
```cpp
#include <bits/stdc++.h>
#define endl '\n'
#define ull unsigned long long
using namespace std;
int n,m,q,l,r,x,ans,len,k,mask,f[400005];
ull tree[400005][16];
inline void shift(ull *a,int v){//循环平移 v 位
    if(!v)return;
    if(k==1){//只有一个 ull
        a[0]=(a[0]<<v|a[0]>>(len-v))&(len<64?((1ull<<len)-1):~0ull);
        return;
    }
    int x=v>>6,y=v&63;
    ull b[16];
    for(int i=0;i<k;i++)b[i]=y?(a[(i-x)&(k-1)]<<y|a[(i-x-1)&(k-1)]>>(64-y)):a[(i-x)&(k-1)];
    for(int i=0;i<k;i++)a[i]=b[i];
}
inline void push_down(int rt){
    if(f[rt]){
        shift(tree[rt<<1],f[rt]),shift(tree[rt<<1|1],f[rt]);
        f[rt<<1]=(f[rt<<1]+f[rt])&mask,f[rt<<1|1]=(f[rt<<1|1]+f[rt])&mask;
        f[rt]=0;
    }
}
void init(int rt,int l,int r){
    if(l==r){
        cin>>x;
        tree[rt][x>>6]|=1ull<<(x&63);
        return;
    }
    int mid=(l+r)>>1;
    init(rt<<1,l,mid),init(rt<<1|1,mid+1,r);
    for(int i=0;i<k;i++)tree[rt][i]=tree[rt<<1][i]^tree[rt<<1|1][i];
}
void update(int rt,int l,int r,int L,int R,int v){
    if(L<=l&&r<=R){
        shift(tree[rt],v),f[rt]=(f[rt]+v)&mask;
        return;
    }
    push_down(rt);
    int mid=(l+r)>>1;
    if(L<=mid)update(rt<<1,l,mid,L,R,v);
    if(R>mid)update(rt<<1|1,mid+1,r,L,R,v);
    for(int i=0;i<k;i++)tree[rt][i]=tree[rt<<1][i]^tree[rt<<1|1][i];
}
void query(int rt,int l,int r,int L,int R,ull *res){
    if(L<=l&&r<=R){
        for(int i=0;i<k;i++)res[i]^=tree[rt][i];
        return;
    }
    push_down(rt);
    int mid=(l+r)>>1;
    if(L<=mid)query(rt<<1,l,mid,L,R,res);
    if(R>mid)query(rt<<1|1,mid+1,r,L,R,res);
}
int main(){
    ios::sync_with_stdio(false);//IO优化
    cin.tie(nullptr);
    cout.tie(nullptr);
    cin>>n>>m>>q;
    len=1<<m,k=(len+63)>>6,mask=len-1;
    init(1,1,n);
    while(q--){
        int op;
        cin>>op>>l>>r;
        if(op==1)cin>>x,update(1,1,n,l,r,x);
        else{
            ull res[16]={0};
            query(1,1,n,l,r,res);
            ans=0;
            for(int i=0;i<k;i++)while(res[i])ans^=(i<<6)|__builtin_ctzll(res[i]),res[i]&=res[i]-1;//只遍历出现了奇数次的元素
            cout<<ans<<endl;
        }
    }
    return 0;
}
```
:::

:::info[版本 $4$：手写 bitset（极致卡常版）（AC $100$ pts）]{open}
[record（目前最优解 $929$ ms）](https://www.luogu.com.cn/record/310058569)  
在版本 $3$ 的基础上，加上手写的快读快写、再加上一点点卡常处理，包括但不限于使用`unsigned`（无符号整数运算会更快），吸臭氧（开 O3 优化）并使用 `avx2` 指令集，减少分支预测，省去无意义的函数调用开销，减少取模运算等。
```cpp
#include <bits/stdc++.h>
#pragma gcc optimize("Ofast,unroll-loops,inline-functions,inline-small-functions,inline-functions-called-once,ffast-math,no-stack-protector")
#pragma gcc optimize("-funsafe-loop-optimizations,-fwhole-program,-fstrict-aliasing,-fstrict-overflow,-falign-loops,-falign-jumps,-falign-labels,-fdelete-null-pointer-checks,-foptimize-sibling-calls,-fpartial-inlining,-freorder-functions,-fexpensive-optimizations")
#pragma gcc target("avx2,fma,bmi,bmi2,lzcnt,popcnt,sse4.2")
namespace FastIO{//快读快写模版
    const int sz=1<<20;
    char ibuf[sz],obuf[sz],*p1=ibuf,*p2=ibuf,*p3=obuf;
    inline char gc(){if(p1==p2){p2=(p1=ibuf)+fread(ibuf,1,sz,stdin);if(p1==p2)return EOF;}return*p1++;}
    inline void pc(char c){if(p3==obuf+sz){fwrite(obuf,1,sz,stdout);p3=obuf;}*p3++=c;}
    template<typename T>inline void read(T&x){
        int f=1;x=0;
        char c=gc();
        while(c<'0'||c>'9'){if(c=='-')f=-1;if(c==-1)break;c=gc();}
        while(c>='0'&&c<='9')x=(x<<1)+(x<<3)+(c^48),c=gc();
        x*=f;
    }
    inline void read(char&c){c=gc();while(c<=' ')c=gc();}
    inline void read(std::string&s){s="";char c=gc();while(c<=' ')c=gc();while(c>' ')s+=c,c=gc();}
    template<typename T>inline void write(T x){
        if(x<0)pc('-'),x=-x;
        if(x>9)write(x/10);
        pc(x%10+'0');
    }
    inline void write(char c){pc(c);}
    inline void write(const char*s){while(*s)pc(*s++);}
    inline void write(const std::string&s){for(char c:s)pc(c);}
    struct io{
        ~io(){if(p3>obuf)fwrite(obuf,1,p3-obuf,stdout);}
        template<typename T>io& operator>>(T& x){read(x);return *this;}
        template<typename T>io& operator<<(const T& x){write(x);return *this;}
    }fio;
}using namespace FastIO;
#define cin FastIO::fio
#define cout FastIO::fio
#define endl '\n'
#define int unsigned//无符号整数加快运算速度
#define ull unsigned long long
int n,m,q,l,r,x,ans,len,k,mask,f[400005];
ull tree[400005][16];
inline void shift(ull *a,int v){//循环平移 v 位
    if(!v)return;
    if(k==1){
        a[0]=(a[0]<<v|a[0]>>(len-v))&(len<64?((1ull<<len)-1):~0ull);
        return;
    }
    int x=v>>6,y=v&63;
    ull b[16];
    for(int i=0;i<k;i++)b[i]=y?(a[(i-x)&(k-1)]<<y|a[(i-x-1)&(k-1)]>>(64-y)):a[(i-x)&(k-1)];
    for(int i=0;i<k;i++)a[i]=b[i];
}
inline void push_down(int rt){//这里不再判断 f[rt]
    shift(tree[rt<<1],f[rt]),shift(tree[rt<<1|1],f[rt]);
    f[rt<<1]=(f[rt<<1]+f[rt])&mask,f[rt<<1|1]=(f[rt<<1|1]+f[rt])&mask;
    f[rt]=0;
}
void init(int rt,int l,int r){
    if(l==r){
        cin>>x;
        tree[rt][x>>6]|=1ull<<(x&63);
        return;
    }
    int mid=(l+r)>>1;
    init(rt<<1,l,mid),init(rt<<1|1,mid+1,r);
    for(int i=0;i<k;i++)tree[rt][i]=tree[rt<<1][i]^tree[rt<<1|1][i];
}
void update(int rt,int l,int r,int L,int R,int v){
    if(L<=l&&r<=R){
        shift(tree[rt],v),f[rt]=(f[rt]+v)&mask;
        return;
    }
    if(f[rt])push_down(rt);//挪到调用处
    int mid=(l+r)>>1;
    if(L<=mid)update(rt<<1,l,mid,L,R,v);
    if(R>mid)update(rt<<1|1,mid+1,r,L,R,v);
    for(int i=0;i<k;i++)tree[rt][i]=tree[rt<<1][i]^tree[rt<<1|1][i];
}
void query(int rt,int l,int r,int L,int R,ull *res){
    if(L<=l&&r<=R){
        for(int i=0;i<k;i++)res[i]^=tree[rt][i];
        return;
    }
    if(f[rt])push_down(rt);
    int mid=(l+r)>>1;
    if(L<=mid)query(rt<<1,l,mid,L,R,res);
    if(R>mid)query(rt<<1|1,mid+1,r,L,R,res);
}
signed main(){
    cin>>n>>m>>q;
    len=1<<m,k=(len+63)>>6,mask=len-1;
    init(1,1,n);
    while(q--){
        int op;
        cin>>op>>l>>r;
        if(op==1)cin>>x,update(1,1,n,l,r,x);
        else{
            ull res[16]={0};
            query(1,1,n,l,r,res);
            ans=0;
            for(int i=0;i<k;i++)while(res[i])ans^=(i<<6)|__builtin_ctzll(res[i]),res[i]&=res[i]-1;
            cout<<ans<<endl;
        }
    }
    return 0;
}
```
:::

## 四、复杂度

线段树深度 $O(\log n)$，每次操作访问 $O(\log n)$ 个节点，每个节点合并和移位要遍历 $k = \lceil 2^m/64 \rceil \le 16$ 个 `ull`。

因此，总时间复杂度为 $O((n+q)\log n \cdot \large \frac{2^m}{w})$ （此处字长 $w=64$）小常数的加持下可以~轻松通过~（实则险之又险）（好在战胜了隔壁友商 $O(nq)$ 的暴力）。各位巨佬看第 $3$ 版代码就好了，第 $4$ 版代码是我卡常卡上头了，~~不建议学~~。
