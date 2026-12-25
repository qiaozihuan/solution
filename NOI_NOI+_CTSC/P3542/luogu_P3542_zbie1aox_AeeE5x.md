## 前言

想了十五分钟左右吧。

但是怎么卡我空间。

## Solution

正难则反，考虑从大到小依次确定权值 $i$ 是否有唯一的位置可以放。

首先，初始情况下，我们有若干个未确定点权的子树，考虑当前权值 $i$ 唯一确定的条件。

因为父亲权值必须大于儿子，因此我们只能选择父亲权值大于 $i$ 的子树。

不难想到，唯一确定 $i$ 的条件就是当前只有一个节点可以使用。

考虑无法确定的情况，即有多个子树可以放权值，那么在这些子树填满之前，不会有权值能够确定。

因此额外记录当前没放完的子树大小，和当前最大的可用节点数量。当子树大小归零时，最大可用节点数量才能归零。

每次取出新的节点时，将最大可用节点数量与当前节点的儿子数取 $\max$ 即可。

## Code

很丑，仅供参考。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

struct edge{int to,nxt;}e[1000010];int head[1000010],ecnt;
inline void addedge(int x,int y){e[++ecnt]={y,head[x]},head[x]=ecnt;}

int n,root;
int a[1000010],out[1000010];
bool used[1000010];

pair<int,int> b[1000010];
int bcnt;

int fa[1000010],siz[1000010];
void dfs1(int x){
    siz[x]=1;
    for(int i=head[x];i;i=e[i].nxt){
        int y=e[i].to;
        fa[y]=x,dfs1(y),siz[x]+=siz[y];
    }
    if(!a[x]&&a[fa[x]]) b[++bcnt]={a[fa[x]],x};
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n;
    for(int i=1;i<=n;i++){
        int p;cin>>p>>a[i];
        if(p==i) root=i;
        else addedge(p,i),out[p]++;
        if(a[i]) used[a[i]]=true;
    }
    if(!a[root]){
        a[root]=n;
        used[n]=true;
    }
    dfs1(root);

    sort(b+1,b+1+bcnt,[&](pair<int,int> x,pair<int,int> y){return x.first>y.first;});

    set<int> s;
    int nowsum=0,cnt=0,p=1;
    for(int i=n;i>=1;i--) if(!used[i]){
        while(p<=bcnt&&i<=b[p].first){
            nowsum+=siz[b[p].second],s.insert(b[p].second);
            cnt++;
            p++;
        }
        if(cnt==1){
            int x=*s.begin();
            a[x]=i;
        }

        nowsum--;
        int x=*s.begin();cnt=max(cnt,out[x]);

        for(int id=head[x];id;id=e[id].nxt){
            int y=e[id].to;
            s.insert(y);
        }
        s.erase(x);
        if(!nowsum) cnt=0;
    }

    for(int i=1;i<=n;i++) cout<<a[i]<<"\n";

    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
