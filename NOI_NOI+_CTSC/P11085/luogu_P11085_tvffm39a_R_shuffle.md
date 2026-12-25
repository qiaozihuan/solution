首先把所有被包含的桌子都去掉。

然后考虑给每个班的学生排序，调整法可以简单的证明只有可能身高相邻的两个学生做同一张桌子。

然后就比较简单了，把每个班的学生排序后，排名第 $i$ 的学生一定坐在 $\lfloor\frac{i+1}2\rfloor$ 这张桌子上，所以就可以按照桌子分类。把一张桌子放到这个位置所带来的不舒服程度可以前缀和优化一下求出来，时间是 $O(\log m)$ 的。

由于排序了，所以显然具有单调性，可以写一个整体二分优化转移。这样就是 $O(nm\log k\log m)$ 的。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
#define int long long
inline int read()
{
    int re=0,f=1;
    char ch=getchar();
    while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
    while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^48),ch=getchar();
    return re*f;
}
const int N=2e5+5;
int m,n,k;
struct Qujian
{
    int l,r;
}o[N];
vector<int>a[N],sum[N];
int cnt=0;
int calc(int u,int v)
{
    int re=0;;
    if(a[u].back()>o[v].r)
    {
        int pos=upper_bound(a[u].begin(),a[u].end(),o[v].r)-a[u].begin();
        re+=sum[u][m+m-1]-(pos?sum[u][pos-1]:0)-o[v].r*(m+m-pos);
    }
    if(a[u][0]<o[v].l)
    {
        int pos=lower_bound(a[u].begin(),a[u].end(),o[v].l)-a[u].begin();
        re+=o[v].l*pos-sum[u][pos-1];
    }
    return re;
}
int solve(const int &l,const int &r,const int &pl,const int &pr)
{
    if(l>r) return 0;
    if(l==r)
    {
        int minn=1e16;
        for(int i=pl;i<=pr;i++) minn=min(minn,calc(l,i));
        cnt+=pr-pl+1;
        return minn;
    }
    int mid=(l+r)>>1,minn=1e16,minp;
    for(int i=pl;i<=pr;i++)
    {
        int tmp=calc(mid,i);
        if(tmp<minn) minn=tmp,minp=i;
    }
    cnt+=pr-pl+1;
    int re=minn+solve(l,mid-1,pl,minp)+solve(mid+1,r,minp,pr);
    return re;
}
signed main(){
#if __MY_TEST__
    freopen("class.in","r",stdin);
    freopen("class.out","w",stdout);
#endif
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    m=read(),n=read(),k=read();
    for(int i=1;i<=k;i++) o[i].l=read(),o[i].r=read();
    for(int i=1;i<=m;i++)
    {
        vector<int>vec;
        for(int j=1;j<=n+n;j++) vec.push_back(read());
        sort(vec.begin(),vec.end());
        for(int j=0;j<n;j++) a[j].push_back(vec[2*j]),a[j].push_back(vec[2*j+1]);
    }
    for(int i=0;i<n;i++) sort(a[i].begin(),a[i].end());
    for(int i=0;i<n;i++)
    {
        sum[i].resize(a[i].size()+10,0);
        sum[i][0]=a[i][0];
        for(int j=1;j<m+m;j++) sum[i][j]=sum[i][j-1]+a[i][j];
    }
    // for(int i=0;i<n;i++) for(int j=0;j<m+m;j++) cerr<<sum[i][j]<<" \n"[j==m+m-1];
    sort(o+1,o+k+1,[&](Qujian x,Qujian y){return x.l!=y.l?x.l<y.l:x.r>y.r;});
    int tot=1;
    for(int i=2;i<=k;i++)
    {
        if(o[i].r>o[tot].r) o[++tot]=o[i];
    }
    k=tot;
    cout<<solve(0,n-1,1,k)<<endl;
    // cerr<<cnt<<endl;
}

```
