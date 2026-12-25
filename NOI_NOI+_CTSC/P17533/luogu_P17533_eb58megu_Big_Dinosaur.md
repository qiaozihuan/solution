扫描线。

首先令 $b_i = X_{i+1}-X_i$，问题转化为满足 $b_L\sim b_R$ 是回文的且 $l\leq L\leq R<r$ 的最大 $\sum_{i=L}^R b_i$ 的值。

为了避免奇数长度回文子串与偶数长度回文子串带来的大量分类讨论，可以先用类似 manacher 在 $b$ 的相邻两位之间插入一个 $0$，并同步更新 $l,r$，转化为只有奇数长度回文子串的情况。

然后，找出每一个 $i$ 的回文半径 $p_i$。

考虑一个转化好的询问 $l,r$，对于一个中心 $k$，以 $k$ 为中心的最长回文串如果没有超过 $[l,r]$ 的范围，可以直接更新。否则，如果 $k$ 位于区间左半边，会被 $l$ 限制，否则会被 $r$ 限制。

将所有询问拆成两部分 $[l,mid]$ 和 $[mid+1,r]$，$mid=\lfloor \frac{l+r}2\rfloor$，第一部分对应的元素作为中心的回文串可能被 $l$ 限制，第二部分对应的元素作为中心的回文串可能被 $r$ 限制。两部分分开来处理，最后取最大值。

现在，两部分只有一个端点限制。下面讨论第一部分做法。

扫描中心点 $i$，由于这里只用考虑左端点，维护当前所有中心对每一个左端点贡献最大值。加入一个中心点 $i$，变化为：

- 若左端点编号 $j<i-p_i+1$，则贡献为这个回文串数值的和。可以直接用线段树维护。
- 否则，贡献为 $\sum_{x=L}^{2x-L}a_x=\sum_{x=L}^i b_x+\sum_{x=L}^{i-1} b_x$。设 $b$ 的前缀和为 $q$，则贡献为 $q_i+q_{i-1}-2q_{L-1}$。用另一颗线段树维护 $q_i-q_{i-1}$，实际贡献时减去 $2q_{L-1}$ 即可。

第二部分类似，注意中心点要倒着枚举，其余贡献计算差不多，可以手推一下。具体可以看代码。


:::info[code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define fi first
#define se second
#define pii pair<int,int>
#define mp make_pair
#define pb push_back
using namespace std;
namespace IO{
    char ibuf[(1<<20)+1],*iS,*iT;
    #define getch() (iS==iT?iT=(iS=ibuf)+fread(ibuf,1,(1<<20)+1,stdin),(iS==iT?EOF:*iS++):*iS++)
    inline int r(){
        int o=1,p=0;
        char c=getch();
        while(c<'0'||c>'9'){if(c=='-')o=-1;c=getch();}
        while(c>='0'&&c<='9'){p=(p<<1)+(p<<3)+(c^48);c=getch();}
        return o*p;
    }
    inline char gc(){char q=getch();while(q<=' ')q=getch();return q;}
    inline string gs(){string s="";char g=getch();while(g<=' ')g=getch();while(g>' '){s+=g;g=getch();}return s;}
    inline void Wi(int a){
        if(a==0)return;if(a<0){a=-a;putchar('-');}
        Wi(a/10);putchar((a%10)^48);
    }
    inline void wln(int a){if(a==0)putchar('0');else Wi(a);putchar('\n');}
    inline void w(int a){if(a==0)putchar('0');else Wi(a);}
    inline void ww(int a){if(a==0)putchar('0');else Wi(a);putchar(' ');}
}
using namespace IO;
const int N=4e5+5,inf=1e18;
namespace D1n0{
    int n,q,a[N],b[N],p[N],ans[N],qs[N];
    vector<pii>q1[N],q2[N];
    struct node{int l,r;};
    struct sgt{
        node s[N<<2];
        int t[N<<2];
        #define mid (l+r>>1)
        #define ls (id<<1)
        #define rs (id<<1|1)
        inline void build(int id,int l,int r){
            t[id]=-inf;
            s[id].l=l,s[id].r=r;
            if(l==r)return;
            build(ls,l,mid),build(rs,mid+1,r);
        }
        inline void upd(int id,int lf,int rf,int x){
            if(lf>rf)return;
            int l=s[id].l,r=s[id].r;
            if(lf<=l&&r<=rf){t[id]=max(t[id],x);return;}
            if(lf<=mid)upd(ls,lf,rf,x);
            if(rf>mid)upd(rs,lf,rf,x);
        }
        inline int query(int p){
            int res=-inf,id=1;
            while(s[id].l!=s[id].r){
                int l=s[id].l,r=s[id].r;
                res=max(res,t[id]);
                if(p<=mid)id=ls;else id=rs;
            }
            res=max(res,t[id]);
            return res;
        }
    }t1,t2;
    #undef mid
    #undef ls
    #undef rs
    inline void manacher(){
        int rf=0,mid=0;
        for(int i=1;i<=n;++i){
            if(i<rf)p[i]=min(mid+p[mid]-i,p[mid*2-i]);
            else p[i]=1;
            while(b[i+p[i]]==b[i-p[i]]){
                if(i+p[i]>rf)mid=i,rf=i+p[i];
                ++p[i];
            }
        }
    }
    inline void _(){
        n=r();
        for(int i=1;i<=n;++i)a[i]=r();
        for(int i=1;i<n;++i)a[i]=a[i+1]-a[i];
        b[0]=-inf;
        --n;
        for(int i=1;i<=n;++i)b[i*2]=a[i];
        n=n*2+1;
        for(int i=1;i<=n;++i)qs[i]=qs[i-1]+b[i];
        b[n+1]=-1;
        manacher();
        q=r();
        for(int i=1;i<=q;++i){
            int L=r(),R=r()-1;
            L<<=1,R<<=1;
            int mid=L+R>>1;
            q1[mid].pb({L,i});
            q2[mid+1].pb({R,i});
            ans[i]=-inf;
        }
        t1.build(1,1,n);t2.build(1,1,n);
        for(int i=1;i<=n;++i){
            int lf=i-p[i]+1;
            t1.upd(1,1,lf-1,qs[i+p[i]-1]-qs[i-p[i]]);
            t2.upd(1,lf,i,qs[i]+qs[i-1]);
            for(auto [L,id]:q1[i])ans[id]=max(ans[id],max(t1.query(L),t2.query(L)-2*qs[L-1]));
        }
        t1.build(1,1,n);t2.build(1,1,n);
        for(int i=n;i;--i){
            int rf=i+p[i]-1;
            t1.upd(1,rf+1,n,qs[i+p[i]-1]-qs[i-p[i]]);
            t2.upd(1,i,rf,-qs[i]-qs[i-1]);
            for(auto [R,id]:q2[i])ans[id]=max(ans[id],max(t1.query(R),t2.query(R)+2*qs[R]));
        }
        for(int i=1;i<=q;++i)wln(ans[i]);
    }
}
signed main(){
    D1n0::_();
}
```
:::
