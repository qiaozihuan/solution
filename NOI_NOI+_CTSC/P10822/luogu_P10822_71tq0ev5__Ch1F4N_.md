考虑求出每个数上一次出现位置后，这个问题变成数区间中有多少个子区间满足其中权值小于左端点的数数量为偶数，考虑对于一个 $r$ 将所有 $l$ 的答案扔到线段树上维护，每次新加入一个 $r$ 实际上就是让左端点在区间 $(pre_r,r]$ 内的所有区间奇偶翻转，再结合要回答子区间询问，所以线段树要支持区间翻转 $1,0$ 与查询区间历史和，考虑矩阵上维护区间 $0,1$ 的数量与历史和即可，本题使用矩阵较为卡常，笔者使用了将 vector 换成链表与将不同大小的矩阵不同封装的方法，下面给出笔者实现。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace IO{
    const int SIZE=1<<21;
    static char ibuf[SIZE],obuf[SIZE],*iS,*iT,*oS=obuf,*oT=oS+SIZE-1;
    int qr;
    char qu[55],c;
    bool f;
    #define getchar() (IO::iS==IO::iT?(IO::iT=(IO::iS=IO::ibuf)+fread(IO::ibuf,1,IO::SIZE,stdin),(IO::iS==IO::iT?EOF:*IO::iS++)):*IO::iS++)
    #define putchar(x) *IO::oS++=x,IO::oS==IO::oT?flush():0
    #define flush() fwrite(IO::obuf,1,IO::oS-IO::obuf,stdout),IO::oS=IO::obuf
    #define puts(x) IO::Puts(x)
    template<typename T>
    inline void read(T&x){
        for(f=1,c=getchar();c<48||c>57;c=getchar())f^=c=='-';
        for(x=0;c<=57&&c>=48;c=getchar()) x=(x<<1)+(x<<3)+(c&15);
        x=f?x:-x;
    }
    template<typename T>
    inline void write(T x){
        if(!x) putchar(48); if(x<0) putchar('-'),x=-x;
        while(x) qu[++qr]=x%10^48,x/=10;
        while(qr) putchar(qu[qr--]);
    }
    inline void Puts(const char*s){
        for(int i=0;s[i];++i)
            putchar(s[i]);
        putchar('\n');
    }
    struct Flusher_{~Flusher_(){flush();}}io_flusher_;
}
using IO::read;
using IO::write;
const int maxn = 5e5+1;
struct Matrix{
    long long a[3][3];
    int n,m;
    Matrix(int N=0,int M=0){
        n=N,m=M;
        for(int i=0;i<n;i++)
            for(int j=0;j<m;j++) a[i][j]=0;
    }
    Matrix operator*(const Matrix &x){
        Matrix res=Matrix(n,x.m);
        for(int i=0;i<n;i++)
            for(int j=0;j<m;j++)
                for(int k=0;k<x.m;k++) res.a[i][k]=(res.a[i][k]+a[i][j]*x.a[j][k]);
        return res;
    }
    Matrix operator+(const Matrix &x){
        Matrix res=Matrix(n,m);
        for(int i=0;i<n;i++)
            for(int j=0;j<m;j++) res.a[i][j]=(a[i][j]+x.a[i][j]);
        return res;
    }
}e,tag[maxn<<2],tg1,tg2;
struct info{
    long long a[1][3];
    int n,m;
    info(int N=0,int M=0){
        n=N,m=M;
        for(int i=0;i<n;i++)
            for(int j=0;j<m;j++) a[i][j]=0;
    }
    info operator*(const Matrix &x){
        info res=info(n,x.m);
        for(int i=0;i<n;i++)
            for(int j=0;j<m;j++)
                for(int k=0;k<x.m;k++) res.a[i][k]=(res.a[i][k]+a[i][j]*x.a[j][k]);
        return res;
    }
    info operator+(const info &x){
        info res=info(n,m);
        for(int i=0;i<n;i++)
            for(int j=0;j<m;j++) res.a[i][j]=(a[i][j]+x.a[i][j]);
        return res;
    }
}tr[maxn<<2],sip;
void pushup(int cur){tr[cur]=tr[cur<<1]+tr[cur<<1|1];}
void pushdown(int cur){
    bool flag=true;
    for(int i=0;i<3;i++)
        for(int j=0;j<3;j++)
            if(tag[cur].a[i][j]!=e.a[i][j]) flag=false;
    if(flag==true) return ;
    tr[cur<<1]=tr[cur<<1]*tag[cur];
    tag[cur<<1]=tag[cur<<1]*tag[cur];
    tr[cur<<1|1]=tr[cur<<1|1]*tag[cur];
    tag[cur<<1|1]=tag[cur<<1|1]*tag[cur];
    tag[cur]=e;
    return ;
}
void mul(int cur,int lt,int rt,int l,int r,Matrix c){
    if(l>r) return ;
    if(l<=lt&&rt<=r){
        tr[cur]=tr[cur]*c;
        tag[cur]=tag[cur]*c;
        return ;
    }
    pushdown(cur);
    int mid=(lt+rt)>>1;
    if(l<=mid) mul(cur<<1,lt,mid,l,r,c);
    if(r>mid) mul(cur<<1|1,mid+1,rt,l,r,c);
    pushup(cur);
}
info ask(int cur,int lt,int rt,int l,int r){
    if(l>r) return info(1,3);
    if(l<=lt&&rt<=r) return tr[cur];
    pushdown(cur);
    int mid=(lt+rt)>>1;
    if(l<=mid&&r>mid) return ask(cur<<1,lt,mid,l,r)+ask(cur<<1|1,mid+1,rt,l,r);
    else if(l<=mid) return ask(cur<<1,lt,mid,l,r);
    else return ask(cur<<1|1,mid+1,rt,l,r);
}
int n,q;
long long answer[maxn];
int cnt[maxn];
struct star{
    int l,id,nxt;
}edge[maxn];
int head[maxn],tot;
int pre[maxn],a[maxn];
int main(){
    read(n);
    for(int i=1;i<=n;i++){
        read(a[i]);
        pre[i]=cnt[a[i]];
        cnt[a[i]]=i;
    }
    read(q);
    for(int i=1;i<=q;i++){
        int l,r;
        read(l);
        read(r);
        edge[++tot].l=l,edge[tot].id=i;
        edge[tot].nxt=head[r];
        head[r]=tot;
    }
    e=Matrix(3,3);
    sip=info(1,3);
    sip.a[0][0]=0;
    sip.a[0][1]=1;
    sip.a[0][2]=0;
    for(int i=0;i<3;i++) e.a[i][i]=1;
    for(int i=0;i<(maxn<<2);i++) tag[i]=e,tr[i]=sip;
    tg1=Matrix(3,3),tg2=Matrix(3,3);//翻转 不翻转
    tg1.a[0][1]=tg1.a[0][2]=tg1.a[1][0]=tg1.a[2][2]=1;
    tg2.a[0][0]=tg2.a[0][2]=tg2.a[1][1]=tg2.a[2][2]=1;
    for(int i=1;i<=n;i++){
        mul(1,1,n,pre[i]+1,i,tg1);
        mul(1,1,n,1,pre[i],tg2);
        for(int now=head[i];now;now=edge[now].nxt){
            info d=ask(1,1,n,edge[now].l,i);
            answer[edge[now].id]=d.a[0][2]+d.a[0][0];
        }
    }
    for(int i=1;i<=q;i++) write(answer[i]),putchar('\n');
    return 0;
}
```
