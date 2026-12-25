[题目](https://www.luogu.com.cn/problem/P5558)

题目要求 $u-v$ 路径上最长单调不减的子序列的长度。

发现 $1\le V\le 5$。

$dp_{0/1,i,j}$ 表示值域在 $[i,j]$ 或 $[j,i]$ 内的最长长度、$0$ 表示单调不减，$1$ 表示单调不增（允许选空，即为 $0$）（求答案是需要反过来跳，所以还需要维护单调不增）。

设原本为 $f,g$，那 $f+g$ 为：

$$
dp_{0,i,j}=\max_{i\le z\le j}f_{0,i,z}+g_{0,z,j}
,i\le j\\
dp_{1,i,j}=\max_{j\le z\le i}f_{1,i,z}+g_{1,z,j}
,i\ge j\\
$$

还需要注意下合并的时候不能交换顺序。

这是 $O(V^3)$ 的。

然后既然可以合并，那么倍增一下即可。

最后时间复杂度 $O(V^3M\log N)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l);i<=(r);++i)
#define per(i,r,l) for(int i=(r);i>=(l);--i)
using namespace std;
const int N=3e4+5,M=3e5+5,L=18;
int n,m,u,v,le,fa[N][L],dep[N];
vector<pair<int,int>>ve[N];
struct Mat{
    int m1[5][5],m2[5][5];Mat (){memset(m1,0,sizeof m1),memset(m2,0,sizeof m2);}
    Mat operator + (const Mat &x)const{
        Mat res;
        rep(i,0,4)rep(j,0,4)res.m1[i][j]=max(m1[i][j],x.m1[i][j]),res.m2[i][j]=max(m2[i][j],x.m2[i][j]);
        rep(i,0,4)
            rep(j,0,4){
                if(i<=j)
                    rep(z,i,j)
                        res.m1[i][j]=max(res.m1[i][j],m1[i][z]+x.m1[z][j]);
                if(i>=j)
                    rep(z,j,i)
                        res.m2[i][j]=max(res.m2[i][j],m2[i][z]+x.m2[z][j]);
            }
        return res;
    }
}f[N][L];
void dfs(int u,int p){
    dep[u]=dep[p]+1;
    for(auto id:ve[u]){
        int v=id.first,le=id.second;
        if(v^p){
            fa[v][0]=u;
            rep(z,0,le)f[v][0].m1[z][le]=1;
            rep(z,le,4)f[v][0].m2[z][le]=1;
            dfs(v,u);
        }
    }
}
int lca(int u,int v){
    if(dep[u]<dep[v])swap(u,v);
    per(j,16,0)if(dep[fa[u][j]]>=dep[v])u=fa[u][j];
    if(u==v)return u;
    per(j,16,0)if(fa[u][j]^fa[v][j])u=fa[u][j],v=fa[v][j];
    return fa[u][0];
}
void solve(){
    cin>>n;
    rep(i,1,n-1)cin>>u>>v>>le,--le,ve[u].push_back({v,le}),ve[v].push_back({u,le});
    dfs(1,0);
    rep(j,1,16)
        rep(i,1,n)
            fa[i][j]=fa[fa[i][j-1]][j-1],f[i][j]=f[i][j-1]+f[fa[i][j-1]][j-1];
    cin>>m;
    while(m--){
        cin>>u>>v;
        if(u==v){cout<<"0\n";continue;}
        int l=lca(u,v),ans=0;
        Mat fu,fv;
        per(j,16,0)if(dep[fa[u][j]]>=dep[l])fu=fu+f[u][j],u=fa[u][j];
        per(j,16,0)if(dep[fa[v][j]]>=dep[l])fv=fv+f[v][j],v=fa[v][j];
        rep(i,0,4)
            rep(x,i,4)
                rep(y,x,4)
                    rep(j,y,4)
                        ans=max(ans,fu.m1[i][x]+fv.m2[j][y]);
        cout<<ans<<'\n';
    }
}
int main(){
    cin.tie(0)->sync_with_stdio(false);
    solve();
}
```
:::
