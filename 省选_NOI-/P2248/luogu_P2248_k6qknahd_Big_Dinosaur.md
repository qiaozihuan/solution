Tag：单调栈，线段树，DP。

首先，不难发现本题求的答案具有无后效性，可以 DP。

不考虑一些数不可以分到同一段限制，可以列出 DP 的转移方程：$dp_x=\displaystyle \max_{y=0}^{x} dp_{y-1} + C(y,x)$，其中 $C(a,b)$ 为将数组中 $[a,b]$ 划为一段的代价。

接下来加入这些限制。首先对于每一个限制，若 $x>y$ 则交换 $x,y$，可以减少分讨。设 $pos_y$ 为不可以与 $y$ 在同一段的最大下标，则 $pos_y =\displaystyle \max_{(x,y)\in L} x$，其中 $L$ 为所有限制的集合。

接着考虑若 $pos_{i-1} > pos_i$。手模一下可以发现，此时 $pos_{i-1}$ 也不可以与 $i$ 同段，所以要对 $pos$ 数组再求一遍前缀最大值。

回到转移方程，加上限制后，可以得到 $dp_x=\displaystyle \max_{y=pos_x+1}^{x} dp_{y-1} + C(y,x)$。

区间操作，容易想到线段树。将 $C(y,x)$ 拆开，有 $dp_x=\displaystyle \max_{y=pos_x+1}^{x }dp_{y-1} + K + S\times \displaystyle \max _{i=y}^x a_i - S\times \min _{i=y}^x a_i $。

此时，加入一个数 $x$，只会对一个后缀进行更新最大值或者最小值。而这个后缀端点可以使用单调栈找出。

接下来就是一些线段树的操作了：维护两个 Tag 分别表示最大值、最小值的变换。为了维护最终贡献，则要维护：

