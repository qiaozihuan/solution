考虑所有不可行的点到中间点的形式。

即 $(x_i-x)^2+(y_i-y)^2$，我们希望找到让这个式子最小的 $(x_i,y_i)$。

展开，有 $(x_i^2+y_i^2)-2x_ix-2y_iy+(x^2+y^2)$。考虑固定 $x$，枚举 $y$，即 $x$ 相同的可以一起处理。所以考虑所有的点，$(x_i^2+y_i^2+x^2-2x_ix)$ 都是固定的，$y^2$ 和我们枚举的有关，只有 $2y_iy$ 是交叉项。这时候一个点就相当于一条 $-2y_iy+(x_i^2+y_i^2+x^2-2x_ix)$ 的直线，我们需要求 $y$ 在某个取值的时候所有点的最小值。这个用李超线段树是好维护的。但是问题在于有 $O(n^2)$ 条直线，如果每次都插入，那么复杂度就是 $O(n^3\log n)$ 的。

考虑优化直线数量。显然可能成为答案的点只有 $O(n)$ 个，所以完全有可能把直线数量优化到 $O(n)$。把所有 $y_i$ 相同的点放到一起考虑，它们的斜率都是一样的，所以一定是平行的。那么想要 $x_i^2+y_i^2+x^2-2x_ix$ 最小，即 $y_i^2+(x_i-x)^2$ 最小，所以只需要保留 $|x_i-x|$ 最小的那个点即可。这个是可以二分或者用指针维护的，但是实际上无所谓因为这里不带 $\log$ 后面也是要带的。这样每种 $y_i$ 最多带来一个点，所以点数是 $O(n)$ 的。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
inline int read()
{
    int re=0,f=1;
    char ch=getchar();
    while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
    while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^48),ch=getchar();
    return re*f;
}
const int N=3005;
char str[N][N];
vector<int>vec[N];
int pos[N];
struct Line
{
    int k,b;
    int operator ()(int x)
    {
        return k*x+b;
    }
}L[N];
struct SGT
{

int t[N<<2];
void build(int num,int l,int r)
{
    t[num]=0;
    if(l==r) return ;
    int mid=(l+r)>>1;
    build(num*2,l,mid);
    build(num*2+1,mid+1,r);
}
void insert(int num,int l,int r,int k)
{
    if(!t[num])
    {
        t[num]=k;
        return ;
    }
    int mid=(l+r)>>1;
    if(L[t[num]](mid)>L[k](mid)) swap(t[num],k);
    if(l==r) return ;
    if(L[t[num]](l)>L[k](l)) insert(num*2,l,mid,k);
    if(L[t[num]](r)>L[k](r)) insert(num*2+1,mid+1,r,k);
}
int query(int num,int l,int r,int x)
{
    if(!t[num]) return 1e9;
    int re=L[t[num]](x);
    if(l==r) return re;
    int mid=(l+r)>>1;
    if(x<=mid) return min(re,query(num*2,l,mid,x));
    else return min(re,query(num*2+1,mid+1,r,x));
}

}t;
signed main(){
#if __MY_TEST__
    freopen(".in","r",stdin);
    freopen(".out","w",stdout);
#endif
    int n=read(),m=read();
    for(int i=0;i<=n;i++) vec[i].push_back(0);
    for(int i=0;i<n;i++) cin>>str[i];
    for(int i=0;i<=n;i++) for(int j=0;j<=m;j++)
    {
        if(i>0&&str[i-1][j]=='0'||str[i][j]=='0'||j>0&&str[i][j-1]=='0'||i>0&&j>0&&str[i-1][j-1]=='0')
            vec[i].push_back(j);
    }
    for(int i=0;i<=n;i++) vec[i].push_back(m);
    for(int i=0;i<=n;i++) pos[i]=1;
    int maxn=0,mx,my;
    for(int i=0;i<=m;i++)
    {
        t.build(1,0,n);
        int tot=0;
        for(int j=0;j<=n;j++)
        {
            while(vec[j][pos[j]]<i) pos[j]++;
            int u=vec[j][pos[j]-1],v=vec[j][pos[j]];
            if(abs(u-i)<=abs(v-i)) L[++tot]=(Line){-2*j,u*u+j*j+i*i-2*i*u};
            else L[++tot]=(Line){-2*j,v*v+j*j+i*i-2*i*v};
            t.insert(1,0,n,tot);
        }
        for(int j=0;j<=n;j++)
        {
            int re=j*j+t.query(1,0,n,j);
            re=min(re,min(j*j,(n-j)*(n-j)));
            if(re>maxn) maxn=re,mx=i,my=j;
            else if(re==maxn)
            {
                if(j<my) my=j,mx=i;
                else if(j==my&&i<mx) mx=i;
            }
        }
    }
    cout<<mx<<' '<<my<<' '<<maxn<<endl;
}

```
