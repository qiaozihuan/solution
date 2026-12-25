### 题意
给你一块大小为 $n\times m$ 的田，每个格子能赚 $a_{i,j}$ 块钱，你框了 $q$ 块地，每块从 $(sx,sy)$ 到 $(tx,ty)$，要 $cnt$ 块钱。

有 $T$ 天，每天发生 $p$ 个事件，每个事件为格子 $(x,y)$ 上赚的钱减少 $z$，问你每块地最多到第几天还能让你盈利。

~~输入也太多了吧qwq。~~
### 思路
~~显然~~ 这是整体二分的板子。

因为 $z>0$，所以单调性是有的，很容易想到整体二分。

我们先把一大堆数据输入并存起来，搞个二维的树状数组。

然后愉快地二分，每次修改 $l$ 至 $mid$，询问右边，抹去修改，再询问左边。

最后记得二分下标别搞错，我是二分询问第 $1$ 至第 $T+1$ 天有没有盈利，答案下标应减一。
### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
#define pb push_back
#define gc getchar
#define is isdigit
#define dou(___) cout<<fixed<<setprecision(___)
using namespace std;
inline int rd(){int f=1,p=0;char c=gc();while(!is(c)&&c!=45)c=gc();
if(c==45)f=-1,c=gc();while(is(c))p=p*10+(c^48),c=gc();return f*p;}
const int inf=1e18;

struct Node{
    int sx,sy,tx,ty,cnt,id;
}a[100005];
int n,m,q,T,t[1005][1005],ans[100005];
vector<tuple<int,int,int>> b[100005];
queue<Node> q1,q2;
inline void add(const int x,const int y,const int z)
{
    for(int i=x;i<=n;i+=i&-i)
        for(int j=y;j<=m;j+=j&-j)
            t[i][j]+=z;
}
inline int query(const int x,const int y,int s=0)
{
    for(int i=x;i;i-=i&-i)
        for(int j=y;j;j-=j&-j)
            s+=t[i][j];
    return s;
}
inline int get(const int sx,const int sy,const int tx,const int ty)
{return query(tx,ty)-query(sx-1,ty)-query(tx,sy-1)+query(sx-1,sy-1);}
//以上是二维树状数组
inline void f(const int l,const int r,const int ll,const int rr)
{
    if(ll==rr){for(int i=l;i<=r;i++)ans[a[i].id]=ll;return;}//l==r结束二分
    int mid=ll+rr>>1;
    for(int i=ll;i<=mid;i++)
        for(auto [x,y,z]:b[i])
            add(x,y,-z);//修改ll-mid
    for(int i=l;i<=r;i++)
        if(get(a[i].sx,a[i].sy,a[i].tx,a[i].ty)>=a[i].cnt)q2.push(a[i]);
        else q1.push(a[i]);
    int k=l,p=q1.size();
    while(!q1.empty())a[k]=q1.front(),q1.pop(),k++;
    while(!q2.empty())a[k]=q2.front(),q2.pop(),k++;
    f(l+p,r,mid+1,rr);//右边的询问
    for(int i=ll;i<=mid;i++)
        for(auto [x,y,z]:b[i])
            add(x,y,z);//抹去修改
    f(l,l+p-1,ll,mid);//再询问左边
}

signed main(){
    ios_base::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    n=rd(),m=rd();
    for(int i=1;i<=n;i++)
        for(int j=1;j<=m;j++)
            add(i,j,rd());
    q=rd();
    for(int i=1;i<=q;i++)
        a[i]={rd(),rd(),rd(),rd(),rd(),i};
    T=rd();
    for(int i=1;i<=T;i++)
    {
        int ll=rd();
        while(ll--)b[i].pb({rd(),rd(),rd()});
    }
    f(1,q,1,T+1);
    for(int i=1;i<=q;i++)
        cout<<(ans[i]>T?-1:ans[i]-1)<<" ";//输出答案
    return 0;
}
```
