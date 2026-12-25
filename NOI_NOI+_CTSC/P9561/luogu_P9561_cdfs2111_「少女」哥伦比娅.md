# [题目传送门](https://www.luogu.com.cn/problem/P9561)

# 思路：

按线段的 $r$ 端点排序，对两种颜色建两颗不同的线段树，枚举当前线段，设当前线段颜色是 $A$，当前线段如果不选的话，当前线段的 $l$ 左边的颜色 $B$ 的线段全部都能转移到当前的 $r$ 端点处，如果选择选当前的线段的话，当前线段的 $l$  左边的颜色 $B$ 的线段全部 $\times 2$，因为颜色 $B$ 可以选或者不选。

最后答案即为某一种颜色全部加起来，注意最开始从 $0$ 开始往右边转移。

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+10;
const int INF=0x3f3f3f3f;
const int mod=998244353;
int read(){
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-'){
            f=-1;
        }
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}
int T,n,q,m,a[N],bn,b[N<<1],cnt;
struct node{
    int s,m,f;
}tr1[N<<2],tr2[N<<2];
struct node1{
    int l,r;
    bool c;
}sm[N<<1];
int ksm(int a,int b){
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
void pu1(int p){
    tr1[p].s=tr1[p<<1].s+tr1[p<<1|1].s;
}
void pd1(int p,int pl,int pr){
    int mid=(pl+pr)>>1;
    tr1[p<<1].s=(tr1[p<<1].s*tr1[p].m+tr1[p].f*(mid-pl+1))%mod;
    tr1[p<<1|1].s=(tr1[p<<1|1].s*tr1[p].m+tr1[p].f*(pr-mid))%mod;
    tr1[p<<1].m=(tr1[p<<1].m*tr1[p].m)%mod;
    tr1[p<<1|1].m=(tr1[p<<1|1].m*tr1[p].m)%mod;
    tr1[p<<1].f=(tr1[p<<1].f*tr1[p].m+tr1[p].f)%mod;
    tr1[p<<1|1].f=(tr1[p<<1|1].f*tr1[p].m+tr1[p].f)%mod;
    tr1[p].m=1;
    tr1[p].f=0;
}
void ua1(int p,int pl,int pr,int l,int r,int z){
    z%=mod;
    if(l<=pl&&r>=pr){
        tr1[p].f=(tr1[p].f+z)%mod;
        tr1[p].s=(tr1[p].s+(pr-pl+1)*z)%mod;
        return;
    }
    pd1(p,pl,pr);
    int mid=(pl+pr)>>1;
    if(l<=mid){
        ua1(p<<1,pl,mid,l,r,z);
    }
    if(r>mid){
        ua1(p<<1|1,mid+1,pr,l,r,z);
    }
    pu1(p);
}
void um1(int p,int pl,int pr,int l,int r,int z){
    z%=mod;
    if(l<=pl&&r>=pr){
        tr1[p].m=(tr1[p].m*z)%mod;
        tr1[p].f=(tr1[p].f*z)%mod;
        tr1[p].s=(tr1[p].s*z)%mod;
        return;
    }
    pd1(p,pl,pr);
    int mid=(pl+pr)>>1;
    if(l<=mid){
        um1(p<<1,pl,mid,l,r,z);
    }
    if(r>mid){
        um1(p<<1|1,mid+1,pr,l,r,z);
    }
    pu1(p);
}
int q1(int p,int pl,int pr,int l,int r){
    if(l<=pl&&r>=pr){
        return tr1[p].s;
    }
    pd1(p,pl,pr);
    int mid=(pl+pr)>>1,res=0;
    if(l<=mid){
        res+=q1(p<<1,pl,mid,l,r);
    }
    if(r>mid){
        res+=q1(p<<1|1,mid+1,pr,l,r);
    }
    return res;
}
void b1(int p,int pl,int pr){
    tr1[p].m=1;
    tr1[p].f=0;
    if(pl==pr){
        tr1[p].s=0;
        return;
    }
    int mid=(pl+pr)>>1;
    b1(p<<1,pl,mid);
    b1(p<<1|1,mid+1,pr);
    pu1(p);
}
void pu2(int p){
    tr2[p].s=tr2[p<<1].s+tr2[p<<1|1].s;
}
void pd2(int p,int pl,int pr){
    int mid=(pl+pr)>>1;
    tr2[p<<1].s=(tr2[p<<1].s*tr2[p].m+tr2[p].f*(mid-pl+1))%mod;
    tr2[p<<1|1].s=(tr2[p<<1|1].s*tr2[p].m+tr2[p].f*(pr-mid))%mod;
    tr2[p<<1].m=(tr2[p<<1].m*tr2[p].m)%mod;
    tr2[p<<1|1].m=(tr2[p<<1|1].m*tr2[p].m)%mod;
    tr2[p<<1].f=(tr2[p<<1].f*tr2[p].m+tr2[p].f)%mod;
    tr2[p<<1|1].f=(tr2[p<<1|1].f*tr2[p].m+tr2[p].f)%mod;
    tr2[p].m=1;
    tr2[p].f=0;
}
void ua2(int p,int pl,int pr,int l,int r,int z){
    z%=mod;
    if(l<=pl&&r>=pr){
        tr2[p].f=(tr2[p].f+z)%mod;
        tr2[p].s=(tr2[p].s+(pr-pl+1)*z)%mod;
        return;
    }
    pd2(p,pl,pr);
    int mid=(pl+pr)>>1;
    if(l<=mid){
        ua2(p<<1,pl,mid,l,r,z);
    }
    if(r>mid){
        ua2(p<<1|1,mid+1,pr,l,r,z);
    }
    pu2(p);
}
void um2(int p,int pl,int pr,int l,int r,int z){
    z%=mod;
    if(l<=pl&&r>=pr){
        tr2[p].m=(tr2[p].m*z)%mod;
        tr2[p].f=(tr2[p].f*z)%mod;
        tr2[p].s=(tr2[p].s*z)%mod;
        return;
    }
    pd2(p,pl,pr);
    int mid=(pl+pr)>>1;
    if(l<=mid){
        um2(p<<1,pl,mid,l,r,z);
    }
    if(r>mid){
        um2(p<<1|1,mid+1,pr,l,r,z);
    }
    pu2(p);
}
int q2(int p,int pl,int pr,int l,int r){
    if(l<=pl&&r>=pr){
        return tr2[p].s;
    }
    pd2(p,pl,pr);
    int mid=(pl+pr)>>1,res=0;
    if(l<=mid){
        res+=q2(p<<1,pl,mid,l,r);
    }
    if(r>mid){
        res+=q2(p<<1|1,mid+1,pr,l,r);
    }
    return res;
}
void b2(int p,int pl,int pr){
    tr2[p].m=1;
    tr2[p].f=0;
    if(pl==pr){
        tr2[p].s=0;
        return;
    }
    int mid=(pl+pr)>>1;
    b2(p<<1,pl,mid);
    b2(p<<1|1,mid+1,pr);
    pu2(p);
}
signed main(){
    T=read();
    while(T--){
        n=read();
        cnt=0;
        for(int i=1,l,r;i<=n;i++){
            bool c;
            l=read();
            r=read();
            cin>>c;
            sm[i]={l,r,c};
            b[++cnt]=l;
            b[++cnt]=r;
        }
        sort(b+1,b+1+cnt);
        m=unique(b+1,b+1+cnt)-b-1;
        for(int i=1;i<=n;i++){
            auto[l,r,x]=sm[i];
            sm[i].l=lower_bound(b+1,b+1+m,l)-b;
            sm[i].r=lower_bound(b+1,b+1+m,r)-b;
        }
        sort(sm+1,sm+1+n,[&](node1 a,node1 b){return a.r==b.r?a.l<b.l:a.r<b.r;});
        b1(1,0,m);
        b2(1,0,m);
        ua1(1,0,m,0,0,1);
        ua2(1,0,m,0,0,1);
        for(int i=1;i<=n;i++){
            auto[l,r,x]=sm[i];
            if(x==0){
                int s=q1(1,0,m,0,l-1);
                ua2(1,0,m,r,r,s);
                um1(1,0,m,0,l-1,2);
            }else{
                int s=q2(1,0,m,0,l-1);
                ua1(1,0,m,r,r,s);
                um2(1,0,m,0,l-1,2);
            }
        }
        cout<<q1(1,0,m,0,m)%mod<<endl;
    }
    return 0;
}
```

完结撒花~
