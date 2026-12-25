简单分讨题。

容易发现只有左右移动换行时会影响答案。

我们推测答案只会由几种情况得到，即由起点直接得到，由起点先移动到某行开头再走到终点得到，由起点先走到某行末尾再走到终点得到。

我们发现，从起点移动到行首与行末的最优方案最多只会使用两次左右移动换行。

则我们可以先求出不使用左右移动换行移动到任意一行行首与行末的答案。

然后从上到下，由移动到上一行末尾的答案加一和移动到上一行开头的答案加一来尝试更新移动到下一行开头的答案。再从下到上按相似的方法更新。

最后就能得到由起点到每行开头结尾的最短路。

不使用左右换行的答案是好求的，只要判以下上下移动过程中关于长度小于当前位置的行的移动即可。

用st表维护的话，复杂度是 $\Theta(n\log n)$ 的。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
int l[N],n,sx,sy,ex,ey,T,L[N],R[N];
int st[N][20];
int ask(int l,int r)
{
    if(l>r) swap(l,r);
    int len=__lg(r-l+1);
    return min(st[l][len],st[r-(1<<len)+1][len]);
}
int getdis(int x,int y,int X,int Y)
{
    int ans=abs(x-X);
    int ny=min(ask(x,X),y);
    return ans+abs(ny-Y);
}
void solve()
{
    cin>>n;
    cin>>sx>>sy>>ex>>ey;
    for(int i=1;i<=n;i++) cin>>l[i],l[i]++,st[i][0]=l[i];
    for(int j=1;j<20;j++)
    for(int i=1;i+(1<<j)-1<=n;i++)
        st[i][j]=min(st[i][j-1],st[i+(1<<(j-1))][j-1]);
    int nx=sx,ny=sy;
    while(nx<=n)
    {
        ny=min(ny,l[nx]);
        L[nx]=nx-sx+ny-1;
        R[nx]=nx-sx+l[nx]-ny;
        nx++;
    }
    nx=sx; ny=sy;
    while(nx>=1)
    {
        ny=min(ny,l[nx]);
        L[nx]=sx-nx+ny-1;
        R[nx]=sx-nx+l[nx]-ny;
        nx--;
    }
    for(int i=1;i<n;i++)
    {
        L[i+1]=min(L[i+1],R[i]+1);
        L[i+1]=min(L[i+1],L[i]+1);
    }
    for(int i=n;i>1;i--)
    {
        R[i-1]=min(R[i-1],L[i]+1);
        L[i-1]=min(L[i-1],L[i]+1);
    }
    for(int i=1;i<n;i++)
        L[i+1]=min(L[i+1],R[i]+1);
    for(int i=n;i>1;i--)
        R[i-1]=min(R[i-1],L[i]+1);
    int nans=getdis(sx,sy,ex,ey);
    for(int i=1;i<=n;i++)
        nans=min({nans,getdis(i,1,ex,ey)+L[i],getdis(i,l[i],ex,ey)+R[i]});
    cout<<nans<<'\n';
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    solve();
}
```
