## Hint

贪心？还是DP？

如果DP的话，怎么设状态，把贡献分拆开来？

怎么加速这个过程？

考虑差分数组。

## Solution

> 场外选手，看了洛谷标签，自己做出来了这道题。随机翻阅洛谷题解，发现和大家做法都不一样，于是发题解。这个做法仅仅需要维护一颗线段树！

### Step 1

首先，考虑贪心是没有前途的。应该要会 $\sum n\leq 5000,1\leq a_i \leq 5000$。

怎么考虑呢？套路地把整个问题分两次贡献，第一次全部操作区间，第二次全部统计每个点贡献。设第一次给 $i$ 减少了 $p_i$ 的伤害，那么总共的贡献就是 $\frac{1}{2}\sum |p_i-p_{i-1}|m+\sum [p_i\ge a_i]b_i$。这里不太好贡献绝对值，但是经过观察应该可以拆开得到 $\sum \max(p_i-p_{i-1},0)m+\sum [p_i\ge a_i]b_i$。

这里设 $dp[i][j]$ 表示前 $i$ 个人，$p_i=j$ 的价值最大值。转移就考虑 $dp[i][j]=\max_k(dp[i-1][k]+\max(j-k,0)m)+[j\ge a_i]b_i$。做到 $O(n\max{a_i})$。

### Step 2

怎么优化呢？笔者做过维护斜率转折点的题，开始考虑整体维护这个 DP 数组。然后发现操作分两步，首先给 $\geq a_i$ 的 DP 值偏移 $b_i$，然后和函数 $F(x)=\max(x,0)m$ 做 $(\max,+)$ 卷积。这里其实没有凸性，因为第一步直接破坏了这一点。

所以这道题是好题，就是因为它出了很新的东西。

接下来的分析把所有值都取反了，这样直线就可以斜率为正。

当然，可以像别的题解一样，发现转移总是要避免 $a_i$ 带来的变化，然后在 $a_i$ 前后分两次转移，打上标记。

我继续考虑这个 DP，关于卷积的转移，我就考虑差分。方法主要是画图打表找规律，然后证明。

我首先考虑 $b_i < 0$ 的情况，这里会因为取 $\min$ 把前面所有都 $\text{checkmin}$。在差分数组上就是向前匹配正数然后消除，还有剩下的就加在偏移量上。

$(m=3)\qquad [3,2,3,1] \stackrel{\text{a=3,b=-6}}{\Longrightarrow} [2,0,0,1]$

然后，观察 $b_i>0$ 的情况，发现其实 $b_i^\prime$ 大于 $m$ 肯定可以在卷积的时候把它变成 $m$，但是问题是破坏了凸性，接下来的差分不能直接接上去，应该直接用斜率为 $m$ 的直线。等到相交的时候接。在差分数组就是把多余的 $b_i^\prime-m$ 给放到后面，直到放满。

$(m=3)\qquad [3,1,3,1] \stackrel{\text{a=1,b=3}}{\Longrightarrow} [3,3,3,2]$

写线段树二分就好了。

## Some words

这道题思维很好，代码不难，就是……20分和100分之间似乎没有任何过渡……

## Code

暴力参考

```
dp[0]=0;for(int i=1;i<=5000;++i)dp[i]=m;
for(int i=1;i<=n;++i){
    dp[a[i]]=dp[a[i]]-b[i];
    if(dp[a[i]]<0){
        for(int k=a[i]-1;dp[a[i]]<0&&k>=0;--k){
            if(k==0){
                dp[k]+=dp[a[i]];
                dp[a[i]]=0;
                continue;
            }
            ll t=min(dp[k],-dp[a[i]]);
            dp[k]-=t,dp[a[i]]+=t;
        }
    }else if(dp[a[i]]>m){
        ll rem=dp[a[i]]-m;
        dp[a[i]]=m;
        for(int k=a[i]+1;k<=5000&&rem>0;++k){
            ll t=min(m-dp[k],rem);
            rem-=t,dp[k]+=t;
        }
    }
}
```

满分代码

