~~被随机化吓晕~~。

题目的询问提醒我们，要依据子树大小进行处理。经常写树剖的朋友都知道，只对重儿子进行一次遍历可以做到优秀的 $O(n\log{n})$，可以通过。

具体地，假设我们有一个询问，使得我们可以找出重儿子（例如存在一个询问，让我们能够**只**知道子树的大小）。我们将这个重儿子找出，对其余轻儿子进行询问 $2$，再用总子树减去轻儿子的子树，得到重儿子的子树，递归处理即可。

但是，我们并没有这样一个操作。~~然后我点开题解，发现可以随机化~~。然后就可以通过了。具体地，每次随机子树中的一个点，判断它在哪一个儿子的子树。发现随机一次时才能通过。

至于证明，有空再补上。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e3+3,K=1;
int dis[N],fa[N];
int n;
mt19937_64 rnd(random_device{}());
int rd(int l,int r){return rnd()%(r-l+1)+l;}
void ask1(int u,int v){printf("? 1 %d %d\n",u,v);fflush(stdout);}
void ask2(int u){printf("? 2 %d\n",u);fflush(stdout);}
void dfs(int x,vector<int>&son){
    if(son.empty())return;
    int sz=son.size();
    vector<int>nxt;
    for(int y:son)
        if(dis[y]==dis[x]+1)
            nxt.push_back(y),fa[y]=x;
    int len=nxt.size(),ans=0,id=-1;
    vector<int>cnt(len);
    for(int T=K;T--;){
        int k=son[rd(0,sz-1)];
        for(int i=0;i<len;++i){
            ask1(nxt[i],k);
            int at;cin>>at;
            if(at<dis[nxt[i]]+dis[k]-2*dis[x]||!at){
                ++cnt[i];
                if(cnt[i]>ans)id=i,ans=cnt[i];
                break;
            }
        }
    }
    map<int,bool>vis;
    for(int i=0;i<len;++i)if(i!=id){
        vector<int>sub;
        ask2(nxt[i]);
        int sz,k;cin>>sz;
        for(;sz--;){
            cin>>k;vis[k]=1;
            if(k!=nxt[i])sub.push_back(k);
        }
        dfs(nxt[i],sub);
    }
    vector<int>sub;
    for(int k:son)
        if(!vis.count(k)&&k!=nxt[id])
            sub.push_back(k);
    dfs(nxt[id],sub);
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n;vector<int>s;
    for(int i=2;i<=n;++i)
        ask1(1,i),cin>>dis[i],s.push_back(i);
    dfs(1,s);
    printf("! ");
    for(int i=2;i<=n;++i)
        printf("%d ",fa[i]);
    puts("");fflush(stdout);
    return 0;
}
```
