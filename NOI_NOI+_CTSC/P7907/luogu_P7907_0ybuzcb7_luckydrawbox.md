注意到当 $[l',r']\in[l,r]$ 时，$[l',r']$ 内的颜色种类数与 $[l,r]$ 内的相同 $\land r'-l'+1$ 最小 $\Leftrightarrow$ $[l',r']$ 内的颜色种类数最多 $\land$ $r'-l'+1$ 最小，也就是求二元组 $(cnt,len)_{[l',r']}$ 的最值，其中第一关键字 $cnt$ 最大，第二关键字 $len$ 最小。把第二关键字取反，再把两个值压成 ``long long`` 类型，就变成了求区间内整数的最大值 $\max_{[l',r']\in[l,r]}\{w[l',r']\}$。

这个东西是非常典的扫描线 + 历史最值，扫描线每次右端点移动时，对 $w$ 的影响可以用区间加来表示，于是用线段树维护区间加 + 历史最值即可。

常数巨大，要大力卡常才能勉强过。

### Code

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
long long read(){
    long long x=0,f=1;char ch=getchar();
    while(!isdigit(ch))
    {if(ch=='-') f=-1;ch=getchar();}
    while(isdigit(ch)){x=x*10+ch-48;ch=getchar();}
    return x*f;
}
void write(long long x){
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar(x%10+'0');
}
const int N=2e6+10;
const ll inf=1e17;
const ll B=(1ll<<25ll),B1=((1ll<<25ll)-1);
int n,q;
int a[N],lst[N],ans[N];
struct que{
    int l,r;
}qu[N];
basic_string<int>ad[N];
#define chkmx(x,y) if(x<y)x=y;
#define pl p<<1
#define pr p<<1|1
struct Segment{
    ll tag[N<<2],mx[N<<2],hmx[N<<2],htag[N<<2];
    void pushup(int p){
        hmx[p]=max(hmx[pl],hmx[pr]);
        mx[p]=max(mx[pl],mx[pr]);
    }
    void pushdown(int p){
        if(tag[p]){
            chkmx(hmx[pl],mx[pl]+htag[p]);
            chkmx(htag[pl],tag[pl]+htag[p]);
            tag[pl]+=tag[p],mx[pl]+=tag[p];
            chkmx(hmx[pr],mx[pr]+htag[p]);
            chkmx(htag[pr],tag[pr]+htag[p]);
            tag[pr]+=tag[p],mx[pr]+=tag[p];
            tag[p]=0;htag[p]=-inf;
        }
    }
    void change(int p,int l,int r,ll v,int L=1,int R=n){
        if(l<=L&&R<=r){
            chkmx(hmx[p],mx[p]+v);
            chkmx(htag[p],tag[p]+v);
            tag[p]+=v,mx[p]+=v;
            return;
        }
        int mid=(L+R)>>1;
        pushdown(p);
        if(l<=mid)change(pl,l,r,v,L,mid);
        if(r>mid)change(pr,l,r,v,mid+1,R);
        pushup(p);
    }
    ll ask(int p,int l,int r,int L=1,int R=n){
        if(l<=L&&R<=r)return hmx[p];
        int mid=(L+R)>>1;
        pushdown(p);
        if(r<=mid)return ask(pl,l,r,L,mid);
        if(l>mid)return ask(pr,l,r,mid+1,R);
        return max(ask(pl,l,r,L,mid),ask(pr,l,r,mid+1,R));
    }
    void build(int p,int L=1,int R=n){
        if(L==R){
            hmx[p]=mx[p]=B;
            return ;
        }
        int mid=(L+R)>>1;
        build(pl,L,mid);build(pr,mid+1,R);
        pushup(p);
    }
}tr;
int main(){
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    n=read();
    for(int i=1;i<=n;i++){
        a[i]=read();
    }
    q=read();
    for(int i=1;i<=q;i++){
        qu[i].l=read(),qu[i].r=read();
        ad[qu[i].r].push_back(i);
    }
    tr.build(1);
    for(int i=1;i<=n;i++){
        if(lst[a[i]])tr.change(1,1,lst[a[i]],-1);
        tr.change(1,lst[a[i]]+1,i,B1);
        lst[a[i]]=i;
        for(int u:ad[i]){
            ans[u]=B-(tr.ask(1,qu[u].l,i)&B1);
        }
    }
    for(int i=1;i<=q;i++){
        write(ans[i]);putchar('\n');
    }
    return 0;
}
```
