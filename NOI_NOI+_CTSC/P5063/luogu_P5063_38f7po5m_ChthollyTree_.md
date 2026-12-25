本人第一篇 Ynoi 的题解。

首先这道题是 Ynoi 少见的不卡常的题目之一，这篇题解下面讲解的 $\mathcal O(n \sqrt n \log^2 n)$ 的算法就可以毫无压力地通过。

你考虑直接把线段树上所有相同长度的区间全都放到一个序列里，二分出给那些区间权值加上 $a$，用分块维护，具体做法与 [教主的魔法](https://www.luogu.com.cn/problem/P2801) 相同，没做过的可以先去做一下那道题。

这样做看似是错的，因为你可能会认为不同的区间长度个数是玄学的，但实际上不同区间个数是 $\mathcal O(\log n)$ 的。仔细想一下就会发现对于线段树第 $k$ 层的节点（根视为第 $0$ 层)，区间长度只会是 $\lfloor \frac{n}{2^k}\rfloor$ 或者 $\lceil \frac{n}{2^k} \rceil$ 中的一个，也有可能只有一种，因此不同区间长度的总个数不会超过 $2 \log n$ 个

所以上面的做法其实是 $\mathcal O(n \sqrt{n} \log^2 n)$，可以通过。

```cpp
#include <unordered_map>
#include <algorithm>
#include <iostream>
#include <utility>
#include <cstring>
#include <vector>
#include <bitset>
#include <string>
#include <stack>
#include <queue>
#include <cmath>
#include <map>
#include <set>

#define uint unsigned long long
#define c1(x) __builtin_popcount(x)
#define lowbit(x) x&-x
#define int long long
#define i128 __int128
#define db double

using namespace std;

typedef pair<int,int> pii;
typedef pair<db,db> pdd;

template<class T> 
void read(T &a,bool f=0,char ch=getchar()) 
{
    for(a=0;ch<'0'||ch>'9';ch=getchar()) ch=='-' ?f=1:0;
    for (;ch>='0'&&ch<='9';ch=getchar()) a=(a<<3)+(a<<1)+(ch-'0');
    a=f?-a:a;
}

template<class T,class... Y>
void read(T &t,Y &... a) 
{ 
    read(t);read(a...); 
}

const int N=1e5+10;
int n,m,tot;
map<int,int> mp;
struct fenkuai
{
    int n,LEN,tag[400],L[400],R[400],lm[400],rm[400],B,len;
    struct node
    {
        int l,r,val;
        bool operator <(const node &x)
        {
            return val<x.val;
        }
    }b[N];
    void init()
    {
        B=sqrt(n);
        len=n/B;
        for(int i=1;i<=len;i++) L[i]=R[i-1]+1,R[i]=i*B;
        if(R[len]!=n)
        {
            len++;
            L[len]=R[len-1]+1;
            R[len]=n;
        }
        for(int i=1;i<=len;i++) lm[i]=b[L[i]].l,rm[i]=b[R[i]].r;
    }
    void rebuild(int id)
    {
        sort(b+L[id],b+R[id]+1);
    }
    void add(int l,int r,int c)
    {
        int ll=1,rr=len;
        while(ll<=rr)
        {
            int mid=ll+rr>>1;
            if(rm[mid]<l) ll=mid+1;
            else rr=mid-1;
        }
        if(lm[ll]<=l&&rm[ll]>=r)
        {
            for(int i=L[ll];i<=R[ll];i++)
                if(b[i].l<=r&&b[i].r>=l)
                    b[i].val+=(min(r,b[i].r)-max(l,b[i].l)+1)*c;
            rebuild(ll);
        }
        else
        {
            for(int i=L[ll];i<=R[ll];i++)
                if(b[i].l<=r&&b[i].r>=l)
                    b[i].val+=(min(r,b[i].r)-max(l,b[i].l)+1)*c;
            rebuild(ll);
            int p=ll+1;
            while(rm[p]<=r&&p<=len)
            {
                tag[p]+=c;
                p++;
            }
            if(p==len+1) return;
            for(int i=L[p];i<=R[p];i++)
                if(b[i].l<=r&&b[i].r>=l)
                    b[i].val+=(min(r,b[i].r)-max(l,b[i].l)+1)*c;
            rebuild(p);
        }
    }
    int query(int l,int r,int c)
    {
        int ll=1,rr=len;
        while(ll<=rr)
        {
            int mid=ll+rr>>1;
            if(rm[mid]<l) ll=mid+1;
            else rr=mid-1;
        }
        if(lm[ll]<=l&&rm[ll]>=r)
        {
            int ans=0;
            for(int i=L[ll];i<=R[ll];i++)
                if(l<=b[i].l&&b[i].r<=r&&b[i].val+tag[ll]*LEN<=c)
                    ans++;
            return ans;
        }
        else
        {
            int ans=0;
            for(int i=L[ll];i<=R[ll];i++)
                if(l<=b[i].l&&b[i].r<=r&&b[i].val+tag[ll]*LEN<=c)
                    ans++;
            int p=ll+1;
            while(rm[p]<=r&&p<=len)
            {
                if(b[L[p]].val+tag[p]*LEN>c) ans+=0;
                else if(b[R[p]].val+tag[p]*LEN<c) ans+=(R[p]-L[p]+1);
                else
                {
                    int left=L[p],right=R[p],res=-1;
                    while(left<=right)
                    {
                        int mid=left+right>>1;
                        if(b[mid].val+tag[p]*LEN<=c)
                        {
                            res=mid;
                            left=mid+1;
                        }
                        else right=mid-1;
                    }
                    ans+=res-L[p]+1;
                }
                p++;
            }
            if(p==len+1) return ans;
            for(int i=L[p];i<=R[p];i++)
                if(l<=b[i].l&&b[i].r<=r&&b[i].val+tag[p]*LEN<=c)
                    ans++;
            return ans;
        }
    }
}S[50];

void build(int l,int r)
{
    int len=r-l+1;
    if(mp[len]) S[mp[len]].n++;
    else S[mp[len]=++tot].n=1;
    S[mp[len]].LEN=len;
    S[mp[len]].b[S[mp[len]].n]={l,r,0};
    if(l==r) return;
    int mid=l+r>>1;
    build(l,mid);
    build(mid+1,r);
}

void modify(int l,int r,int a)
{
    for(int i=1;i<=tot;i++) S[i].add(l,r,a);
}

int query(int l,int r,int a)
{
    int res=0;
    for(int i=1;i<=tot;i++) res+=S[i].query(l,r,a);
    return res;
}

signed main()
{
    read(n,m);
    build(1,n);
    for(int i=1;i<=tot;i++) S[i].init();
    while(m--)
    {
        int opt,l,r,a;
        cin>>opt>>l>>r>>a;
        if(opt==1) modify(l,r,a);
        else printf("%lld\n",query(l,r,a));
    }
    return 0;
}
```
