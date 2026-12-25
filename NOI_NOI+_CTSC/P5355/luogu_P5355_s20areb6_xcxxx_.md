好像所有题解都用了根号分治？这里讲一个不用根号分治的做法。

前三个操作别的题解讲得已经很详细了，在此略去。

先考虑被除数靠右的情况，靠左的情况反过来同样处理一遍即可。

从左往右扫描线，现在扫描到了 $i$，对每个数 $x$ 维护 $pos_x$ 表示最靠右的一个 $j$ 满足存在 $k\in [j,i]$ 使 $x\cdot a_j=a_k$，这样对于右端点为 $i$ 的询问直接判断 $pos_x$ 是否 $\ge l$ 即可。

要维护这个 $pos_x$ 只需要加入每个数的时候将其分解因数，若有 $x\cdot y=a_i$，那么用 $x$ 最后一次出现的位置更新 $pos_y$ 即可，详情见代码。（操作 4）复杂度 $O(n\sqrt n)$，瓶颈在分解质因数。

```cpp
#include<bits/stdc++.h>
#define debug(...) fprintf(stderr,__VA_ARGS__)
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,l,r) for(int i=(l);i>=(r);i--)
using namespace std;
int rd() {int x=0,f=1;char c=getchar();while(!isdigit(c))f=c=='-'?-1:f,c=getchar();while(isdigit(c))x=x*10+(c^48),c=getchar();return x*f;}
const int N=100005,B=320;
int n,m,a[N];
bool ans[N];
struct query {int o,l,r,x,id;}q[N];
bool operator<(query a,query b) {return a.l/B!=b.l/B?a.l<b.l:a.r<b.r;}
int cnt[N];
bitset<N> S,T;
void add(int x) {
    if(!cnt[x]) S[x]=1,T[N-x]=1;
    cnt[x]++;
}
void del(int x) {
    cnt[x]--;
    if(!cnt[x]) S[x]=0,T[N-x]=0;
}
int lst[N],pos[N];
signed main() {
    n=rd(),m=rd();
    rep(i,1,n) a[i]=rd();
    rep(i,1,m) q[i].o=rd(),q[i].l=rd(),q[i].r=rd(),q[i].x=rd(),q[i].id=i;
    sort(q+1,q+1+m);
    int L=1,R=0;
    rep(i,1,m) {
        while(L>q[i].l) L--,add(a[L]);
        while(R<q[i].r) R++,add(a[R]);
        while(L<q[i].l) del(a[L]),L++;
        while(R>q[i].r) del(a[R]),R--;
        int o=q[i].o,x=q[i].x,id=q[i].id;
        if(o==1) ans[id]=!!(S&(S<<x)).count();
        if(o==2) ans[id]=!!(S&(T>>(N-x))).count();
        if(o==3) for(int i=1;i*i<=x;i++) if(x%i==0&&S[i]&&S[x/i]) {ans[id]=1;break;}
    }
    sort(q+1,q+1+m,[](query a,query b){return a.r<b.r;});
    int p=1;
    rep(i,1,n) {
        lst[a[i]]=i;
        for(int j=1;j*j<=a[i];j++) if(a[i]%j==0) {
            pos[j]=max(pos[j],lst[a[i]/j]);
            pos[a[i]/j]=max(pos[a[i]/j],lst[j]);
        }
        for(;q[p].r==i;p++) if(q[p].o==4) ans[q[p].id]|=(pos[q[p].x]>=q[p].l);
    }
    sort(q+1,q+1+m,[](query a,query b){return a.l<b.l;});
    p=m;
    rep(i,0,100000) lst[i]=pos[i]=n+1;
    per(i,n,1) {
        lst[a[i]]=i;
        for(int j=1;j*j<=a[i];j++) if(a[i]%j==0) {
            pos[j]=min(pos[j],lst[a[i]/j]);
            pos[a[i]/j]=min(pos[a[i]/j],lst[j]);
        }
        for(;q[p].l==i;p--) if(q[p].o==4) ans[q[p].id]|=(pos[q[p].x]<=q[p].r);
    }
    rep(i,1,m) puts(ans[i]?"yuno":"yumi");
    return 0;
}
```
