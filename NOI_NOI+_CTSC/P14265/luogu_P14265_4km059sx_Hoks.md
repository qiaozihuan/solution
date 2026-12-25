## 前言
胡了自己的做法，感觉很对。

然后看了看官方题解，看到了一坨的 `priority_queue` 和 `multiset` 做法，感觉很抽象。

写完后意识到好像可以像种树一样反悔贪心（），感觉这个有点弱了。
## 思路分析
题意感觉也挺谜语人的。

简化题意其实就是：给定一个字符串和一个限制 $k$，定义极长段为全 `0` 或是全 `1` 的段，你要构造一个新字符串，保证其极长段数量 $s\le k$，且与原字符串不同的位置数量最小。

做法上，貌似存在一种根据凸性直接分治闵可夫斯基和的做法，但是猫猫不太会，这里说一个比较浅显的做法。

我们不妨先钦定构造出来的字符串全是 `0` 或是 `1`，然后我们逐步调整成为最优的答案。

我们不妨先不要考虑翻转前缀/后缀的情况（这个比较特殊等会再说）。

既然调整到最优，我们考虑贪心，直接取翻转对答案贡献最大的连续段翻转。

那我们可以注意到翻转的连续段只会有包含关系，不会有**相交不包含**关系。

这个比较容易证明，我们考虑这样一个序列。

$$1,2,3,4,5,6$$

然后我们先翻转了 $1,2,3,4$，后来翻转了 $3,4,5,6$。

假设 $1,2$ 贡献 $s1$，$3,4$ 为 $s2$，$5,6$ 为 $s3$。

那么我们有 $s1+s2>0,s3-s2>0$（不然翻转没有意义嘛）。

因为我们是贪心的翻最大的，所以还有限制条件 $s1+s2>s1$，也就是 $s2>0$。

那么我们可以得到 $s3>s2>0$，从而导出 $s1+s2+s3>s1+s2$。

也就是说我们应该会先去翻转 $1,2,3,4,5,6$ 然后再进一步考虑，而不可能会去先翻转 $1,2,3,4$ 再 $3,4,5,6$。

进一步的，我们可以注意到，对于任意两次操作的区间 $[l,r],[L,R]$，必然不会有 $l=L$ 或 $R=r$。

你考虑单端点相同而包含的情况，我们可以合并两个区间。

比如这样 $[l,r],[l,R](r<R)$，那我们直接翻转 $[r+1,R]$ 就行了，根本不可能这样翻转两次的。

那在这样的情况下，我们就知道，每次翻转完之后都会让 $k\leftarrow k+2$。

所以我们的总翻转次数为 $\lfloor\frac{k}{2}\rfloor$，直接暴力线段树维护下最大子段和和区间翻转就好了。

接下来我们考虑包含前/后缀的情况。

其实状态只有 $4$ 种嘛，前/后缀都翻，都不翻，或者翻了其中一边。

都不翻的情况显然已经秒了，都翻的情况，你考虑把所有字符都翻转一下（因为我们要枚举初始状态的嘛），然后就变成前面的东西也秒了。

接下来就是只有前/后缀，我们不妨先翻一下变成只有前缀的情况。

那这个怎么办呢？

当 $k$ 为偶数的时候，我们不妨钦定肯定要翻一个前缀。

这个怎么实现呢？

给第一个位置变为极大贡献，最大子段和就必然会是前缀。

那这样我们就做到了一次 $+1$，后面的几次就都会是 $+2$，刚好顶满 $k$ 为偶数。

但还有一种情况，就是不一定 $k$ 顶满优秀，可能 $k-1$ 段反而更优了这样的（就是我不一定有一个前缀）。

那我们令 $k\leftarrow k-1$ 再跑一边就好了。

