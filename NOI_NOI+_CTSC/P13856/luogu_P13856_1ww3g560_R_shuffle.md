不难发现，$n$ 非常小，所以可以考虑尽可能暴力的做法。

由于这里是有向无环图，所以环的特殊处理可以不用考虑。不妨先考虑最朴素的转移。

首先肯定能想到从 $s$ 开始按照拓扑序转移，设 $f_i$ 表示到节点 $i$ 的路径上字典序最小的字符串，但是显然这种设计是有问题的。由于字典序可以在长度不相等的两个串之间定义，所以可能会出现一个串与 $f_i$ 前面完全一样，但是后面比 $f_i$ 多出一部分，设这个串为 $s$。此时如果继续往后拼接，那么 $f_i$ 后面拼的串就不一定比 $s$ 后面拼这个串小。比如 $f_i$ 为 "aba"，$s$ 为 "abaaa"，后面拼的串为 "ccc"，那么在 $f_i$ 后面拼这个串显然没有在 $s$ 后面拼这个串优。

这个问题有一个经典的解决方法，就是把每次往后加一个字符串改成每次往前加一个字符串，即把 dp 顺序倒过来。由于这个串是字典序最小的，所以不管前面是什么串，这个串都是后面接的串中最小的。这样就解决了阶段最优并非全局最优的问题。

还有一个问题就是字符串的长度。显然可以把字符串改成若干个区间表示。那么比大小就可以考虑用后缀数组做到线性。但是本题范围比较宽松，所以实际上可以二分哈希做到同样的事情，会多一个小 $\log$。

所以整体思路就很明确了。按照拓扑序的逆序转移，每次转移都是找最小的字符串，转移的时候记一下前驱来输出答案。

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
const int N=2005,bse=37;
int n,m,d,s;
int pw[1000005],hsh[1000005],ord[N],in[N];
char str[1000005];
bitset<N>arr[N];
struct node
{
    int to,l,r;
    node(int v,int L,int R)
    {
        to=v;
        l=L;
        r=R;
    }
};
vector<node>gra[N];
vector<int>tp[N];
void topo()
{
    queue<int>q;
    for(int i=1;i<=n;i++) arr[i][i]=1,in[i]=gra[i].size();
    for(int i=1;i<=n;i++) if(!in[i]) q.push(i);
    int tot=0;
    while(!q.empty())
    {
        int dq=q.front();
        q.pop();
        ord[dq]=++tot;
        for(auto v:tp[dq])
        {
            in[v]--;
            arr[v]|=arr[dq];
            if(!in[v]) q.push(v);
        }
    }
}
int get_hsh(int l,int r)
{
    return hsh[r]-hsh[l-1]*pw[r-l+1];
}
bool vis[N];
vector<node>vec[N];
bool operator <(vector<node>x,vector<node>y)
{
    reverse(x.begin(),x.end());
    reverse(y.begin(),y.end());
    int px=0,py=0;
    while(px<x.size()&&py<y.size())
    {
        int len=min(x[px].r-x[px].l+1,y[py].r-y[py].l+1);
        if(len==0||get_hsh(x[px].l,x[px].l+len-1)==get_hsh(y[py].l,y[py].l+len-1))
        {
            x[px].l+=len;
            y[py].l+=len;
            if(x[px].l>x[px].r) px++;
            if(y[py].l>y[py].r) py++;
        }
        else
        {
            int l=0,r=len-1,ans=-1;
            while(l<=r)
            {
                int mid=(l+r)>>1;
                if(get_hsh(x[px].l,x[px].l+mid)==get_hsh(y[py].l,y[py].l+mid)) l=mid+1,ans=mid;
                else r=mid-1;
            }
            if(str[x[px].l+ans+1]>str[y[py].l+ans+1]) return 0;
            return 1;
        }
    }
    if(py==y.size()) return 0;
    return 1;
}
signed main(){
#if __MY_TEST__
    freopen(".in","r",stdin);
    freopen(".out","w",stdout);
#endif
    n=read(),m=read(),d=read(),s=read();
    for(int i=1;i<=d;i++)
    {
        char ch=getchar();
        while(!isalpha(ch)) ch=getchar();
        str[i]=ch;
    }
    pw[0]=1;
    for(int i=1;i<=d;i++) pw[i]=pw[i-1]*bse;
    for(int i=1;i<=d;i++) hsh[i]=hsh[i-1]*bse+str[i]-'a'+1;
    for(int i=1;i<=m;i++)
    {
        int u=read(),v=read(),l=read(),r=l+read()-1;
        gra[v].emplace_back(u,l,r);
        tp[u].push_back(v);
    }
    topo();
    for(int i=1;i<=n;i++)
    {
        vector<int>sx;
        for(int j=1;j<=n;j++) if(arr[i][j]) sx.push_back(j);
        sort(sx.begin(),sx.end(),[&](int x,int y){return ord[x]>ord[y];});
        if(!arr[i][s])
        {
            cout<<0<<'\n';
            continue;
        }
        for(auto x:sx) vis[x]=0,vec[x].clear();
        vis[i]=1;
        for(auto u:sx)
        {
            if(!vis[u]) continue;
            for(auto x:gra[u])
            {
                int v=x.to;
                vector<node>tmp=vec[u];
                tmp.push_back(x);
                if(!vis[v]||tmp<vec[v])
                {
                    vec[v]=tmp;
                    vis[v]=1;
                }
            }
        }
        reverse(vec[s].begin(),vec[s].end());
        cout<<vec[s].size()+1<<' ';
        for(auto x:vec[s]) cout<<x.to<<' ';
        cout<<i<<'\n';
    }
}

```
