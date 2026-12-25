一个更清楚一点的理解（以及如何想到这个状态）。

## 做法

首先，我们选一个 $a_u=0$ 的点当根（防止根一次都不被操作）。然后我们考虑一个方案长什么样。

![](https://cdn.luogu.com.cn/upload/image_hosting/884tuzj6.png)

如图，$u$ 表示树根，$A,B,C,D$ 表示子树（不过有可能一个子树重复出现多次，比如 $A-u-B-u-A$）。

因为这是一个树上问题，我们就考虑把 $u$ 拆掉，用 $u$ 子树里面的子问题拼出 $u$ 这个方案。但是有点难搞，因为可能进入同一个子树多次，比如 $A-u-B-u-A$ 这种时候第一个 $A$ 里面的操作会影响第二个 $A$，而且这个影响不是很好表示。

感觉上我们大概不会进入同一个 $A$ 多次。我们考虑对路径进行一些调整，使得合法性和长度都不变。首先除了开头和结尾两个，其它的块都是可以任意调换顺序的，因为它两边都有两个到 $u$ 的接口，所以调换之后肯定还能接上。于是我们把相同的排在一起。

那两个相邻的子树能不能合并起来呢？其实是可以的，如图，$v$ 是子树的根，这两个的合法性是一样的。

![](https://cdn.luogu.com.cn/upload/image_hosting/ps1yoixc.png)

然后后面这个 $-v-u$ 最多加一个，因为加两个就抵消了。所以除了开头和结尾，每一个子树的一定是整个放在一起，再加上可能有一个 $-v-u$。

然后一个子树的块内做的操作就是这个子树的独立的子问题，不过外面这个 $-v-u$ 可能会改变 $v$ 的值，所以这个要记在状态里，表示上层是否改变了当前子树根的值。于是设计出状态：$f_{1/2/3,u,0/1}$ 表示只考虑 $u$ 的子树，$a_u$ 是否反转的答案。第一维为 $1$ 表示路径有一端是 $u$，为 $2$ 表示两端必须都是 $u$，为 $3$ 则没有限制，但是必须要经过 $u$（不然的话，它没法一部分放在开头、一部分放在结尾）。记录第一维是因为我们得限制子树里面的路径有到根的接口，不然没法接上去。

转移：每次加入一个子树，则这个子树的情况：放在开头、放在结尾、放在中间，或者一部分放在开头、一部分放在结尾。那么用一个辅助 DP：$g_{0/1,0/1,0/1}$ 表示当前开头和结尾是否已经有子树了，以及 $u$ 被操作了多少次。具体的转移可以见代码。


## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define ll long long
#define ull unsigned long long
#define pii pair<ll,ll>
#define fi first
#define se second
#define i128 __int128
#define ALL(x) x.begin(),x.end()
#define popcount(x) __builtin_popcountll(x)
#ifdef LOCAL
#include "debug.h"
#else
#define debug(...) 42
#endif
using namespace std;
const ll INF=1e18;
const int N=500005;
const int MOD1=1e9+7,MOD2=998244353;
const int MOD=MOD1;
int n;
int a[N];
vector<int> G[N];
int s[N];
int f1[N][2],f2[N][2],f3[N][2];//f1:开头是u f1':结尾是u f2:开头结尾都是u
//f'应当是等于f的 因为路径都是可以反过来的
//根是否反转了
int g[2][2][2][2];//当前是否选了开头/结尾/是否反转过
//f3强制经过u
void chkmin(int &x,int y){
    x=min(x,y);
}
int rt;
int ans=INF;
void dfs(int u,int fa){
    if(a[u]==0){
        s[u]=1;
    }else{
        s[u]=0;
    }
    for(auto v:G[u]){
        if(v==fa)continue;
        dfs(v,u);
        s[u]+=s[v];
    }
    if(s[u]==0){
        f1[u][0]=f2[u][0]=0;
        f1[u][1]=f2[u][1]=1;
        f3[u][0]=0;
        f3[u][1]=1;
        return;
    }
    if(s[u]==1&&a[u]==0){
        f1[u][1]=f2[u][1]=0;
        f1[u][0]=f2[u][0]=1;
        f3[u][1]=0;
        f3[u][0]=1;
        return;
    }
    //至少经过一次u
    int cur=0;
    for(int i=0;i<=1;i++){
        for(int j=0;j<=1;j++){
            for(int k=0;k<=1;k++){
                g[cur][i][j][k]=INF;
            }
        }
    }
    g[cur][1][0][0]=0;//当前开头已经不是u了 结尾只要后面加入了的话就会是u的
    g[cur][0][0][1]=1;
    int cnt=0;
    for(auto v:G[u]){
        if(v==fa)continue;
        if(!s[v])continue;
        cnt++;
        cur^=1;
        for(int i=0;i<=1;i++){
            for(int j=0;j<=1;j++){
                for(int k=0;k<=1;k++){
                    g[cur][i][j][k]=INF;
                }
            }
        }
        for(int i=0;i<=1;i++){
            for(int j=0;j<=1;j++){
                for(int k=0;k<=1;k++){
                    //v不反转
                    if(i==0){
                        chkmin(g[cur][1][j][k],g[cur^1][i][j][k]+f1[v][0]);
                    }
                    if(j==0){
                        chkmin(g[cur][i][1][k],g[cur^1][i][j][k]+f1[v][0]);
                    }
                    chkmin(g[cur][i][j][k],g[cur^1][i][j][k^1]+f2[v][0]+1);
                    //Au-...-uA
                    chkmin(g[cur][1][1][k],g[cur^1][0][0][k]+f3[v][1]+1);
                    
                    //v反转
                    if(i==0){
                        chkmin(g[cur][1][j][k],g[cur^1][i][j][k^1]+f1[v][1]+2);
                    }
                    if(j==0){
                        chkmin(g[cur][i][1][k],g[cur^1][i][j][k^1]+f1[v][1]+2);
                    }
                    
                    if(f2[v][1]!=0){
                        chkmin(g[cur][i][j][k],g[cur^1][i][j][k]+f2[v][1]+3);
                    }

                    chkmin(g[cur][1][1][k],g[cur^1][0][0][k^1]+f3[v][0]+3);
                }
            }
        }
    }
    f1[u][0]=min(g[cur][1][0][a[u]^1],g[cur][0][1][a[u]^1]);
    f2[u][0]=g[cur][0][0][a[u]^1];
    f1[u][1]=min(g[cur][1][0][a[u]],g[cur][0][1][a[u]]);
    f2[u][1]=g[cur][0][0][a[u]];
    
    f3[u][0]=min({g[cur][0][0][a[u]^1],g[cur][0][1][a[u]^1]
        ,g[cur][1][0][a[u]^1],g[cur][1][1][a[u]^1]});
    f3[u][1]=min({g[cur][0][0][a[u]],g[cur][0][1][a[u]]
        ,g[cur][1][0][a[u]],g[cur][1][1][a[u]]});
}
void solve_(){
    cin>>n;
    for(int i=1;i<=n;i++){
        char c;
        cin>>c;
        a[i]=c-'0';
    }
    for(int i=1;i<n;i++){
        int u,v;
        cin>>u>>v;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    for(int i=1;i<=n;i++){
        if(a[i]==0){
            rt=i;
            break;
        }
    }
    if(!rt){
        cout<<"0\n";
        return;
    }

    dfs(rt,0);
    cout<<f3[rt][0]<<"\n";
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int testcase,multitest=0;
    if(multitest)cin>>testcase;
    else testcase=1;
    while(testcase--){
        solve_();
    }
    return 0;
}
```

有一些细节，下面是一些样例：

```
In:
9
100000010
1 2
1 3
2 4
4 5
1 6
3 7
6 8
6 9
Out:
13

In:
7
0001100
1 2
2 3
3 4
2 5
3 6
4 7
Out:
9

In:
9
100100001
1 2
1 3
2 4
3 5
4 6
4 7
2 8
1 9
Out:
12

In:
9
011100010
1 2
1 3
3 4
4 5
4 6
6 7
4 8
5 9
Out:
9

In:
9
010101000
1 2
2 3
1 4
4 5
2 6
6 7
2 8
6 9
Out:
16

In:
3
101
1 2
1 3
Out:
1

In:
7
1001100
1 2
2 3
3 4
4 5
5 6
2 7
Out:
8

In:
6
000000
1 2
1 3
3 4
1 5
2 6
Out:
10
```
