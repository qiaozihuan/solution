大家好，我切紫了。所以我要提供一种诡谲做法。

## 前言

什么是双连通分量？

我只知道广义串并联图方法。

## Solution

注意到如果替换的环足够大，最后形成的图会有特别多的度为 $2$ 的节点。

考虑联想，我们想到广义串并联图方法中的消串联。

不难发现，对原树上的叶子**消串联**，最后剩下的**必然是一个二元环**，我们可以根据这样出现的二元环来判定我们是否找到了原树上的一个点。

我们将这样的二元环**合并，只留下一个点**，为了实现方便，这种点的编号需要从 $n+1$ 开始。

---

观察剩下的一个节点，我们继续联想，想到广义串并联图方法中的消一度点。

但是我们不能直接删掉这个点，因为这个点对应了原树上的一个点，我们还需要其信息用于还原原树。

所以我们尝试删一半，考虑**删去其父亲到该点的边，而不删该点到父亲的边**。

这样，当父亲成为二度点后，是不会断开其与下面的儿子的连接关系的，这有点类似 LCT 中的虚儿子**父不认子，子认父**的性质。

---

但是另一个问题就是，这个新建点只认原本的父亲，而不认原本父亲所在环的点，导致仍然没办法还原原树。

所以我们额外开一个并查集来维护**哪些点在同一个环中**——消串联的时候可以顺便记录。

然后对于已经合并成一个点的环，我们将其对应的原树点的编号标记下来即可。

最后对于这样的“虚儿子”，我们找其父亲所在并查集块的标记即可。

---

特别地，消串联中，我们不能消合并后的点，最后我们会得到一个环的合并后点，以及若干的“虚儿子”。

## Code

常数有点大，加了快读才跑过去。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

#ifdef ONLINE_JUDGE
#define getchar getchar_unlocked
#define putchar putchar_unlocked
#endif

template <typename Tp> static inline void read(Tp&x){
    int f=1;x=0;char c=getchar();
    while(c<'0'||c>'9') f=(c=='-'?-f:f),c=getchar();
    while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+(c^48),c=getchar();
    x*=f;
}
template <typename Tp,typename...Ts> static void read(Tp&x,Ts&...Args){read(x),read(Args...);}

template <typename Tp> static void printsingle(Tp x){(x>9)?(printsingle(x/10),putchar((x%10)^48)):(putchar(x^48));}
template <typename Tp> static inline void print(Tp x){if(x<0) x=-x,putchar('-');printsingle(x);}
template <typename Tp> static inline void println(Tp x){print(x),putchar(0xa);}

int n,m;

map<int,int> g[2000010];
int nodecnt;

int fa[2000010],val[2000010];
int find(int x){while(x!=fa[x]) x=fa[x]=fa[fa[x]];return x;}
void merge(int x,int y){
    x=find(x),y=find(y);
    if(x==y) return;
    fa[x]=y,val[y]=val[x];
}

set<pair<int,int> > s;

int main(){
    
    int T;read(T);
    while(T--){
        read(n,m);nodecnt=n;
        for(int i=1;i<=m;i++){
            int x,y;read(x,y);
            g[x][y]=g[y][x]=1;
        }
        for(int i=1;i<=n*2;i++) fa[i]=val[i]=i;

        queue<int> q;
        for(int i=1;i<=n;i++) if(g[i].size()==2u) q.push(i);

        while(!q.empty()){
            int x=q.front();q.pop();
            if(g[x].empty()) continue;
            for(auto [y,w]:g[x]) g[y].erase(x);

            if(g[x].size()==1u){
                auto it=g[x].begin();
                int k=it->first;
                g[k].erase(x);

                for(auto [y,w]:g[x]) if((y<=n&&g[y].size()==2u)||g[y].size()==1u) q.push(y);
            }else if(g[x].size()==2u){
                // cout<<"Erase "<<x<<".\n";
                auto it=g[x].begin();
                int p1=it->first;it++;
                int p2=it->first;
                
                if(g[p1].count(p2)){
                    int p=++nodecnt;
                    g[p1].erase(p2),g[p2].erase(p1);
                    for(auto [y,w]:g[p1]) g[p][y]=g[y][p]=1,g[y].erase(p1);
                    for(auto [y,w]:g[p2]) g[p][y]=g[y][p]=1,g[y].erase(p2);
                    g[p1].clear(),g[p2].clear();
                    // cout<<"New "<<p<<", with "<<p1<<", "<<p2<<".\n";
                    merge(p1,p2),merge(p2,x),val[find(x)]=p;
                    if(g[p].size()==1u) q.push(p);
                }else g[p1][p2]=g[p2][p1]=1,merge(x,p1),merge(p1,p2);
                
                for(auto [y,w]:g[x]) if((y<=n&&g[y].size()==2u)||g[y].size()==1u) q.push(y);
                g[x].clear();
            }
        }

        for(int x=1;x<=nodecnt;x++){
            for(auto [y,w]:g[x]){
                int nx=val[find(x)],ny=val[find(y)];
                if(nx>ny) swap(nx,ny);
                s.insert({nx-n,ny-n});
            }
        }
        println(nodecnt-n);
        for(auto [x,y]:s) print(x),putchar(' '),print(y),putchar('\n');

        for(int i=1;i<=nodecnt;i++) g[i].clear();
        s.clear();
    }
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
