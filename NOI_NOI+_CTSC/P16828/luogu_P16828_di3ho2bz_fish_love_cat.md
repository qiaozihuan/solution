:::info[[什么样的人生是失败的？](https://www.luogu.com.cn/article/8nw3vvyh)[（第十三弹）](https://www.luogu.com.cn/article/b7afbcb6)]
点击标题可以看见上一次坠机（坠机了双倍经验所以是两个链接）。

我没看到难度不按升序排序。

拼尽全力冲 C 狂写 5KB 写力竭了。

剩下不到 1.5h，花费近 1h 理清 E 的做法推出柿子。

于赛后 20min 完成调试。

严肃复刻 sale 没调出来坠机的壮举。
:::

A1A2BC 遗憾离场。

为什么会变成这样子呢？我问我自己。

---

一句话题意：以所有点为根跑 dfs，把所有可能的 dfn 序列弄下来后求逆序对数量和。

肯定先考虑固定根为 $root$ 怎么做。

显然对于每个无序点对 $(i,j)$，如果其满足较大者是较小者的祖先，那么对于每个 dfn 序列都会稳定产生一个逆序对的贡献。

反过来，如果其满足较小者是较大者的祖先，那么对于每个 dfn 序列都会稳定产生零个逆序对的贡献。

其余情况，注意到这两个互相不依赖，那么在所有的情况下，显然各有一半的可能会出现在另一个前面，于是对于每个 dfn 序列都会稳定产生半个（？）逆序对的贡献。乘上总共的 dfn 序列数量肯定是不会得到小数的，这么算没有问题。

假设点 $i$ 的度数是 $d_i$，对于每个非根节点来说选儿子递归下去做 dfs 的时候，总共是有 $(d_i-1)!$ 种选择，每个选择都会产生不同的序列，所以 dfn 序列的总数量恰好是 $S=d_{root}\times\prod_{i=1}^n(d_i-1)!$ 种。

不妨假设每个对都产生 $0.5S$ 的贡献，若较大者是较小值祖先的对的数量是 $x$ 且较小者是较大值祖先的对的数量是 $y$，答案就是 $0.5S+0.5x-0.5y$。所以我们只需要求出 $x-y$ 的值即可。

考虑对每个点求其子树内大于它的点和小于它的点的数量，子树值域范围求和，把树拍扁扔主席树上秒了。

然后就是一个换根，动态维护 $x-y$ 的值即可，把这原始根和新根的原始贡献拆掉，修改一下放回去就好，要查的跑主席树上问即可。

我直接粘了可持久化线段树二的板子过来，封装了导致不仅看起来依托常数还大，还好我赛时没调完不然想必卡常会红温吧。（微笑）

代码因为卡常以及赶工慌乱导致略（？）显史山，谢罪。

时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define mod 1000000007
#define N 500005
struct IO {
    static const int inSZ = 1 << 17;
    char inBuf[inSZ], *in1, *in2;
    template<class T> inline __attribute((always_inline))
    T read() {
        if (in1 > inBuf + inSZ - 32) [[unlikely]] {
            auto len = in2 - in1;
            memcpy(inBuf, in1, len);
            in1 = inBuf, in2 = inBuf + len;
            in2 += fread(in2, 1, inSZ - len, stdin);
            if (in2 != inBuf + inSZ) *in2 = 0;
        }
        T res = 0;
        unsigned char c;
        bool neg = 0;
        while ((c = *in1++) < 48) neg = c == 45;
        while (res = res * 10 + (c - 48), (c = *in1++) >= 48);
        return neg ? -res : res;
    }
    static const int outSZ = 1 << 21;
    char outBuf[outSZ], *out;
    template<class T> inline __attribute((always_inline))
    void write(T x) {
        if (out > outBuf + outSZ - 32) [[unlikely]]
        {
            fwrite(outBuf, 1, out - outBuf, stdout), out = outBuf;
		}
        if (!x) return *out++ = 48, void();
        if (x < 0) *out++ = 45, x = -x;
        alignas(2) const char* digits =
        "0001020304050607080910111213141516171819"
        "2021222324252627282930313233343536373839"
        "4041424344454647484950515253545556575859"
        "6061626364656667686970717273747576777879"
        "8081828384858687888990919293949596979899";
        alignas(64) static char buf[20];
        char* p = buf + 20;
        while (x >= 10) memcpy(p -= 2, digits + x % 100 * 2, 2), x /= 100;
        if (x) *--p = 48 + x;
        auto len = buf + 20 - p;
        memcpy(out, p, len), out += len;
    }
    void init() {
        in1 = in2 = inBuf + inSZ;
        out = outBuf;
    }
    ~IO() { fwrite(outBuf, 1, out - outBuf, stdout); }
} IO;
template<class T = int> inline T read() {
    return IO.read<T>();
}
template<class T> inline void print(T x, char c) {
    IO.write(x), *IO.out++ = c;
}
template<class T> inline void print(T x) {
    IO.write(x);
}
inline __attribute((always_inline)) void printCh(char c) {
    *IO.out++ = c;
}
using namespace std;
struct his_tr{
    int tr[(N<<5)+10];
    int ls[(N<<5)+10];
    int rs[(N<<5)+10];
    int top=0;
    int cop(int x){
        int ret=++top;
        tr[ret]=tr[x];
        ls[ret]=ls[x];
        rs[ret]=rs[x];
        return ret;
    }
    void pushup(int x,int l,int r){
        tr[x]=tr[ls[x]]+tr[rs[x]];
    }
    int build(int a[],int l,int r){
        int x=++top;
        if(l==r){
            tr[x]=a[l];
            return x;
        }
        int mid=(l+r)>>1;
        ls[x]=build(a,l,mid);
        rs[x]=build(a,mid+1,r);
        pushup(x,l,r);
        return x;
    }
    int upd(int x,int l,int r,int t){
        x=cop(x);
        if(l==r){
            tr[x]++;
            return x;
        }
        int mid=(l+r)>>1;
        if(t<=mid)ls[x]=upd(ls[x],l,mid,t);
        if(t>mid)rs[x]=upd(rs[x],mid+1,r,t);
        pushup(x,l,r);
        return x;
    }
    int qry(int x,int y,int l,int r,int L,int R){
        if(L>R)return 0;
        if(L<=l&&r<=R){
            return tr[x]-tr[y];
        }
        int mid=(l+r)>>1;
        int ret=0;
        if(L<=mid)ret+=qry(ls[x],ls[y],l,mid,L,R);
        if(mid<R)ret+=qry(rs[x],rs[y],mid+1,r,L,R);
        return ret;
    }
};
struct kth{
    int a[N];
    int rt[N];
    int n;
    his_tr tr;
    void build(int flc[],int qwq){
        n=qwq;
        rt[0]=tr.build(a,1,n);
        for(int i=1;i<=n;i++)
        rt[i]=tr.upd(rt[i-1],1,n,flc[i]);
    }
    int qry(int l,int r,int k){
        return tr.qry(rt[r],rt[l-1],1,n,1,k-1);
    }
}tr;
int qpow(int a,int b=mod-2){
    int ans=1;
    while(b){
        if(b&1)ans=ans*a%mod;
        b>>=1;
        a=a*a%mod;
    }
    return ans;
}
int n;
basic_string<int>ve[N];
int dfn[N],siz[N],dfnn;
int a[N],l[N],r[N];
void dfsiz(int x,int fa){
    dfn[x]=++dfnn;
    a[dfnn]=x;
    l[x]=dfnn;
    siz[x]=1;
    #pragma GCC unroll 4 
    for(int i:ve[x])
    if(i!=fa)
    dfsiz(i,x),siz[x]+=siz[i];
    r[x]=dfnn;
}
int d[N],flc=1;
int dp1[N];
int ret,now;
void dfs1(int x,int fa){
    int qwq=tr.qry(l[x],r[x],x);
    dp1[x]=qwq-(siz[x]-1-qwq);
    now+=dp1[x];
    #pragma GCC unroll 4 
    for(int i:ve[x])
    if(i!=fa)
    dfs1(i,x);
}
void dfs(int x,int fa){
    int dn=now;
    #pragma GCC unroll 4 
    for(int i:ve[x])
    if(i!=fa){
        now=dn;
        now-=dp1[i];
        now+=i-1-(n-i);
        int qwq=tr.qry(l[i],r[i],x);
        qwq=qwq-(siz[i]-qwq);
        now-=qwq;
        now%=mod;
        now+=mod;
        now%=mod;
        ret=(ret+now*d[i]%mod)%mod;
        dfs(i,x);
    }
}
signed main(){
    IO.init();
    n=read();
    #pragma GCC unroll 4 
    for(int i=1;i<n;i++){
        int u=read(),v=read();
        ve[u].push_back(v);
        ve[v].push_back(u);
        if(d[u])flc=flc*d[u]%mod;
        d[u]++;
        if(d[v])flc=flc*d[v]%mod;
        d[v]++;
    }
    dfsiz(1,0);
    tr.build(a,n);
    flc=flc*qpow(2)%mod;
    int ans1=flc*n%mod*(n-1)%mod*(n-1)%mod;
    dfs1(1,0);
    ret=now*d[1]%mod;
    dfs(1,0);
    print((ret*flc%mod+ans1)%mod);
    return 0;
}
// 427/6/15：于二十三号悬浮岛捕获精灵Va
// 427/6/16：精灵Ur于七十二号悬浮岛的战斗中开门，废弃
// 427/6/19：精灵Ro成体化
// 427/7/08：精灵We与遗迹兵器（Dagr Weapon）印萨/尼亚契合
// 427/7/11：精灵We于十四号悬浮岛的战斗中开门，废弃
// 427/8/15：精灵Ro与遗迹兵器印萨尼亚契合

// 427/8/22：于四十七号悬浮岛捕获精灵Ty
// 437/12/16：精灵Ty与遗迹兵器伊格纳雷欧契合
// 438/3/30：精灵La与遗迹兵器瑟尼欧里斯契合
// 438/6/05：精灵Pa与遗迹兵器卡黛娜契合
// 438/7/20：精灵Co与遗迹兵器布尔加特里欧契合

// 443/5/11：精灵Ty于三十九号悬浮岛的战斗中开门，废弃（预定）
// 443/5/11：精灵Co于三十九号悬浮岛的战斗中开门，废弃（预定）
// 443/5/11：精灵Pa于三十九号悬浮岛的战斗中开门，废弃（预定）
```
