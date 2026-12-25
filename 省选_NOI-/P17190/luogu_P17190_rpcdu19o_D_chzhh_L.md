这里提供一个思路不同，本质一样的做法。

考虑先将曼哈顿距离转成切比雪夫距离，那么原来 $\Delta x+\Delta y\le D$ 就变成了 $\max(\Delta x,\Delta y)\le D$，很明显变得更好处理了。并且由于两个同色点之间的方向是由我们来决定的，而根据题目的意思一个三元环内至少有两个同色点，所以我们考虑枚举两个同色点再考虑最后一个异色点。

现在对于每一个点，我们都把它看做成一个矩形，并且我们将在矩形内的异色点数量看作矩形的大小。我们会发现对于两个同色矩形，同时在或者不在这两个矩形之间的异色点都是不合法的，唯一会产生贡献的就是只在其中一个矩形的异色点，并且这一对同色点的方向产生的贡献也只和两个矩阵分别的大小有关，具体的，就是记 $a,b$ 分别为这两个同色矩形的大小，且 $a \ge b$，而 $c$ 为同时在这两个同色矩形的异色点数量，则最大就会加上 $a-c$，最小就会加上 $b-c$。

这个时候我们来考虑一下，该怎么求出来这两个答案，设最大答案为 $x$，最小答案为 $y$，我们实际上只需要知道 $x-y$ 和 $x+y$ 就知道 $x,y$，而 $x-y$ 在这题里面恰好是比较好算的，我们可以在对于枚举的两个同色矩形的时候，直接用大矩形减去小矩形就行，根据前文的定义，$(a-c)-(b-c)=a-b$ 可得。 

那现在我们考虑 $x+y$ 怎么求。考虑计算每一个异色点对这个数的贡献，也就是这个异色点会在多少个同色点对里面产贡献，我们可以发现这个异色点产生贡献，当且仅当两个同色点一个在这个异色点的矩形里，一个不在，也就是 $a(n-a)$，这里的 $a$ 是这个异色矩形的大小。

那么，现在我们就可以用扫描线求出来所有的矩形大小。然后用以上的式子推出来 $x-y$ 和 $x+y$ 就行了，时间复杂度 $O(n \log n)$。

代码部分：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e5+10,inf=1ll<<60;
int n,D,totx,toty,A0,B0,A1,B1;
int numX[N],numY[N],sum[N];
struct dot{
    int x,y,col;
}a[N];
struct lsh{
    int x,y;
}X[N],Y[N];
struct ele{
    int num,l,r,col,fu;
};
struct ch{
    int x,col;
};
vector<ele>Q[N];
vector<ch>C[N];
vector<int>sum0,sum1;
bool cmp(lsh x,lsh y) {return x.x<y.x;}
bool check(int x,int y,int num) {return num?x<=y:x<y;}
void init()
{
    for(int i=0;i<=totx+1;i++) Q[i].clear(),C[i].clear();
    for(int i=1;i<=n;i++) sum[i]=0;
    sum0.clear(),sum1.clear();
    totx=toty=A0=B0=A1=B1=0;
}
//0:[ 1:]
int getX(int x,int num)
{
    int l=1,r=totx;
    while(l<=r)
    {
        int mid=(l+r)>>1;
        if(check(numX[mid],x,num)) l=mid+1;
          else r=mid-1;
    }
    if(num) return r;
    return l;
}
int getY(int x,int num)
{
    int l=1,r=toty;
    while(l<=r)
    {
        int mid=(l+r)>>1;
        if(check(numY[mid],x,num)) l=mid+1;
          else r=mid-1;
    }
    if(num) return r;
    return l;
}
struct tree{
    int tr[N],lim;
    void init() {memset(tr,0,sizeof(tr)),lim=0;}
    int lowbit(int x) {return x&(-x);}
    void update(int x) {for(;x<=lim;x+=lowbit(x)) tr[x]++;}
    int SUM(int x) {int sum=0;for(;x;x-=lowbit(x)) sum+=tr[x];return sum;}
}tr[2];
signed main()
{
    while(scanf("%lld%lld",&n,&D)!=EOF)
    {
        X[0].x=-inf,Y[0].x=-inf;
        for(int i=1;i<=n;i++)
        {
            scanf("%lld%lld",&a[i].x,&a[i].y),a[i].col=0;
            int u=a[i].x+a[i].y,v=a[i].x-a[i].y;
            a[i].x=u,a[i].y=v;
            X[i]=(lsh){a[i].x,i},Y[i]=(lsh){a[i].y,i};
        }
        for(int i=1;i<=n;i++)
        {
            int I=n+i;
            scanf("%lld%lld",&a[I].x,&a[I].y),a[I].col=1;
            int u=a[I].x+a[I].y,v=a[I].x-a[I].y;
            a[I].x=u,a[I].y=v;
            X[I]=(lsh){a[I].x,I},Y[I]=(lsh){a[I].y,I};
        }
        n<<=1;
        sort(X+1,X+1+n,cmp),sort(Y+1,Y+1+n,cmp);
        for(int i=1;i<=n;i++)
        {
            totx+=(X[i].x!=X[i-1].x);
            a[X[i].y].x=totx,numX[totx]=X[i].x;
            toty+=(Y[i].x!=Y[i-1].x);
            a[Y[i].y].y=toty,numY[toty]=Y[i].x;
        }
        for(int i=1;i<=n;i++)
        {
            int lx=getX(numX[a[i].x]-D,0),rx=getX(numX[a[i].x]+D,1);
            int ly=getY(numY[a[i].y]-D,0),ry=getY(numY[a[i].y]+D,1);
            Q[lx-1].push_back((ele){i,ly,ry,a[i].col^1,-1});
            Q[rx].push_back((ele){i,ly,ry,a[i].col^1,1});
            C[a[i].x].push_back((ch){a[i].y,a[i].col});
        }
        tr[0].init(),tr[1].init();
        tr[0].lim=tr[1].lim=toty;
        for(int i=1;i<=totx;i++)
        {
            for(ch j:C[i]) tr[j.col].update(j.x);
            for(ele j:Q[i]) sum[j.num]+=j.fu*(tr[j.col].SUM(j.r)-tr[j.col].SUM(j.l-1));
        }
        for(int i=1;i<=n;i++)
        if(a[i].col) sum1.push_back(sum[i]),B0+=(n/2-sum[i])*sum[i];
            else sum0.push_back(sum[i]),B1+=(n/2-sum[i])*sum[i];
        sort(sum0.begin(),sum0.end()),sort(sum1.begin(),sum1.end());
        for(int i=0;i<n/2;i++) A0+=sum0[i]*i-sum0[i]*(n/2-i-1);
        for(int i=0;i<n/2;i++) A1+=sum1[i]*i-sum1[i]*(n/2-i-1);
        printf("%lld %lld\n",(B0-A0)/2+(B1-A1)/2,(B0+A0)/2+(B1+A1)/2);
        init();
    }
    return 0;
}
```
