首先有一个显然的 $O(n\log V\log n)$ 的做法，单独考虑每一位，且只考虑有效操作，然后问题就变成了区间取 $\max$ 区间取 $\min$ 和区间取反。这个用线段树是好做的。

但是双 $\log$ 的常数过大，拼尽全力才卡到 40pts。

然后询问 Purslane，Purslane 发表重要言论：

![](https://cdn.luogu.com.cn/upload/image_hosting/q0obne5e.png)

所以考虑这三种操作怎么用位运算表示。不难想到可以把操作分开，与的一起处理，或的一起处理，异或的一起处理，用一个数表示执行同一种操作的位，这个数可以看做位置集合。这样原来的 $\log V$ 就可以降到常数级别。

由于还有查询操作，所以线段树维护的信息一定是区间与，区间或和区间异或。标记跟着操作，也就是有推平成 $1$，推平成 $0$ 和取反。

需要考虑的问题只有修改的时候打标记，以及标记下放的情况。

首先考虑区间推平的情况。实际上两种区间推平都是一样的，都是把相应位置的与和或改成推平的值。异或需要单独考虑，如果是推平成 $1$ 且区间长度为奇数的话，那么相应位置就是 $1$，否则就是 $0$。然后在对应推平标记加上这些位置，顺便把这些位置的取反标记清空。

然后是区间取反的情况。修改区间异或值是简单的，考虑区间长度，同样还是奇数就给相应位置取反，偶数就不变。但是此时区间与和区间或就比较难办，因为这两个运算都是只要区间里有某个值，就是这个值的类型，不依赖数量。所以只有相应位置的区间，值全部相同才会产生有效变化。值全部相同其实可以直接利用区间与和区间或的信息查询，如果区间或为 $0$，就说明全部为 $0$；如果区间与为 $1$，就说明全部为 $1$。所以区间与和区间或的值也是可以处理的。标记同样也要特殊处理，对于有区间推平标记的，考虑把区间推平标记转到取反的推平标记，然后这些位置的翻转标记就不打了；其余的翻转标记正常。

然后实现起来会有很多细节。同时推荐直接 ```#define int long long```，可以有效减小出错概率。

时间复杂度就是 $O(n\log n)$ 的。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
inline long long read()
{
    long long re=0,f=1;
    char ch=getchar();
    while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
    while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^48),ch=getchar();
    return re*f;
}
const int N=5e5+5;
long long a[N];
char str[63][N];
long long ta[N<<2],tx[N<<2],to[N<<2],taga[N<<2],tago[N<<2],tagx[N<<2];
long long ALL=(1ull<<63)-1;
void push_up(int num)
{
    ta[num]=ta[num*2]&ta[num*2+1];
    to[num]=to[num*2]|to[num*2+1];
    tx[num]=tx[num*2]^tx[num*2+1];
    taga[num]=ALL-to[num];
    tago[num]=ta[num];
}
void add_taga(int num,int l,int r,long long x)
{//把x的位置覆盖成0
    ta[num]&=ALL-x;
    to[num]&=ALL-x;
    tx[num]&=ALL-x;
    tago[num]&=ALL-x;
    tagx[num]&=ALL-x;
    taga[num]|=x;
}
void add_tago(int num,int l,int r,long long x)
{//把x的位置覆盖成1
    ta[num]|=x;
    to[num]|=x;
    if((r-l+1)&1) tx[num]|=x;
    else tx[num]&=ALL-x;
    taga[num]&=ALL-x;
    tagx[num]&=ALL-x;
    tago[num]|=x;
}
void add_tagx(int num,int l,int r,long long x)
{//把x的位置翻转
    if((r-l+1)&1) tx[num]^=x;
    long long r0=taga[num]&x,r1=tago[num]&x;//r0即翻转前为0的位置
    tagx[num]^=x^r0^r1;
    ta[num]&=ALL-r1;
    ta[num]|=r0;
    to[num]&=ALL-r1;
    to[num]|=r0;
    taga[num]&=ALL-r0;
    taga[num]|=r1;
    tago[num]&=ALL-r1;
    tago[num]|=r0;
}
void push_down(int num,int l,int r)
{
    int mid=(l+r)>>1;
    add_taga(num*2,l,mid,taga[num]);
    add_taga(num*2+1,mid,r+1,taga[num]);
    add_tago(num*2,l,mid,tago[num]);
    add_tago(num*2+1,mid,r+1,tago[num]);
    add_tagx(num*2,l,mid,tagx[num]);
    add_tagx(num*2+1,mid+1,r,tagx[num]);
    tagx[num]=0;
}
void build(int num,int l,int r)
{
    if(l==r)
    {
        ta[num]=tx[num]=to[num]=a[l];
        taga[num]=ALL-to[num];
        tago[num]=ta[num];
        return ;
    }
    int mid=(l+r)>>1;
    build(num*2,l,mid);
    build(num*2+1,mid+1,r);
    push_up(num);
}
void modify1(int num,int l,int r,int pl,int pr,long long x)
{
    if(l>=pl&&r<=pr)
    {
        add_taga(num,l,r,x);
        return ;
    }
    push_down(num,l,r);
    int mid=(l+r)>>1;
    if(pl<=mid) modify1(num*2,l,mid,pl,pr,x);
    if(pr>mid) modify1(num*2+1,mid+1,r,pl,pr,x);
    push_up(num);
}
void modify2(int num,int l,int r,int pl,int pr,long long x)
{
    if(l>=pl&&r<=pr)
    {
        add_tago(num,l,r,x);
        return ;
    }
    push_down(num,l,r);
    int mid=(l+r)>>1;
    if(pl<=mid) modify2(num*2,l,mid,pl,pr,x);
    if(pr>mid) modify2(num*2+1,mid+1,r,pl,pr,x);
    push_up(num);
}
void modify3(int num,int l,int r,int pl,int pr,long long x)
{
    if(l>=pl&&r<=pr)
    {
        add_tagx(num,l,r,x);
        return ;
    }
    push_down(num,l,r);
    int mid=(l+r)>>1;
    if(pl<=mid) modify3(num*2,l,mid,pl,pr,x);
    if(pr>mid) modify3(num*2+1,mid+1,r,pl,pr,x);
    push_up(num);
}
long long query1(int num,int l,int r,int pl,int pr)
{
    if(l>=pl&&r<=pr) return ta[num];
    push_down(num,l,r);
    int mid=(l+r)>>1;
    if(pl>mid) return query1(num*2+1,mid+1,r,pl,pr);
    if(pr<=mid) return query1(num*2,l,mid,pl,pr);
    return query1(num*2,l,mid,pl,pr)&query1(num*2+1,mid+1,r,pl,pr);
}
long long query2(int num,int l,int r,int pl,int pr)
{
    if(l>=pl&&r<=pr) return to[num];
    push_down(num,l,r);
    int mid=(l+r)>>1;
    if(pl>mid) return query2(num*2+1,mid+1,r,pl,pr);
    if(pr<=mid) return query2(num*2,l,mid,pl,pr);
    return query2(num*2,l,mid,pl,pr)|query2(num*2+1,mid+1,r,pl,pr);
}
long long query3(int num,int l,int r,int pl,int pr)
{
    if(l>=pl&&r<=pr) return tx[num];
    push_down(num,l,r);
    int mid=(l+r)>>1;
    if(pl>mid) return query3(num*2+1,mid+1,r,pl,pr);
    if(pr<=mid) return query3(num*2,l,mid,pl,pr);
    return query3(num*2,l,mid,pl,pr)^query3(num*2+1,mid+1,r,pl,pr);
}
signed main(){
#if __MY_TEST__
    freopen(".in","r",stdin);
    freopen(".out","w",stdout);
#endif
    int n=read(),m=read(),q=read();
    for(int i=1;i<=n;i++) a[i]=read();
    for(int i=1;i<=m;i++) for(int j=0;j<63;j++)
    {
        char &ch=str[j][i];
        ch=getchar();
        while(!isalpha(ch)) ch=getchar();
    }
    build(1,1,n);
    while(q--)
    {
        int opt=read();
        if(opt==1)
        {
            int l=read(),r=read(),num=read();
            long long x=read();
            long long oo=0,oa=0,ox=0;
            for(int i=0;i<63;i++)
            {
                int xx=x>>i&1;
                if(str[i][num]=='A'&&!xx) oa|=1ll<<i;
                if(str[i][num]=='O'&&xx) oo|=1ll<<i;
                if(str[i][num]=='X'&&xx) ox|=1ll<<i;
            }
            modify1(1,1,n,l,r,oa);
            modify2(1,1,n,l,r,oo);
            modify3(1,1,n,l,r,ox);
            // cout<<oa<<' '<<oo<<' '<<ox<<'\n';
        }
        else
        {
            int l=read(),r=read(),num=read();
            long long ans=0;
            long long oo=0,oa=0,ox=0;
            for(int i=0;i<63;i++)
            {
                if(str[i][num]=='A') oa|=1ll<<i;
                if(str[i][num]=='O') oo|=1ll<<i;
                if(str[i][num]=='X') ox|=1ll<<i;
            }
            ans=(query1(1,1,n,l,r)&oa)|(query2(1,1,n,l,r)&oo)|(query3(1,1,n,l,r)&ox);
            cout<<ans<<'\n';
        }
    }
}
```
