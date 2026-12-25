很不错的一题。

### M. 连通的正三角形

#### $\mathcal O(n\log n)$

尝试找出三角形需要满足的条件，可以得到相当于统计满足这些条件的三条路径 $(i,j,k)$：

1. 方向一致：$a_i=b_j=c_k$；
2. 三条路径之间需要两两相交：$i+j\ge n,j+k\ge n,k+i\ge n$；
3. 还需要注意不能出现三点共线的情况：$i+j+k\neq 2n$。

这样的三条路径一定可以围成一个合法的正三角形。如何统计？把 $a_i=b_j=c_k$ 的 $i,j,k$ 单独拿出来，容易分为两部分：用满足条件 1、2 的数量减去满足条件 1、3 的数量即可。满足条件 1、2 我们使用后缀容易统计。满足条件 1、3 我们直接 FFT 卷积计算即可。时间复杂度为 $\mathcal O(n\log n)$。

```cpp
#include<iostream>
#include<cstdio>
#include<cmath>
#include<vector>
using namespace std;
using ll=long long;
const int N=1e5+10;
const double PI=acos(-1);
template<class T>
inline void read(T &x)
{
    x=0;int f=0; 
    char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=1;ch=getchar();}
    while(ch>='0'&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
    if(f)x=~x+1;
}
template<class T,class ...T1>
inline void read(T &x,T1 &...x1)
{
    read(x),read(x1...);
}
struct Complex
{
    double x,y;
    const Complex operator+(const Complex &t)const
    {
        return {x+t.x,y+t.y};
    }
    const Complex operator-(const Complex &t)const
    {
        return {x-t.x,y-t.y};
    }
    const Complex operator*(const Complex &t)const
    {
        return {x*t.x-y*t.y,x*t.y+y*t.x};
    }
};
using poly=vector<Complex>;
int tot,bit,rev[N<<2];
inline void FFT(poly &a,int inv)
{
    for(int i=0;i<tot;i++)if(rev[i]<i)swap(a[rev[i]],a[i]);
    for(int mid=1;mid<tot;mid<<=1)
    {
        Complex w1={cos(PI/mid),sin(inv*PI/mid)};
        for(int i=0;i<tot;i+=mid*2)
        {
            Complex cur={1,0};
            for(int j=0;j<mid;j++,cur=cur*w1)
            {
                Complex x=a[i+j],y=cur*a[i+j+mid];
                a[i+j]=x+y,a[i+j+mid]=x-y;
            }
        }
    }
}
inline poly poly_mul(poly a,poly b)
{
    int n=a.size()-1,m=b.size()-1;
    bit=0;
    while((1<<bit)<n+m+1)bit++;
    tot=1<<bit;
    for(int i=0;i<tot;i++)rev[i]=(rev[i>>1]>>1)|((i&1)<<bit-1);
    a.resize(tot),b.resize(tot);
    FFT(a,1),FFT(b,1);
    poly ans(tot);
    for(int i=0;i<tot;i++)ans[i]=a[i]*b[i];
    FFT(ans,-1);
    for(int i=0;i<n+m+1;i++)ans[i].x=int(ans[i].x/tot+0.5);
    ans.resize(n+m+1);
    return ans;
}
int n;
int a[N],b[N],c[N];
int sa[N][2],sb[N][2],sc[N][2];
int sumb(int l,int r,int t)
{
    if(l>r)return 0;
    if(l==0)l++;
    return sb[r][t]-sb[l-1][t];
}
int sumc(int l,int r,int t)
{
    if(l>r)return 0;
    if(l==0)l++;
    return sc[r][t]-sc[l-1][t];
}
void solve()
{
    read(n);
    for(int i=1;i<=n;i++)scanf("%1d",&a[i]),sa[i][a[i]]=1,sa[i][a[i]^1]=0;
    for(int i=1;i<=n;i++)scanf("%1d",&b[i]),sb[i][b[i]]=1,sb[i][b[i]^1]=0;
    for(int i=1;i<=n;i++)scanf("%1d",&c[i]),sc[i][c[i]]=1,sc[i][c[i]^1]=0;
    for(int i=2;i<=n;i++)
        for(int t=0;t<2;t++)
            sa[i][t]+=sa[i-1][t],sb[i][t]+=sb[i-1][t],sc[i][t]+=sc[i-1][t];
    ll ans=0;
    //Part 1
    ll res[2]={};
    int lim=(n-1)/2;
    for(int i=1;i<=n;i++)
    {
        //j+k n-i
        if(n-i<=lim)
            for(int t=0;t<2;t++)
                res[t]+=sumb(n-i,lim,t)*sc[n-i][t]+sumc(n-i,lim,t)*sb[n-i][t]-sb[n-i][t]*sc[n-i][t];
        ans+=1ll*sumb(n-i,n,a[i])*sumc(n-i,n,a[i])-res[a[i]];
    }
    //Part 2
    poly pa[2],pb[2],pc[2];
    for(int t=0;t<2;t++)pa[t].resize(n+1),pb[t].resize(n+1);
    for(int i=1;i<=n;i++)pa[a[i]][i]={1,0},pb[b[i]][i]={1,0};
    for(int t=0;t<2;t++)pc[t]=poly_mul(pa[t],pb[t]);
    for(int i=1;i<=n;i++)ans-=pc[c[i]][2*n-i].x;
    printf("%lld\n",ans);
}
int main()
{
    int T;
    read(T);
    while(T--)solve();
    return  0;
}
```