- $dp_{y-1}+K$。
- $dp_{y-1}+K+ S\times \displaystyle \max _{i=y}^x a_i$。
- $dp_{y-1}+K- S\times \displaystyle \min _{i=y}^x a_i $。
- $dp_{y-1}+K+ S\times \displaystyle \max _{i=y}^x a_i- S\times  \min _{i=y}^x a_i $。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define ri int
#define fi first
#define se second
#define pii pair<int,int>
#define mp make_pair
#define pb push_back
using namespace std;
namespace IO{
    char ibuf[(1<<20)+1],*iS,*iT;
    #if ONLINE_JUDGE
        #define gh() (iS==iT?iT=(iS=ibuf)+fread(ibuf,1,(1<<20)+1,stdin),(iS==iT?EOF:*iS++):*iS++)
    #else
        #define gh() getchar()
    #endif
    inline int r(){
        int o=1,p=0;
        char q=gh();
        while(q<'0'||q>'9'){if(q=='-')o=-1;q=gh();}
        while(q>='0'&&q<='9'){p=(p<<1)+(p<<3)+(q^48);q=gh();}
        return o*p;
    }
    inline char gc(){char q=gh();while(q<=' ')q=gh();return q;}
    inline string gs(){string s="";char g=gh();while(g<=' ')g=gh();while(g>' '){s+=g;g=gh();}return s;}
    inline void Wi(int E){
        if(E==0)return;if(E<0){E=-E;putchar('-');}
        Wi(E/10);putchar((E%10)^48);
    }
    inline void wln(int J){if(J==0)putchar('0');else Wi(J);putchar('\n');}
    inline void w(int J){if(J==0)putchar('0');else Wi(J);}
    inline void ww(int J){if(J==0)putchar('0');else Wi(J);putchar(' ');}
}
using namespace IO;
const int N=1e5+2,inf=1e15;
namespace D1n0{
    int n,m,k,S,a[N],pos[N],dp[N];
    struct sgtnode{
        int l,r,ami,axmi,anmi,axnmi;
    };
    inline sgtnode operator +(sgtnode x,sgtnode y){
        return (sgtnode){x.l,y.r,min(x.ami,y.ami),min(x.axmi,y.axmi),
        min(x.anmi,y.anmi),min(x.axnmi,y.axnmi)};
    }
    struct sgt{
        sgtnode s[N<<2];
        int t1[N<<2],t2[N<<2];
        #define mid (l+r>>1)
        #define ls (id<<1)
        #define rs (id<<1|1)
        inline void mkt1(int id,int t){
            s[id].axmi=s[id].ami+t*S;
            s[id].axnmi=s[id].anmi+t*S;
            t1[id]=t;
        }
        inline void mkt2(int id,int t){
            s[id].anmi=s[id].ami-t*S;
            s[id].axnmi=s[id].axmi-t*S;
            t2[id]=t;
        }
        inline void pushdown(int id){
            if(~t1[id])mkt1(ls,t1[id]),mkt1(rs,t1[id]);
            if(~t2[id])mkt2(ls,t2[id]),mkt2(rs,t2[id]);
            t1[id]=t2[id]=-1;
        }
        inline void build(int id,int l,int r){
            s[id].l=l,s[id].r=r;
            t1[id]=t2[id]=-1;
            if(l==r){
                s[id].ami=s[id].anmi=s[id].axmi=s[id].axnmi=inf;
                return;
            }
            build(ls,l,mid);build(rs,mid+1,r);
            s[id]=s[ls]+s[rs];
        }
        inline void upd1(int id,int lf,int rf,int x){
            if(lf>rf)return;
            int l=s[id].l,r=s[id].r;
            if(lf<=l&&r<=rf)return mkt1(id,x);
            pushdown(id);
            if(lf<=mid)upd1(ls,lf,rf,x);
            if(rf>mid)upd1(rs,lf,rf,x);
            s[id]=s[ls]+s[rs];
        }
        inline void upd2(int id,int lf,int rf,int x){
            if(lf>rf)return;
            int l=s[id].l,r=s[id].r;
            if(lf<=l&&r<=rf)return mkt2(id,x);
            pushdown(id);
            if(lf<=mid)upd2(ls,lf,rf,x);
            if(rf>mid)upd2(rs,lf,rf,x);
            s[id]=s[ls]+s[rs];
        }
        inline void upd3(int id,int f,int x,int y){
            int l=s[id].l,r=s[id].r;
        //    ww(id);ww(l);ww(r);wln(f);
            if(l==r){
                s[id].ami=s[id].axnmi=x+k;
                s[id].anmi=x+k-y*S;
                s[id].axmi=x+k+y*S;
                return;
            }
            pushdown(id);
            if(f<=mid)upd3(ls,f,x,y);
            else upd3(rs,f,x,y);
            s[id]=s[ls]+s[rs];
        }
        inline int ask(int id,int lf,int rf){
            int l=s[id].l,r=s[id].r;
            if(lf<=l&&r<=rf)return s[id].axnmi;
            pushdown(id);
            int ans=inf;
            if(lf<=mid)ans=min(ans,ask(ls,lf,rf));
            if(rf>mid)ans=min(ans,ask(rs,lf,rf));
            return ans;
        }
    }tr;
    stack<int>t1,t2;
    inline void _(){
        n=r(),m=r(),k=r(),S=r();
        tr.build(1,1,n);
        for(ri i=1;i<=n;++i)a[i]=r();
        for(ri i=1;i<=m;++i){
            int a=r(),b=r();
            if(a>b)swap(a,b);
            pos[b]=max(pos[b],a);
        }
        for(ri i=2;i<=n;++i)pos[i]=max(pos[i-1],pos[i]);
        t1.push(0);t2.push(0);
        for(ri i=1;i<=n;++i){
            tr.upd3(1,i,dp[i-1],a[i]);
            while(t1.top()!=0&&a[t1.top()]<a[i])t1.pop();
            while(t2.top()!=0&&a[t2.top()]>a[i])t2.pop();
            if(a[i-1]<a[i])tr.upd1(1,t1.top()+1,i-1,a[i]);
            else tr.upd2(1,t2.top()+1,i-1,a[i]);
            t1.push(i),t2.push(i);
            dp[i]=tr.ask(1,pos[i]+1,i);
        }
        wln(dp[n]);
    }
}
signed main(){
    D1n0::_();
}
```
:::
