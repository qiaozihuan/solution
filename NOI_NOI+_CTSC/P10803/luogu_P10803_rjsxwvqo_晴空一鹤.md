~~通过观察，我们可以发现，该题光标移动方向与文本编辑器略有不同，因此，用 C++ 写一个改编版的人工智能或自适应的文本编辑器即可。~~

观察题面，发现光标的移动非常复杂，$4$ 个方向上还要细分几种情况，很烦。又不能直接规约成网格图，直接暴力建图时空复杂度都无法接受。

困扰我们的主要是以下几种神奇走法：从某一行向上或向下跑到相邻行的末尾，从某一行的行首或行末跑到相邻行的行末或行首。去掉这两个走法其实就是简单的网格图距离计算。

发现这些神奇走法都与行末以及行首有关，因此考虑把每一行行首行末拎出来建点。

考虑一条起点到终点的路径，可知其要么经过行末，要么不经过行末。不经过行末的直接是曼哈顿距离，判断一下是否可行即可。

经过行末的路径将其拆成 $3$ 部分：（起点->行首/行末）+（行首/行末->行首/行末）+（行首/行末->终点）。第一部分与第三部分同样为曼哈顿距离，可直接计算，第二部分我们采用跑最短路的方式。

首先将相邻的行首连上长为 $1$ 的边,除第 $1$ 行外每一行的行首向上一行末连一条长为 $1$ 的边，同行的行首和行末连上长为 $l_i$ 的边。

注意到行末之间此时的最短路至多为纵向距离 $+2$，把能让距离更短的边连上。具体来说，每一行行末分别向左右两侧离得最近的比他字符少或相等的行末连边，以及恰好比他多 $1$ 的行末连边。

先求出第一部分每个行首行末的答案，一起丢进队列里跑一遍 Dijkstra，求出新答案后加上第三部分的答案即可。

注意这题一定要理清思路再写，否则容易写傻了。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define ii (i>>1)
int T,n,ex,ey,ax,ay,l[2000005],ans[4000005],mi,qwq,qaq,qeq,rans;
int vis[4000005];
const int INF=1e9+1e7;
vector<int>v[4000005],w[4000005];
deque<int>qp;
struct no{
   int x,y;
   friend bool operator<(no a,no b){
   if(a.y==b.y)return a.x<b.x;return a.y>b.y;
   }
}t,tt;
priority_queue<no>q;
void inline Dij(){
    for(int i=1;i<=(n<<1);i++){t.x=i,t.y=ans[i];q.push(t);}
    while(!q.empty()){
    t=q.top();q.pop();if(vis[t.x])continue;
    vis[t.x]=1;
    for(int i=0;i<v[t.x].size();i++)
    if((!vis[v[t.x][i]])&&(w[t.x][i]+ans[t.x]<ans[v[t.x][i]])){
    ans[v[t.x][i]]=w[t.x][i]+ans[t.x];
    tt.x=v[t.x][i];
    tt.y=ans[v[t.x][i]];
    q.push(tt);
    }
    }
}
void inline clean(){
    for(int i=1;i<=2*n;i++)ans[i]=INF;
    for(int i=1;i<=2*n;i++)vis[i]=0;
    for(int i=1;i<=2*n;i++)v[i].clear(),w[i].clear();
}
int main(){

    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);

    cin>>n>>ax>>ay>>ex>>ey; 
    clean();
    mi=INF;qwq=(ax<<1)-1;qaq=(ax<<1)+1;qeq=(n<<1)-1;
    for(int i=1;i<=n;i++){cin>>l[i];l[i]++;}mi=ay;
    for(int i=qwq;i>=1;i-=2){ans[i]=abs(ax-(i+1>>1))+ay-1;if((mi<=l[i+1>>1]))ans[i+1]=abs(ax-(i+1>>1))+abs(l[i+1>>1]-ay);else ans[i+1]=abs(ax-(i+1>>1));mi=min(mi,l[i+1>>1]);if(l[i+1>>1]<ay)break;}
    mi=ay;
    for(int i=qaq;i<=qeq;i+=2){ans[i]=abs(ax-(i+1>>1))+ay-1;if((mi<=l[i+1>>1]))ans[i+1]=abs(ax-(i+1>>1))+abs(l[i+1>>1]-ay);else ans[i+1]=abs(ax-(i+1>>1));mi=min(mi,l[i+1>>1]);if(l[i+1>>1]<ay)break;}
    for(int i=1;i<=2*n-1;i+=2){//if(l[i+1>>1]==1){ans[i]=min(ans[i],ans[i+1]);ans[i+1]=min(ans[i],ans[i+1]);
    v[i].emplace_back(i+1);v[i+1].emplace_back(i);w[i].emplace_back(l[i+1>>1]-1);w[i+1].emplace_back(l[i+1>>1]-1);}
    for(int i=3;i<=qeq;i+=2)
    {v[i].emplace_back(i-2);
    v[i-2].emplace_back(i);
    w[i].emplace_back(1);
    w[i-2].emplace_back(1);
    v[i-1].emplace_back(i);
    v[i].emplace_back(i-1);
    w[i-1].emplace_back(1);
    w[i].emplace_back(1);
    }
    for(int i=2;i<=(n<<1);i+=2)
    {
     while(!qp.empty()&&l[qp.back()]>l[i>>1]+1)qp.pop_back();
     if(!qp.empty()){
     v[i].push_back(qp.back()<<1);
     if(l[qp.back()]==l[i>>1]+1){
     w[i].push_back((i>>1)-qp.back()+1);
     while(!qp.empty()&&l[qp.back()]>l[i>>1])qp.pop_back();;
     if(!qp.empty()){v[i].push_back(qp.back()<<1);w[i].push_back((i>>1)-qp.back());}
     }
     else w[i].push_back((i>>1)-qp.back());}
     qp.push_back(i>>1);
     
    }
    qp.clear();
    for(int i=(n<<1);i>=2;i-=2)
    {
     while(!qp.empty()&&l[qp.back()]>l[i>>1]+1)qp.pop_back();
     if(!qp.empty()){
     v[i].push_back(qp.back()<<1);
     if(l[qp.back()]==l[i>>1]+1){
     w[i].push_back(qp.back()-(i>>1)+1);
     while(!qp.empty()&&l[qp.back()]>l[i>>1])qp.pop_back();;
     if(!qp.empty()){v[i].push_back(qp.back()<<1);w[i].push_back(qp.back()-(i>>1));}
     }
     else w[i].push_back(qp.back()-(i>>1));}
     qp.push_back(i>>1);
     
    }
    qp.clear();
    
    Dij();rans=INF;
    
    for(int i=(ex<<1)-1;i>=1;i-=2){rans=min(rans,ans[i]+abs(ex-(i+1>>1))+ey-1);rans=min(rans,ans[i+1]+abs(ex-(i+1>>1))+abs(l[i+1>>1]-ey));if(l[i+1>>1]<ey)break;}
    for(int i=(ex<<1)+1;i<=qeq;i+=2){rans=min(rans,ans[i]+abs(ex-(i+1>>1))+ey-1);rans=min(rans,ans[i+1]+abs(ex-(i+1>>1))+abs(l[i+1>>1]-ey));if(l[i+1>>1]<ey)break;}
    mi=INF;
    for(int i=min(ax,ex);i<=max(ax,ex);i++)mi=min(mi,l[i]);
    if(mi>=min(ay,ey))rans=min(rans,abs(ex-ax)+abs(ay-ey));
    cout<<rans<<"\n";

    return 0;
}
```