#### $\mathcal O(n)$

注意到上面做法中我们是先考虑 $a_i=b_j=c_k$ 这一条件的。我们考虑先直接求出所有三角形的个数，再减去不合法的三角形（即方向存在不同的三角形）的个数。考虑对不合法的三角形计数，不合法的三角形中的三组方向关系中，必然存在恰好两组方向是不同的，即 $a_i\neq b_j,b_j\neq c_k,c_k=a_i$ 这样。于是我们考虑分别求出钦定一组方向不同的答案，即分别钦定 $a_i\neq b_j,b_j\neq c_k,c_k\neq a_i$ 的答案，然后将其全部加起来除二即可得到不合法的方案数，减去即可。单次通过前缀和简单维护一下是容易 $\mathcal O(n)$ 求出的。

具体说一下怎么做，以钦定 $a_i\neq b_j$ 为例，此时之所以要好做一点是因为我们不用管 $c_k$ 了。枚举当前 $a_i=0/1$，考虑所有 $b_j=1/0$ 的 $j$，并且要求 $i+j\ge n$。手玩一下发现可以填的数量为 $\min(i,j)$，于是根据 $i,j$ 的大小分将其为两部分：

1. $j>i$，此时贡献为 $i$，前缀和维护 $\sum 1$。
2. $j\le i$，此时贡献为 $j$，前缀和维护 $\sum j$。

最终时间复杂度也是 $\mathcal O(n)$ 的。

```cpp
#include<iostream>
#include<cstdio>
#include<cmath>
#include<vector>
using namespace std;
using ll=long long;
const int N=1e5+10;
template<class T>
inline void read(T &x)
{
    x=0;int f=0; 
    char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=1;ch=getchar();}
    while(ch>='0'&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
    if(f)x=~x+1;
}
template<class T,class ...T1>
inline void read(T &x,T1 &...x1)
{
    read(x),read(x1...);
}
int n;
int a[N],b[N],c[N];
ll s1[N][2],s2[N][2];
inline ll calc(int *a,int *b)
{
    for(int i=1;i<=n;i++)
        for(int t=0;t<2;t++)
        {
            s1[i][t]=s1[i-1][t]+(b[i]==t);
            s2[i][t]=s2[i-1][t]+(b[i]==t)*i;
        }
    ll res=0;
    for(int i=1;i<=n;i++)
    {
        int t=!a[i];
        res+=(s1[n][t]-s1[max(i+1,n-i)-1][t])*i;
        res+=s2[i][t]-s2[max(min(i+1,n-i)-1,0)][t];
    }
    return res;
}
void solve()
{
    read(n);
    for(int i=1;i<=n;i++)scanf("%1d",&a[i]);
    for(int i=1;i<=n;i++)scanf("%1d",&b[i]);
    for(int i=1;i<=n;i++)scanf("%1d",&c[i]);
    ll ans=0;
    for(int i=1;i<=n;i++)ans+=1ll*i*(i+1)>>1;
    for(int i=n-1;i>0;i-=2)ans+=1ll*i*(i+1)>>1;
    ans-=calc(a,b)+calc(b,c)+calc(c,a)>>1;
    printf("%lld\n",ans);
}
int main()
{
    int T;
    read(T);
    while(T--)solve();
    return  0;
}
```
