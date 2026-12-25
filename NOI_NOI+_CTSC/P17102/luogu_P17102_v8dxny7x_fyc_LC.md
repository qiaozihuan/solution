# P17102 题解
## 前言
前置知识，[网络流](https://www.luogu.com.cn/problem/P3381)，[最小费用最大流-oiwiki](https://oi-wiki.org/graph/flow/min-cost/)。

网络流妙题，蒟弱最近在学网络流，又刚好遇到朋友喊我打比赛看到 K 题灵感迸发于是果断放弃 ~~4 发罚时的 B~~ 来看 K 了。调了 2h 得以一发过。

## 读题
这题的难度全在题目理解上，
[原题链接](https://www.luogu.com.cn/problem/P17102)。

第 1 段为题目告诉我们出发点为西安。

第 2 段告诉我们旅行路线的限制「限制 1」为：![](https://cdn.luogu.com.cn/upload/image_hosting/6ehk4q17.png)

第 4 段告诉我们每个机场的限制只能从机场出发一次，也只到达机场一次。（倒数第 3 句话则告诉我们最后一次飞行不会受条件限制）「限制 2」。

**特别注意**第 5，6 自然段的内容，非常拗口，理解后概括为：
- 若选择在第 1 次抵达上海时在**浦东**机场落地。则第 1 次只能从**虹桥**出发（起飞），且第 2 次抵达上海只能在**虹桥**落地前往**浦东**。
- 若选择在第 1 次抵达上海时在**虹桥**机场落地。则第 1 次只能从**虹桥**出发（起飞），且第 2 次抵达上海只能在**浦东**落地。

请记住转机要求「限制 3」，解题思路在后续会给出。

第 7 段告诉了我们转机只存在于上海其他城市之间的机场只能通过飞机互相抵达。

第 8 段则告诉我们要求的是整条旅程的最小费用。
## 问题分析
读完题后理解为求按照旅行路线和限制的最短路。（本蒟弱并不会用做短路做这题）分析后得出应该用最小费用最大流来做本题。

### 限制分析
#### 1.路线限制
对于需要求出几段路程和的最小值我们可以采用建立超级源点/汇点的方式。第一段：西安至上海。第二段：上海至青岛。第三段：青岛到上海。通过输入格式中“该航班连接两个给定的机场并且是双向的。”可以想到，如果有一条从 A 到 B 的路线且满足最短，则也有一条从 B 到 A 的路线和这条线路最短。所以，本题可以转化为求西安至上海，青岛至上海两次（两次路线不相同）。
### 2.出入限制
对于一个点只能进入一次出去一次，我们可以采用拆点的方法。将同一机场拆成两个点：一个为落地机场，一个为起飞机场，并连一条从落地指向起飞的边，费用为 $0$ 流量限制为 $1$。这样我们就可以保证一个点只有一次起飞和降落。
### 3.转机限制
回顾我们刚才的转机限制。
1. 第一种情况：第一条路线为西安到浦东，第二条为虹桥到青岛（**线路转化为青岛到虹桥**），第三条为青岛到虹桥。
2. 第二种情况：第一条线路为西安到虹桥，第二条为虹桥到青岛（**线路转化为青岛到虹桥**），第三条为青岛到浦东。

我们发现一个特点：

起点的集合为 $\{$ 西安，青岛，青岛 $\}$。

终点的集合为 $\{$ 虹桥，虹桥，浦东 $\}$。

而我们这题建立了超级源点汇点，所以我们**根本不用考虑转机限制！**


## 实现分析
对于**西安**起点，我们连一条从源点到西安的边，流量为 $1$，费用为 $0$。

对于**青岛**起点，我们连一条从源点到青岛的边，流量为 $2$，费用为 $0$。

对于**虹桥**终点，我们连一条从虹桥终点到汇点的边，流量为 $2$，费用为 $0$。

对于**浦东**终点，我们连一条从浦东终点到汇点的边，流量为 $1$，费用为 $0$。

其中流量表示路线条数限制。

------------
对于每个点出入限制则按照上述方法拆点连边。

**易错点注意：**
1. 要分清楚所有连的边是从某个出点连到某个入点（赛时耗时 30mins）。
2. 对于**虹桥**和**青岛**两机场在拆点时要入点到出点流量应该为 $2$。
------------
对于每条飞机产生的边要双向建边，流量为 $3$，费用为题目所给（即为机票价格）。


## AC 代码（不要直接跳到这里喂）
```cpp
//
//  K.cpp
//  OI
//
//  Created by FYC_LC on 2026/7/12.
//

#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=6e3;
int cur[N],dis[N];
struct pt{
    int v,w,c,id;
};
vector<pt> g[N];
int minc;
int s,t,n,m;
int inf=1e9;
bool spfa(){
    for(int i=1;i<=n;i++){
        dis[i]=inf;
    }
    memset(cur,0,sizeof(cur));
    dis[s]=0;
    queue<int> q;
    q.push(s);
    while(!q.empty()){
        int u;
        u=q.front();
        q.pop();
        for(int i=0;i<g[u].size();i++){
            int v=g[u][i].v,c=g[u][i].c,w=g[u][i].w;
            if(w&&dis[v]>dis[u]+c){
                dis[v]=dis[u]+c;
                q.push(v);
            }
        }
    }
    return dis[t]!=inf;
}
bool vis[N];
int dfs(int u,int fl){
    int sum=0;
    if(u==t) return fl;
    vis[u]=1;
    for(int i=cur[u];i<g[u].size();i++){
        int v=g[u][i].v,w=g[u][i].w,id=g[u][i].id,c=g[u][i].c;
        cur[u]=i;
        if(dis[v]==dis[u]+c&&w&&!vis[v]){
            int tmp;
            tmp=dfs(v,min(w,fl));
            if(tmp){
                sum+=tmp;
                g[u][i].w-=tmp;
                g[v][id].w+=tmp;
                minc+=tmp*c;
                fl-=tmp;
                if(!fl)break;
            }
            else{
                dis[v]=inf;
            }
        }
    }
    vis[u]=0;
    return sum;
}
int dinic(){
    int res=0;
    while(spfa()){
        while(1){
            int tmp=dfs(s,inf);
            if(!tmp){
                break;
            }
            res+=tmp;
        }
    }
    return res;
}
void add(int u,int v,int w,int c){
    int fu,fv;
    fu=g[v].size();
    fv=g[u].size();
    g[u].push_back({v,w,c,fu});
    g[v].push_back({u,0,-c,fv});
}
map<string,int> m1;
void init(){
    for(int i=0;i<=n;i++){
        g[i].clear();
    }
    s=n=t=m=0;
    m1.clear();
    minc=0;
}
int au[1000000],av[100000],ac[100000];
//最小费用最大流部分我就不讲了
signed main(){
    int T;
    cin>>T;
    while(T--){
        init();
        cin>>m;
        int u,v,c;
        string s1,s2;
        for(int i=1;i<=m;i++){
            cin>>s1>>s2>>c;
            if(m1[s1]==0){
                n++;
                m1[s1]=n;
            }
            if(m1[s2]==0){
                n++;
                m1[s2]=n;
            }
            u=m1[s1];
            v=m1[s2];
            au[i]=u;
            av[i]=v;
            ac[i]=c;
        }
        for(int i=1;i<=m;i++){
            add(au[i]+n,av[i],3,ac[i]);
            add(av[i]+n,au[i],3,ac[i]);//机票双向建边。
        }
        for(int i=1;i<=n;i++){
            if(i==m1["Qingdao"]||m1["Hongqiao"]==i){
                add(i,i+n,2,0);
                add(i+n,i,2,0);//特殊判断
                continue;
            }
            add(i,i+n,1,0);
            add(i+n,i,1,0);
        }
        add(0,m1["Xian"],1,0);//超级源汇点建边。
        add(0,m1["Qingdao"],2,0);
        add(m1["Pudong"]+n,n+n+1,1,0);
        add(m1["Hongqiao"]+n,n+n+1,2,0);
        n=n*2+1;
        s=0;t=n;
        int res=dinic();//正常dinic
        if(res!=3){//可行性判断：要有三条路。
            cout<<-1<<"\n";
            continue;
        }
        cout<<minc<<"\n";
    }
    return 0;
}

```
感谢阅读本蒟弱的题解。希望能帮到你，任何问题随时提问指出，我离 AFO 还早。
