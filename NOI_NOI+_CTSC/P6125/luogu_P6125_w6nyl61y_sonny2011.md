首先是多串匹配，先把这 $n$ 个串扔到 AC 自动机里。

然后在 AC 自动机上的 dp 是显然的，令 $dp_{i,x}$ 表示在 $i$ 步之后停在点 $x$ 的概率，转移为
$$
dp_{i - 1 , x} \to dp_{i , y} w(i,j)
$$
其中 $w(i,j)$ 为从点 $i$ 转移到点 $j$ 的概率，如果点 $i$ 是一个终止点，那么 $w(i,x) = 0$，然后如果 $i$ 和 $j$ 没有连边，那么 $w(i,j) = 0$，否则 $w(i,j)$ 等于 $i$ 和 $j$ 之间的边所代表的字符出现的概率。  
但这个的步数是无限的，不能直接递推，那么我们写出所有点之间的概率的关系式，高斯消元即可。

关系式为
$$
f_x = [x = 0] + \sum_{y}{f_y w(x,y)}
$$
时间复杂度 $O(n^3 l^3)$。

## AC Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define uni unsigned int
#define ull unsigned long long
#define lll __int128
#define ld long double
#define pb push_back
#define mk make_pair
#define ppcnt __builtin_popcount
ll read()
{
    ll k=0,f=1;char c=getchar();
    while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
    while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
    return k*f;
}
string reads()
{
    string s;char c=getchar();
    while(c<'A'||c>'Z')c=getchar();
    while(c>='A'&&c<='Z')s+=c,c=getchar();
    return s;
}
int n,l,m,id[20];
ld p[20],a[110][110];
namespace AC_automaton
{
    struct Node
    {
        int son[26],fail;
        bool ed;
    }t[110];
    int cnt=0;
    int insert(string s)
    {
        int p=0;
        for(char c:s)
        {
            if(!t[p].son[c-'A'])t[p].son[c-'A']=++cnt;
            p=t[p].son[c-'A'];
        }
        t[p].ed=1;
        return p;
    }
    void build()
    {
        queue<int> q;
        for(int i=0;i<m;++i)if(t[0].son[i])q.push(t[0].son[i]);
        while(!q.empty())
        {
            int x=q.front();
            q.pop();
            for(int i=0;i<m;++i)
            {
                if(!t[x].son[i])t[x].son[i]=t[t[x].fail].son[i];
                else
                {
                    t[t[x].son[i]].fail=t[t[x].fail].son[i];
                    q.push(t[x].son[i]);
                }
            }
        }
    }
}using namespace AC_automaton;
namespace Gauss
{
    ld ans[110];
    void solve()
    {
        for(int i=0;i<=cnt;++i)
        {
            int p=i;
            for(int j=i+1;j<=cnt;++j)if(fabs(a[j][i])>fabs(a[p][i]))p=j;
            if(i!=p)swap(a[p],a[i]);
            ld d=a[i][i];
            for(int j=i;j<=cnt+1;++j)a[i][j]/=d;
            for(int j=i+1;j<=cnt;++j)
            {
                ld d=a[j][i];
                for(int k=i;k<=cnt+1;++k)a[j][k]-=a[i][k]*d;
            }
        }
        ans[cnt]=a[cnt][cnt+1];
        for(int i=cnt-1;i>=0;--i)
        {
            ans[i]=a[i][cnt+1];
            for(int j=i+1;j<=cnt;++j)ans[i]-=a[i][j]*ans[j];
        }
    }
}using namespace Gauss;
int main()
{
    std::ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    cout<<fixed<<setprecision(2);
    n=read(),l=read(),m=read();
    for(int i=0;i<m;++i)
    {
        int x=read(),y=read();
        p[i]=1.0*x/y;
    }
    for(int i=1;i<=n;++i)
    {
        string s=reads();
        id[i]=insert(s);
    }
    build();
    for(int i=0;i<=cnt;++i)for(int j=0;j<=cnt+1;++j)a[i][j]=0;
    a[0][cnt+1]+=1;
    for(int i=0;i<=cnt;++i)
    {
        a[i][i]+=1;
        if(t[i].ed)continue;
        for(int j=0;j<m;++j)
        {
            a[t[i].son[j]][i]-=p[j];
        }
    }
    solve();
    for(int i=1;i<=n;++i)cout<<ans[id[i]]<<"\n";
    return 0;
}
```
