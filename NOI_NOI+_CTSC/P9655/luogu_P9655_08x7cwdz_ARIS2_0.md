提供一篇倍增+虚树的题解，很好想，但是写起来比较麻烦。

### 思路

容易发现，每一个右括号对应的左括号是唯一的，考虑找出每一个右括号对应的左括号。

记节点 $i$ 的父亲为 $fa_i$。

令左括号的权值为 $1$，右括号的权值为 $-1$，记 $s_i$ 为从 $1$ 到 $i$ 的路径上的权值和，显然可以一次 DFS 求出。

那么，如果点 $i$ 上的右括号和点 $j$ 上的左括号匹配，则满足：

- 点 $j$ 为点 $i$ 的祖先

- $s_i=s_{fa_j}(s_{fa_1}=0)$

- $i$ 到 $j$ 之间的所有点 $k$（不含 $i$，含 $j$）都有 $s_k\not=s_i$。

容易发现，因为有 $s_{fa_i}>s_i$，第三条限制中的 $s_k\not=s_i$ 等价于 $s_k>s_i$。

所以我们只需要找到 $i$ 上面第一个点 $p$，满足 $fa_i$ 到 $p$ 这条链上的最小值为 $s_i$，则此时有 $p=fa_j$。$p$ 显然可以用倍增求解。

然而求出 $p$ 后并不能直接知道 $j$，所以还需要一个倍增查 $k$ 级祖先来求出 $j$。

找出每一个右括号对应的左括号后，考虑用并查集将左括号节点与右括号节点合并，问题变为对于每一个并查集集合求出其在树上对应的联通块大小。

然而这样会有点问题。考虑以下括号序列：

`()()`

它们显然是可以存在于同一个集合内的，但是并查集内它们被分割成了两个集合。

解决方法也是简单的：对于每一个 $i$，如果 $i$ 是**有匹配的左括号** 且 $fa_i$ 是**有匹配的右括号**，将 $i$ 和 $fa_i$ 在并查集内合并。这样就可以保证正确性了。

最后，于每一个并查集集合求出其在树上对应的联通块大小，直接虚树做即可，非常好想且暴力。

### Code

实现是一坨，仅供参考。

注意是有答案 $=0$ 的点的。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
using pii=pair<int,int>;
#define fi first
#define se second
#define mp make_pair
#define debug1(x) cerr<<(#x)<<"="<<(x)<<" "
#define debug2(x) cerr<<(#x)<<"="<<(x)<<"\n"
const int maxn=2e6+10,maxlog=25;
int n,b[maxn];
vector<int>v[maxn];
int f[maxlog][maxn],s[maxn],minn[maxlog][maxn],dep[maxn],p[maxn],tot=0;
void dfs1(int x){
    s[x]=s[f[0][x]]+b[x];
    minn[0][x]=s[x];
    if(x!=n+1)p[x]=++tot;
    for(int y:v[x]){
        if(y!=f[0][x]){
            f[0][y]=x;
            dep[y]=dep[x]+1;
            dfs1(y);
        }
    }
}
int pd[maxn];
int findet(int x,int val){
    for(int j=maxlog-1;j>=0;j--){
        if(minn[j][x]>val)x=f[j][x];
    }
    return x;
}
int findist(int x,int pos){
    for(int j=maxlog-1;j>=0;j--){
        if((1<<j)<=pos)pos-=(1<<j),x=f[j][x];
    }
    return x;
}
void presolve(){
    for(int j=1;j<maxlog;j++){
        for(int i=1;i<=n;i++){
            f[j][i]=f[j-1][f[j-1][i]];
            minn[j][i]=min(minn[j-1][i],minn[j-1][f[j-1][i]]);
        }
    }
    for(int i=1;i<=n;i++){
        if(b[i]==-1){
            if(minn[maxlog-1][f[0][i]]>s[i]){
                // debug1(i);debug1(f[0][i]);
                
                continue;
            }
            // debug2(minn[0][f[0][i]]);
            int x=findet(f[0][i],s[i]);
            // debug1(f[0][i]);debug1(s[i]);debug2(x);
            int dist=dep[i]-dep[x]-1;
            // debug2(dist);
            // debug2(f[0][2]);
            pd[i]=findist(i,dist);
        }
    }
}
int lca(int x,int y){
    // debug2("Start");
    // debug1(x);debug2(y);
    if(dep[x]<dep[y])swap(x,y);
    for(int j=maxlog-1;j>=0;j--){
        if(dep[x]-dep[y]>=(1<<j))x=f[j][x];
    }
    // debug1(x);debug2(y);
    if(x==y){
        // debug2("End");
        return x;
    }
    for(int j=maxlog-1;j>=0;j--){
        if(f[j][x] and f[j][y] and f[j][x]!=n+1 and f[j][y]!=n+1 and f[j][x]!=f[j][y])x=f[j][x],y=f[j][y];
    }
    // debug1(x);debug2(y);
    return f[0][x];
}
bool vis[maxn];
int fa[maxn];
int find(int x){return x==fa[x]?x:fa[x]=find(fa[x]);}
vector<int>ps[maxn];
int res[maxn<<1],cnt[maxn];
int solve(int x){
    // debug2(x);
    tot=0;
    for(int pos:ps[x])res[++tot]=pos;
    sort(res+1,res+tot+1,[](int pa,int pb){return p[pa]<p[pb];});
    // debug2("wefgewg\n");
    int ptot=tot;
    for(int i=1;i<ptot;i++)res[++tot]=lca(res[i],res[i+1]);
    // debug2("sdf");
    sort(res+1,res+tot+1,[](int pa,int pb){return p[pa]<p[pb];});
    tot=unique(res+1,res+tot+1)-res-1;
    for(int i=1;i<=tot;i++)cnt[res[i]]=0;
    int ans=0;
    for(int i=1;i<tot;i++){
        int x=lca(res[i],res[i+1]),y=res[i+1];
        ans+=dep[y]-dep[x]+1;
        cnt[x]++;cnt[y]++;
    }
    for(int i=1;i<=tot;i++){
        ans-=(cnt[res[i]]-1);
    }
    return ans;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
    memset(minn,0x3f,sizeof(minn));
    cin>>n;
    for(int i=1;i<=n;i++){
        char c;cin>>c;
        if(c=='(')b[i]=1;
        else b[i]=-1;
    }
    for(int i=1,x,y;i<n;i++){
        cin>>x>>y;
        v[x].push_back(y);
        v[y].push_back(x);
    }
    // debug2("");
    v[n+1].push_back(1);
    // debug2("");
    dfs1(n+1);
    // debug2("");
    presolve();
    // debug2("");
    for(int i=1;i<=n;i++)fa[i]=i;
    for(int i=1;i<=n;i++){
        if(pd[i]){
            fa[find(i)]=find(pd[i]);
            if(pd[f[0][pd[i]]]){
                fa[find(pd[i])]=find(f[0][pd[i]]);
            }
        }
    }
    // debug2("");
    for(int i=1;i<=n;i++){
        ps[find(i)].push_back(i);
        // debug1(i);debug2(find(i));
    }
    // debug2("");
    int ans=0;
    for(int i=1;i<=n;i++){
        int pos=find(i);
        if(!vis[pos]){
            vis[pos]=1;
            ans=max(ans,solve(pos));
        }
    }
    if(ans==1)ans=0;
    cout<<ans<<"\n";
	return 0;
}
/*
g++ -std=c++14 -Wall -Wextra -Wshadow -Wconversion
*/
```
