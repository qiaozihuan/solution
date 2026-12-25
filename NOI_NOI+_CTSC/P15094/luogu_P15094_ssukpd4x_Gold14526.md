两个修改操作都只会影响 $O(1)$ 种颜色，于是考虑操作分块，把其中被修改到的元素和没被修改到的元素分开做。

对于没修改到的元素，只需要做静态区间数颜色即可，从左往右扫描线，每次到一个位置就把这个位置加一，上一个颜色等于这个位置的地方减一，然后查询的时候区间求和即可，用 $O(1)-O(\sqrt{n})$ 分块平衡一下。

对于修改到的元素，对每个颜色分别做，所有颜色被修改到的总块数是 $O(n)$ 的，对于每个元素，直接枚举每个修改到这个颜色的块并依次处理所有该块中的操作即可，用 $O(\sqrt{n})-O(1)$ 分块平衡一下。

注意操作三除了新修改到的 $t$ 属于被修改到的颜色，操作前的 $a_x$ 也算被修改到的颜色。

时间复杂度单根号，空间线性。

常数比较大，需要卡常。

```cpp
#include<bits/stdc++.h>
#define cint const int
#define uint unsigned int
#define cuint const unsigned int
#define ll long long
#define cll const long long
#define ull unsigned long long
#define cull const unsigned long long
using namespace std;
namespace FastIO
{
    const int BUF_SIZE=1<<20;
    char in_buf[BUF_SIZE],out_buf[BUF_SIZE];
    char* in_ptr=in_buf+BUF_SIZE;
    char* out_ptr=out_buf;
    char get_char()
    {
        if(in_ptr==in_buf+BUF_SIZE)
        {
            in_ptr=in_buf;
            fread(in_buf,1,BUF_SIZE,stdin);
        }
        return *in_ptr++;
    }
    void put_char(char c)
    {
        if(out_ptr==out_buf+BUF_SIZE)
        {
            fwrite(out_buf,1,BUF_SIZE,stdout);
            out_ptr=out_buf;
        }
        *out_ptr++=c;
    }
    struct Flusher
    {
        ~Flusher()
        {
            if(out_ptr!=out_buf)
            {
                fwrite(out_buf,1,out_ptr-out_buf,stdout);
            }
        }
    } flusher;
}
#define getchar FastIO::get_char
#define putchar FastIO::put_char
inline int read()
{
    int x=0;
    bool zf=1;
    char ch=getchar();
    while(ch<'0'||ch>'9')
    {
        if(ch=='-')
        {
            zf=0;
        }
        ch=getchar();
    }
    while(ch>='0'&&ch<='9')
    {
        x=(x<<1)+(x<<3)+(ch^48);
        ch=getchar();
    }
    return zf?x:-x;
}
void print(cint x)
{
    if(x==0)
    {
        putchar('0');
        return;
    }
    char buf[12];
    int len=0,y=x;
    if(y<0)
    {
        putchar('-');
        y=-y;
    }
    while(y)
    {
        buf[len++]=(y%10)+'0';
        y/=10;
    }
    while(len--)
    {
        putchar(buf[len]);
    }
}
inline void princh(cint x,const char ch)
{
    print(x);
    putchar(ch);
}
cint N=3e5,Q=3e5,B=600,M=(Q+B-1)/B;
int n,q,m;
int L[M+1],R[M+1],block[N+1];
int a[N+1];
int op[Q+1],qx[Q+1],qy[Q+1],ans[Q+1];
map<int,int>mp;
namespace STEP1{
    struct Block{
        static cint B=550,M=(N+B-1)/B;
        int m,L[M+1],R[M+1];
        int a[N+1],s[M+1],block[N+1];
        int S;
        void init()
        {
            m=(n+B-1)/B;
            for(int i=1;i<=m;++i)
            {
                L[i]=R[i-1]+1;
                R[i]=min(R[i-1]+B,n);
                for(int p=L[i];p<=R[i];++p)
                {
                    block[p]=i;
                }
            }
        }
        void clear()
        {
            for(int i=1;i<=n;++i)a[i]=0;
            for(int i=1;i<=m;++i)s[i]=0;
            S=0;
        }
        void add(cint p,cint x)
        {
            if(!p)return;
            a[p]+=x;
            s[block[p]]+=x;
            S+=x;
        }
        int ask(cint l,cint r)
        {
            cint bl=block[l],br=block[r];
            if(bl==br)
            {
                int ans=0;
                if(r-l>(R[br]-L[bl]>>1))
                {
                    ans=s[bl];
                    for(int i=L[bl];i<l;++i)ans-=a[i];
                    for(int i=R[br];i>r;--i)ans-=a[i];
                    return ans;
                }
                for(int i=l;i<=r;++i)ans+=a[i];
                return ans;
            }
            int ans=0;
            if(l>(R[bl]+L[bl]>>1))
            {
                for(int i=l;i<=R[bl];++i)ans+=a[i];
            }
            else
            {
                ans+=s[bl];
                for(int i=L[bl];i<l;++i)ans-=a[i];
            }
            if(r<(R[br]+L[br]>>1))
            {
                for(int i=r;i>=L[br];--i)ans+=a[i];
            }
            else
            {
                ans+=s[br];
                for(int i=R[br];i>r;--i)ans-=a[i];
            }
            if(br-bl<=(m>>1))
            {
                for(int i=bl+1;i<br;++i)ans+=s[i];
            }
            else
            {
                ans+=S;
                for(int i=1;i<=bl;++i)ans-=s[i];
                for(int i=m;i>=br;--i)ans-=s[i];
            }
            return ans;
        }
    }A;
    bool key[N+Q+1];
    bool flag[N+Q+1];
    int lst[N+Q+1];
    int qry[B+1];
    int tot;
    int a[N+1];
    void solve(cint l,cint r)
    {
        for(int i=1;i<=n+q;++i)key[i]=lst[i]=0;
        tot=0;
        for(int i=l;i<=r;++i)
        {
            switch(op[i])
            {
                case 1:key[qx[i]]=1;flag[qx[i]]^=1;break;
                case 2:qry[++tot]=i;break;
                case 3:key[qy[i]]=key[a[qx[i]]]=1;a[qx[i]]=qy[i];break;
            }
        }
        A.clear();
        sort(qry+1,qry+tot+1,[&](cint p,cint q){return qy[p]<qy[q];});
        int p=0;
        for(int qid=1;qid<=tot;++qid)
        {
            cint i=qry[qid];
            while(p<qy[i])
            {
                ++p;
                if(!key[a[p]]&&flag[a[p]])
                {
                    A.add(lst[a[p]],-1);
                    A.add(p,1);
                    lst[a[p]]=p;
                }
            }
            ans[i]=A.ask(qx[i],qy[i]);
        }
    }
    void main()
    {
        A.init();
        for(int i=1;i<=n+q;++i)flag[i]=1;
        for(int i=1;i<=n;++i)a[i]=::a[i];
        for(int i=1;i<=m;++i)solve(L[i],R[i]);
    }
}
namespace STEP2{
    struct Block{
        static cint B=600,M=(N+B-1)/B;
        int m,L[M+1],R[M+1],block[N+1];
        int s[N+1],S[M+1];
        void init()
        {
            m=(n+B-1)/B;
            block[0]=1;
            for(int i=1;i<=m;++i)
            {
                L[i]=R[i-1]+1;
                R[i]=min(R[i-1]+B,n);
                for(int p=L[i];p<=R[i];++p)block[p]=i;
            }
        }
        void add(cint p,cint x)
        {
            for(int i=p;i<=R[block[p]];++i)s[i]+=x;
            for(int i=block[p];i<=m;++i)S[i]+=x;
        }
        inline int ask(cint p)
        {
            return S[block[p]-1]+s[p];
        }
        inline int ask(cint l,cint r)
        {
            return (ask(r)!=ask(l-1));
        }
    }A;
    bool flag;
    vector<int>qry[N+Q+1],iidx[N+Q+1],eidx[N+Q+1];
    struct info{
        int tm,p,x;
    };
    vector<info>mdf[N+Q+1];
    vector<int>keyq[M+1];
    bool vis[N+Q+1];
    int a[N+1];
    void solve(cint x)
    {
        if(qry[x].empty())return;
        flag=1;
        for(int i:iidx[x])A.add(i,1);
        int p=0;
        cint siz=mdf[x].size();
        for(int b:qry[x])
        {
            for(int i:keyq[b])
            {
                while(p<siz&&mdf[x][p].tm<i)
                {
                    if(!mdf[x][p].p)flag^=1;
                    else A.add(mdf[x][p].p,mdf[x][p].x);
                    ++p;
                }
                if(flag)ans[i]+=A.ask(qx[i],qy[i]);
            }
        }
        while(p<siz)
        {
            if(mdf[x][p].p)A.add(mdf[x][p].p,mdf[x][p].x);
            ++p;
        }
        for(int i:eidx[x])A.add(i,-1);
    }
    void main()
    {
        A.init();
        for(int i=1;i<=n;++i)a[i]=::a[i],iidx[a[i]].push_back(i);
        for(int i=1;i<=m;++i)
        {
            for(int p=L[i];p<=R[i];++p)
            {
                if(op[p]==1&&!vis[qx[p]])
                {
                    vis[qx[p]]=1;
                    qry[qx[p]].push_back(i);
                }
                if(op[p]==2)
                {
                    keyq[i].push_back(p);
                }
                if(op[p]==3&&!vis[qy[p]])
                {
                    vis[qy[p]]=1;
                    qry[qy[p]].push_back(i);
                }
                if(op[p]==3&&!vis[a[qx[p]]])
                {
                    vis[a[qx[p]]]=1;
                    qry[a[qx[p]]].push_back(i);
                }
            }
            for(int p=L[i];p<=R[i];++p)
            {
                if(op[p]==1)
                {
                    vis[qx[p]]=0;
                    mdf[qx[p]].push_back({p,0,0});
                }
                if(op[p]==3)
                {
                    vis[qy[p]]=0;
                    vis[a[qx[p]]]=0;
                    mdf[qy[p]].push_back({p,qx[p],1});
                    mdf[a[qx[p]]].push_back({p,qx[p],-1});
                    a[qx[p]]=qy[p];
                }
            }
        }
        for(int i=1;i<=n;++i)eidx[a[i]].push_back(i);
        for(int i=1;i<=n+q;++i)solve(i);
    }
}
int main()
{
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    n=read();
    q=read();
    for(int i=1;i<=n;++i)
    {
        a[i]=read();
        if(!mp[a[i]])mp[a[i]]=i;
        a[i]=mp[a[i]];
    }
    for(int i=1;i<=q;++i)
    {
        op[i]=read();
        if(op[i]==1)
        {
            qx[i]=read();
            if(!mp[qx[i]])mp[qx[i]]=i+n;
            qx[i]=mp[qx[i]];
        }
        else
        {
            qx[i]=read();
            qy[i]=read();
            if(op[i]==3)
            {
                if(!mp[qy[i]])mp[qy[i]]=i+n;
                qy[i]=mp[qy[i]];
            }
        }
    }
    m=(q+B-1)/B;
    for(int i=1;i<=m;++i)
    {
        L[i]=R[i-1]+1;
        R[i]=min(R[i-1]+B,q);
        for(int p=L[i];p<=R[i];++p)
        {
            block[p]=i;
        }
    }
    STEP1::main();
    STEP2::main();
    for(int i=1;i<=q;++i)if(op[i]==2)princh(ans[i],'\n');
    return 0;
}
```
