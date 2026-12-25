单次查询 $O(1)$ 做法。

普通线段树维护摩尔投票可以参考另一篇题解。

考虑到没有修改，所以使用猫树优化。

而求出的数有可能是错误的，所以需要查询区间内这个数的出现次数，考虑离线后扫描线可以做到线性。

因为时间复杂度瓶颈在排序，所以使用桶排。

加上快读后卡到最优解第七。

代码中有猫树建树的递归与非递归形式，可以参考。

时间复杂度为 $O(n\log n+q)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
int a[524289];
// struct tree
// {
//     int l,r,id,cnt;
// }t[524289<<2];
inline pair<int,int> merge(pair<int,int> x,pair<int,int> y)
{
    if(x.first==y.first) return {x.first,x.second+y.second};
    if(x.second<y.second) return {y.first,y.second-x.second};
    if(x.second>y.second) return {x.first,x.second-y.second};
    return {0,0};
}
// void up(int u)
// {
//     if(t[u*2].id==t[u*2+1].id)
//     {
//         t[u].id=t[u*2].id;
//         t[u].cnt=t[u*2].cnt+t[u*2+1].cnt;
//     }
//     else
//     {
//         if(t[u*2].cnt<t[u*2+1].cnt)
//         {
//             t[u].id=t[u*2+1].id;
//             t[u].cnt=t[u*2+1].cnt-t[u*2].cnt;
//         }
//         else if(t[u*2].cnt>t[u*2+1].cnt)
//         {
//             t[u].id=t[u*2].id;
//             t[u].cnt=t[u*2].cnt-t[u*2+1].cnt;
//         }
//         else t[u].id=t[u].cnt=0;
//     }
// }
// void build(int u,int l,int r)
// {
//     t[u]={l,r,0,0};
//     if(l==r)
//     {
//         t[u].id=a[l];
//         t[u].cnt=1;
//         return;
//     }
//     int mid=(l+r)/2;
//     build(u*2,l,mid);
//     build(u*2+1,mid+1,r);
//     up(u);
// }
// pair<int,int> query(int u,int ql,int qr)
// {
//     int l=t[u].l,r=t[u].r;
//     if(l>qr||r<ql) return {0,0};
//     if(ql<=l&&r<=qr)
//     {
//         return {t[u].id,t[u].cnt};
//     }
//     int mid=(l+r)/2;
//     if(qr<=mid) return query(u*2,ql,qr);
//     if(ql>mid) return query(u*2+1,ql,qr);
//     return merge(query(u*2,ql,qr),query(u*2+1,ql,qr));
// }
struct node
{
    int pos,id,v;
    int qid;
};
vector<node> head[524289];
vector<node> seg;
bool cmp(node x,node y)
{
    return x.pos<y.pos;
}
int ansc[524289];
int sum[524289];
int cur[524289];
int q_len[524289];
pair<int,int> t[20][524289];
int n,m;
void build(int k,int N)
{
    for(int d=0;d<k;d++)
    {
        int len=1<<d;
        for(int i=0;i<n;i+=(len<<1))
        {
            if(i>=N) break;
            int mid=i+len-1;
            t[d][mid]={a[mid],1};
            if(mid+1<N) t[d][mid+1]={a[mid+1],1};
            for(int j=min(mid-1,N-1);j>=i;j--) t[d][j]=merge({a[j],1},t[d][j+1]);
            for(int j=mid+2;j<=min(N-1,mid+len);j++) t[d][j]=merge(t[d][j-1],{a[j],1});
        }
    }
}
// void build(int l,int r,int d)
// {
//     // if(l==r) return;
//     // int mid=(l+r)/2;
//     // t[d][mid]={a[mid],1};
//     // t[d][mid+1]={a[mid+1],1};
//     // for(int i=mid-1;i>=l;i--) t[d][i]=merge({a[i],1},t[d][i+1]);
//     // for(int i=mid+2;i<=r;i++) t[d][i]=merge({a[i],1},t[d][i-1]);
//     // build(l,mid,d-1);
//     // build(mid+1,r,d-1);
//     for(int d=0;d<=__lg(n);d++)
//     {
//         int len=1<<d;
//         for(int mid=len;mid<=n;mid+=2*len)
//         {
//             t[d][mid]={a[mid],1};
//             int L=max(1,mid-len+1);
//             for(int i=mid-1;i>=L;i--)
//             {
//                 t[d][i]=merge({a[i],1},t[d][i+1]);
//             }
//             if(mid+1<=n)
//             {
//                 t[d][mid+1]={a[mid+1],1};
//                 int R=min(n,mid+len);
//                 for(int i=mid+2;i<=R;i++)
//                 {
//                     t[d][i]=merge({a[i],1},t[d][i-1]);
//                 }
//             }
//         }
//     }
// }
pair<int,int> query(int l,int r)
{
    if(l==r) return {a[l],1};
    int d=31-__builtin_clz(l^r);
    return merge(t[d][l],t[d][r]);
}
namespace IO
{
    constexpr auto IO_maxn=1<<20;char IO_in[IO_maxn],IO_out[IO_maxn],* IO_p1=IO_in,* IO_p2=IO_in,* IO_p3=IO_out;
    inline void IO_flush() { fwrite(IO_out,1,IO_p3-IO_out,stdout); }
    inline char IO_getch() { return (IO_p1==IO_p2&&(IO_p2=(IO_p1=IO_in)+fread(IO_in,1,IO_maxn,stdin),IO_p1==IO_p2)?EOF:*IO_p1++); }
    inline void IO_putch(const char& IO_x) { (IO_p3==IO_out+IO_maxn&&(IO_flush(),IO_p3=IO_out),*IO_p3++=(IO_x)); }
    template<typename type>inline type IO_read(type& IO_x) { IO_x=0;bool IO_flag(0);char IO_ch=IO_getch();while(!isdigit(IO_ch)) { IO_flag^=IO_ch=='-',IO_ch=IO_getch(); }while(isdigit(IO_ch)) { IO_x=(IO_x<<1)+(IO_x<<3)+(IO_ch^48),IO_ch=IO_getch(); }return IO_flag?IO_x=-IO_x:IO_x; }
    inline char IO_read(char& IO_x) { do IO_x=IO_getch();while(isspace(IO_x));return IO_x; }
    inline void IO_read(char* IO_x) { static char IO_ch;IO_read(IO_ch);do { *(IO_x++)=IO_ch; } while(!isspace(IO_ch=IO_getch())&&~IO_ch); }
    inline void IO_read(std::string& IO_x) { static char IO_ch;IO_read(IO_ch),IO_x.clear();do { IO_x+=IO_ch; } while(!isspace(IO_ch=IO_getch())&&~IO_ch); }
    inline void IO_write(const char& IO_x) { IO_putch(IO_x); }
    template<typename type>inline void IO_write(type* IO_x) { while(*IO_x)IO_putch(*(IO_x++)); }
    inline void IO_write(const std::string& IO_x) { for(register int IO_i=0,IO_len=IO_x.length();IO_i<IO_len;++IO_i)IO_putch(IO_x[IO_i]); }
    template<typename type>inline void IO_write(type IO_x) { if(IO_x<0)IO_x=-IO_x,IO_putch('-');static short IO_Stack[50],IO_top(0);do { IO_Stack[++IO_top]=IO_x%10,IO_x/=10; } while(IO_x);while(IO_top) { IO_putch(IO_Stack[IO_top--]|48); } }
    struct IO_Basic
    {
        template<typename type>IO_Basic& operator>>(type& IO_x) { IO_x=IO_read(IO_x);return (*this); }
        template<typename type>IO_Basic& operator<<(const type& IO_x) { IO_write(IO_x);return (*this); }
    }IO_Cin,IO_Cout;
class Flush { public:~Flush() { IO_flush(); } }_;
}using namespace IO;
#define cin IO_Cin 
#define cout IO_Cout
int main()
{
    cin>>n>>m;
    int N=n;
    for(int i=0;i<N;i++)
    {
        cin>>a[i];
    }
    int x=1,k=0;
    while(x<N)
    {
        x<<=1;
        k++;
    }
    n=x;
    for(int i=N;i<n;i++)
    {
        a[i]=0;
    }
    build(k,N);
    seg.reserve(m<<1);
    for(int i=1;i<=m;i++)
    {
        int l,r;
        cin>>l>>r;
        l--,r--;
        q_len[i]=r-l+1;
        pair<int,int> res=query(l,r);
        ansc[i]=res.first;
        if(ansc[i]!=0)
        {
            if(l>0) head[l-1].push_back({l-1,i,-1,ansc[i]});
            head[r].push_back({r,i,1,ansc[i]});
        }
    }
    for(int i=0;i<N;i++)
    {
        for(auto&x:head[i]) seg.push_back(x);
    }
    int sid=0,siz=seg.size();
    for(int i=0;i<N;i++)
    {
        cur[a[i]]++;
        while(sid<siz&&seg[sid].pos==i)
        {
            sum[seg[sid].id]+=seg[sid].v*cur[seg[sid].qid];
            sid++;
        }
    }
    for(int i=1;i<=m;i++)
    {
        if(ansc[i]&&(sum[i]<<1)>q_len[i])
        {
            cout<<ansc[i]<<'\n';
        }
        else cout<<"0\n";
    }
    return 0;
}
```
