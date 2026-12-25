### 分析：
疑似爆标，确定性做法 $250$ 次询问。

考虑给一开始的卡牌两两配对，每一对询问 $1$ 次，假设询问得到的序列为 $a$。如果 $a$ 序列两两不同，我们可以得出一个惊人的结论：我们的每一对的卡牌数值都是相同的。考虑证明，你发现此时你问出了记忆难度最大的数，能问出它的唯一可能就是两张卡牌都是记忆难度最大的数，删去它们后，你发现可以一直递归删下去，由此得证。所以你找到两个相同的 $a_i$，然后你用前一对的两个数分别去跟后一对的两个数做询问，一共 $4$ 次，你发现一定是 $3$ 次询问得到 $a_i$，剩下 $1$ 次设为 $x$，所以问出 $x$ 的那一次中没参与询问的两个位置就是 $a_i$，然后你又发现剩下两个数又组成一对，所以递归构造下去即可。

一开始用了 $50$ 次，之后最多每 $4$ 次确定两个数，所以一共 $250$ 次。
### Code:
```cpp
#include<bits/stdc++.h>
#define M 1005
using namespace std;
struct node{
    int x,y,v;
};
vector<node> g;
int vis[M];
int Flip(int I, int J);
void Answer(int I, int J, int X);
void solve(){
    int len=g.size();
    int id=-1;
    for(auto i:g){
        if(vis[i.v]) id=i.v;
        vis[i.v]=1;
    }
    for(auto i:g){
        vis[i.v]=0;
    }
    if(id==-1){
        for(auto i:g){
            Answer(i.x,i.y,i.v);
        }
        return ;
    }
    int p1=-1,p2=-1;
    for(int i=0;i<len;i++){
        if(g[i].v==id){
            if(p1==-1) p1=i;
            else p2=i;
        }
    }
    vector<node> p;
    for(int i=0;i<len;i++){
        if(i==p1 or i==p2) continue;
        p.push_back(g[i]);
    }
    int a1=Flip(g[p1].x,g[p2].x),a2=Flip(g[p1].y,g[p2].x),a3=Flip(g[p1].x,g[p2].y),a4=Flip(g[p1].y,g[p2].y);
    if(a1!=id){
        Answer(g[p1].y,g[p2].y,id);
        p.push_back({g[p1].x,g[p2].x,a1});
    }
    else if(a2!=id){
        Answer(g[p1].x,g[p2].y,id);
        p.push_back({g[p1].y,g[p2].x,a2});
    }
    else if(a3!=id){
        Answer(g[p1].y,g[p2].x,id);
        p.push_back({g[p1].x,g[p2].y,a3});
    }
    else if(a4!=id){
        Answer(g[p1].x,g[p2].x,id);
        p.push_back({g[p1].y,g[p2].y,a4});
    }
    g=p;
    solve();
}
void Solve(int T,int N){
    int n=N;
    g.clear();
    for(int i=0;i<=2*n-1;i+=2){
        g.push_back({i,i+1,Flip(i,i+1)});
    }
    solve();
}
```
