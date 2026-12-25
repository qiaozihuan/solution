题意：在地图上走，每一步可以向上或者向右走，有的步数指定了向上还是向右走，有一些藏宝地点藏有宝藏，求最后能够拿到的宝藏的最大总价值。

设步数 $d_i=a_i+b_i$，设状态 $dp_i$ 为最后停留在第 $i$ 个藏宝点的时候可以拿到的宝藏的最大价值。

首先我们可以按照步数来排序，然后从前往后考虑，假如没有强制要走步数的限制的话，也就是说 `????????` 的情况，那么就是求满足 $x_j\le x_i,y_j\le y_i$ 的状态中的最大的 $dp_j$ 来转移到 $dp_i$。然后我们考虑到强制要走的步数，从 $j$ 转移到 $i$ 的时候，强制横着走了 $d_j+1 \sim d_i$ 中的步数，就维护原来步数区间的 `R` 和 `U` 的数量。做个前缀和试试，要从 $j$ 到 $i$，则需要满足：

$a_i-a_j \ge sr_i-sr_j$，其中 $sr$ 是 `R` 的前缀数量。转化一下式子就是 $a_i-sr_i\ge a_j-sr_j$。这样子就消掉了这个强制的步数了，转化为上面那一道题目。

综上所述，我们推出转移方程：

$$
dp_i=\max (dp_j)+c_i (1\le j<i,a_i-sr_i\ge a_j-sr_j,b_i- su_i \ge b_j-su_j)
$$

这个模板一样的优化 dp，按 $a_i-sr_i$ 排序之后，用树状数组优化一下就行了。

这里有一个细节要注意：有的宝藏地点根本走不到，需要去掉这些地点，不然可能影响答案，比如样例 2 的情况。

满足两个条件就行了，根本不用什么 CDQ 三维偏序，这里根本没有第三维的限制，是我想多了，直接按 $a$ 这一维排序即可。

::::success[赛时代码，不是正常解法，看了没意义]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=6e5+50,d=300001;
int n,m,ans,u[N],r[N];
char c;
struct node{
    int a,b,c,val;
    int dp,id;
}a[N];
bool cmpr(node a,node b)
{
    return a.a-r[a.c]<b.a-r[b.c];
}
struct BIT{
    int t[N];
    int query(int x)
    {
        x+=d;
        int res=0;
        while(x)
        {
            res=max(res,t[x]);
            x-=x&(-x);
        }
        return res;
    }
    void update(int x,int y)
    {
        x+=d;
        while(x<N)
        {
            t[x]=max(t[x],y);
            x+=x&(-x);
        }
    }
    void clear(int x)
    {
        x+=d;
        while(x<N)
        {
            t[x]=0;
            x+=x&(-x);
        }
    }
}bit;
void solve(int l,int R)
{
    if(l>=R)return;
    int mid=(l+R)>>1;
    solve(l,mid);
    sort(a+l,a+mid+1,cmpr);
    sort(a+mid+1,a+R+1,cmpr);
    int j=l;
    for(int i=mid+1;i<=R;i++)
    {
        while(j<=mid&&a[j].a-r[a[j].c]<=a[i].a-r[a[i].c])
        {
            bit.update(a[j].b-u[a[j].c],a[j].dp);
            j++;
        }
        a[i].dp=max(a[i].dp,bit.query(a[i].b-u[a[i].c])+a[i].val);
    }
    for(int i=l;i<=mid;i++)
        bit.clear(a[i].b-u[a[i].c]);
    sort(a+mid+1,a+R+1,[](node a,node b){return a.id<b.id;});
    solve(mid+1,R);
}
signed main()
{
    cin.tie(0)->sync_with_stdio(0);
    cin>>m>>n;
    for(int i=1;i<=m;i++){
        cin>>c;
        r[i]=r[i-1];
        u[i]=u[i-1];
        if(c=='R')r[i]++;
        if(c=='U')u[i]++;
    }
    for(int i=1;i<=n;i++)
    {
        cin>>a[i].a>>a[i].b>>a[i].val;
        a[i].c=a[i].a+a[i].b;
        if(r[a[i].c]>a[i].a||u[a[i].c]>a[i].b){
            a[i].a=a[i].b=a[i].c=a[i].val=0;
            i--;n--;
            continue;
        }
        a[i].dp=a[i].val;
    }
    sort(a+1,a+1+n,[](node a,node b){return a.c<b.c;});
    for(int i=1;i<=n;i++)
        a[i].id=i;
    solve(1,n);
    for(int i=1;i<=n;i++)
        ans=max(ans,a[i].dp);
    cout<<ans<<endl;
    return 0;
}
```
::::