```
#include<bits/stdc++.h>
using namespace std;
bool bg_memory;
chrono::_V2::system_clock::time_point bg_clock,en_clock;
void debugTime(){
    en_clock=chrono::high_resolution_clock::now();
    auto duration_clock=chrono::duration_cast<chrono::microseconds>(en_clock-bg_clock);
    double duration_count=duration_clock.count()*0.001;
    cerr<<"Time:"<<duration_count<<"ms"<<endl;
}
namespace GENSOKYO{
template<typename T>
void read(T &a){
    char c;a=0;int f=1;
    while(!isdigit(c=getchar()))if(c=='-')f=-1;
    do a=a*10+c-'0';
    while(isdigit(c=getchar()));
    a*=f;
}
template<typename T>
void write(T a){
    if(a<0)putchar('-'),a=-a;
    if(a>=10)write(a/10);
    putchar('0'+a%10);
}
char GC(){
    char c=getchar();
    while(c<=32)c=getchar();
    return c;
}
template<typename T1,typename T2>
void chmin(T1 &x,T2 y){if(x>y)x=y;}
template<typename T1,typename T2>
void chmax(T1 &x,T2 y){if(x<y)x=y;}
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
typedef unsigned int ui;
typedef pair<int,int> PII;
typedef pair<ll,int> PLI;
typedef __int128 lll;
mt19937 rng(chrono::system_clock::now().time_since_epoch().count());
int RRand(int n){return (ull)rng()*n>>32;}
int RRand(int l,int r){return l+RRand(r-l+1);}
void gskinit(){
}
ll n,m;
const int MAXN=500010;
ll a[MAXN],b[MAXN];
const int V=1000000000;
ll dp0;
namespace SEG{
#define mid (L+R>>1)
struct Node{
    ll s;int len;
    int ch[2];
}t[MAXN*40];int rt,tot;
int cov[MAXN*40];
int nwNode(int len){
    ++tot;
    t[tot].s=m*len;
    t[tot].len=len;
    t[tot].ch[0]=t[tot].ch[1]=0;
    cov[tot]=-1;
    return tot;
}
void pushtag(int x,int v){
    t[x].s=(ll)v*t[x].len;
    cov[x]=v;
}
void pushup(int x){
    if(!t[x].ch[0])t[x].ch[0]=nwNode(t[x].len+1>>1);
    if(!t[x].ch[1])t[x].ch[1]=nwNode(t[x].len>>1);
    t[x].s=t[t[x].ch[0]].s+t[t[x].ch[1]].s;
}
void pushdown(int x){
    if(!t[x].ch[0])t[x].ch[0]=nwNode(t[x].len+1>>1);
    if(!t[x].ch[1])t[x].ch[1]=nwNode(t[x].len>>1);
    if(cov[x]==-1)return;
    pushtag(t[x].ch[0],cov[x]);
    pushtag(t[x].ch[1],cov[x]);
    cov[x]=-1;
}
ll qry(int pos,int L=1,int R=V,int &x=rt){
    if(!x)x=nwNode(R-L+1);
    if(L==R){
        return t[x].s;
    }else{
        pushdown(x);
        if(pos<=mid)return qry(pos,L,mid,t[x].ch[0]);
        else return qry(pos,mid+1,R,t[x].ch[1]);
    }
}
void upd(int l,int r,int v,int L=1,int R=V,int &x=rt){
    if(!x)x=nwNode(R-L+1);
    if(l<=L&&R<=r){
        pushtag(x,v);
    }else{
        pushdown(x);
        if(l<=mid)upd(l,r,v,L,mid,t[x].ch[0]);
        if(r>mid)upd(l,r,v,mid+1,R,t[x].ch[1]);
        pushup(x);
    }
}
ll Val;
int findL(int qr,int L=1,int R=V,int &x=rt){
    if(!x)x=nwNode(R-L+1);
    if(R<=qr){
        if(t[x].s<=Val){
            Val-=t[x].s;
            return -1;
        }
        if(L==R)return L;
        pushdown(x);
        if(t[t[x].ch[1]].s>Val){
            return findL(qr,mid+1,R,t[x].ch[1]);
        }else{
            Val-=t[t[x].ch[1]].s;
            return findL(qr,L,mid,t[x].ch[0]);
        }
    }else{
        int res=-1;
        pushdown(x);
        if(res==-1&&qr>mid)res=findL(qr,mid+1,R,t[x].ch[1]);
        if(res==-1)res=findL(qr,L,mid,t[x].ch[0]);
        return res;
    }
}
int findR(int ql,int L=1,int R=V,int &x=rt){
    if(!x)x=nwNode(R-L+1);
    if(ql<=L){
        if(m*t[x].len-t[x].s<=Val){
            Val-=m*t[x].len-t[x].s;
            return -1;
        }
        if(L==R)return L;
        pushdown(x);
        if(m*t[t[x].ch[0]].len-t[t[x].ch[0]].s<=Val){
            Val-=m*t[t[x].ch[0]].len-t[t[x].ch[0]].s;
            return findR(ql,mid+1,R,t[x].ch[1]);
        }else{
            return findR(ql,L,mid,t[x].ch[0]);
        }
    }else{
        int res=-1;
        pushdown(x);
        if(res==-1&&ql<=mid)res=findR(ql,L,mid,t[x].ch[0]);
        if(res==-1)res=findR(ql,mid+1,R,t[x].ch[1]);
        return res;
    }
}
#undef mid
}
int cT=0;
void main(){
    read(n),read(m);
    for(int i=1;i<=n;++i)read(a[i]),read(b[i]);
    dp0=0;
    SEG::rt=SEG::tot=0;
    // cerr<<"? "<<SEG::qry(1)<<endl;
    for(int i=1;i<=n;++i){
        ll v=SEG::qry(a[i])-b[i];
        SEG::upd(a[i],a[i],v);
        if(v<0){
            SEG::Val=-v;
            int res=-1;
            if(1<=a[i]-1){
                res=SEG::findL(a[i]-1);
                v=-SEG::Val;
                if((res==-1?1:res+1)<=a[i]-1)SEG::upd(res==-1?1:res+1,a[i]-1,0);
                if(res!=-1){
                    ll vr=SEG::qry(res),t;
                    t=min(vr,-v);
                    vr-=t,v+=t;
                    SEG::upd(res,res,vr);
                }
            }
            dp0+=v;
            SEG::upd(a[i],a[i],v=0);
        }else if(v>m){
            ll rem=v-m;
            SEG::upd(a[i],a[i],m);
            if(a[i]+1<=V){
                SEG::Val=rem;
                int res=SEG::findR(a[i]+1);
                rem=SEG::Val;
                if(a[i]+1<=(res==-1?V:res-1))SEG::upd(a[i]+1,(res==-1?V:res-1),m);
                if(res!=-1){
                    ll vr=SEG::qry(res);
                    ll t=min(m-vr,rem);
                    rem-=t,vr+=t;
                    SEG::upd(res,res,vr);
                }
            }
        }
    }
    printf("%lld\n",-dp0);
}
}
bool en_memory;
signed main(){
    bg_clock=chrono::high_resolution_clock::now();
    GENSOKYO::gskinit();
    int T=1;cin>>T;
    while(T--)GENSOKYO::main();
    debugTime();
    double memory_used=(&en_memory-&bg_memory)/1024.0/1024;
    cerr<<"Memory: "<<memory_used<<"MB"<<endl;
    return 0;
}
```