剩下来的就都是 DS 问题了，非常无脑简单。
## 代码
```cpp
#include<bits/stdc++.h>
namespace Hoks
{
    #define ls (p<<1)
    #define rs (ls|1)
    #define mid ((l+r)>>1)
    #define int long long
    using namespace std;
    const int N=2e5+10,B=800,M=1e2+10,V=1e5,INF=0x3f3f3f3f;
    struct info
    {
        int w,l,r;
        info(int x=0,int L=0,int R=0):w(x),l(L),r(R){}
        bool operator<(const info&p)const{return w<p.w;}
        info operator+(const info&p)const{return {w+p.w,min(l,p.l),max(r,p.r)};}
        void operator*=(const int&p){w*=p;}
    };
    struct node{info xl,xr,nl,nr,x,n,w;}t[N<<2];
    int n,k,a[N],b[N],lz[N<<2];char s[N];
    namespace Fast_IO
    {
        static char buf[1000000],*paa=buf,*pd=buf,out[10000000];int length=0;
        #define getchar() paa==pd&&(pd=(paa=buf)+fread(buf,1,1000000,stdin),paa==pd)?EOF:*paa++
        inline int read()
        {
            int x(0),t(1);char fc(getchar());
            while(!isdigit(fc)){if(fc=='-') t=-1;fc=getchar();}
            while(isdigit(fc)) x=(x<<1)+(x<<3)+(fc^48),fc=getchar();
            return x*t;
        }
        inline void flush(){fwrite(out,1,length,stdout);length=0;}
        inline void put(char c){if(length==9999999) flush();out[length++]=c;}
        inline void put(string s){for(char c:s) put(c);}
        inline void print(long long x)
        {
            if(x<0) put('-'),x=-x;
            if(x>9) print(x/10);
            put(x%10+'0');
        }
        inline bool chk(char c) { return !(c=='?'||c=='#'||c=='('||c==')'||c==':'||c>='a'&&c<='z'||c>='A'&&c<='Z'||c>='0'&&c<='9'); }
        inline bool ck(char c) { return c!='\n'&&c!='\r'&&c!=-1&&c!=' '; }
        inline void rd(char s[],int&n)
        {
            s[++n]=getchar();
            while(chk(s[n])) s[n]=getchar();
            while(ck(s[n])) s[++n]=getchar();
            n--;
        }
    }
    using namespace Fast_IO;
    inline node merge(node x,node y)
    {
        node c;
        c.x=max({x.x,y.x,x.xr+y.xl});c.n=min({x.n,y.n,x.nr+y.nl});
        c.xl=max(x.xl,x.w+y.xl);c.nl=min(x.nl,x.w+y.nl);
        c.xr=max(x.xr+y.w,y.xr);c.nr=min(x.nr+y.w,y.nr);
        c.w=x.w+y.w;return c;
    }
    inline void rev(int p)
    {
        swap(t[p].xl,t[p].nl);swap(t[p].xr,t[p].nr);swap(t[p].x,t[p].n);lz[p]^=1;
        t[p].xl*=-1;t[p].xr*=-1;t[p].nl*=-1;t[p].nr*=-1;t[p].x*=-1;t[p].n*=-1;t[p].w*=-1;
    }
    inline void pushdown(int p){if(lz[p]) rev(ls),rev(rs),lz[p]=0;}
    inline void get(int p,int l){info x{a[l],l,l};t[p]={x,x,x,x,x,x,x};}
    inline void build(int p,int l,int r)
    {
        lz[p]=0;if(l==r) return get(p,l),void();
        build(ls,l,mid);build(rs,mid+1,r);t[p]=merge(t[ls],t[rs]);
    }
    inline void modify(int p,int l,int r,int s,int e)
    {
        if(l>=s&&r<=e) return rev(p);pushdown(p);
        if(mid>=s) modify(ls,l,mid,s,e);
        if(mid<e) modify(rs,mid+1,r,s,e);
        t[p]=merge(t[ls],t[rs]);
    }
    inline void modify(int l,int r){b[l]^=1;b[r+1]^=1;}
    inline pair<int,vector<int>> solve(int c,int k)
    {
        int w=0;vector<int>x;
        for(int i=1;i<=n;i++) a[i]=(s[i]==c)?1:-1,b[i]=0,w+=s[i]!=c;
        if(k%2==0) a[1]-=INF;build(1,1,n);
        for(int i=1;i<=k>>1;i++)
        {
            info res=t[1].n;if(res.w>0) break;
            modify(res.l,res.r);modify(1,1,n,res.l,res.r);w+=res.w;
        }for(int i=1;i<=n;i++) b[i]^=b[i-1],x.emplace_back(b[i]^c^48);
        if(k%2==0) w+=INF;return {w,x};
    }
    inline void solve()
    {
        read();k=read();n=0;rd(s,n);pair<int,vector<int>>ans;
        ans=min({solve('0',k),solve('1',k),solve('0',k-1),solve('1',k-1)});
        for(auto x:ans.second) print(x);put('\n');
    }
    inline void main()
    {
        int T=1;
        T=read();
        while(T--) solve();
        genshin:;flush();
    }
}
signed main()
{
    Hoks::main();return 0;
}
```
