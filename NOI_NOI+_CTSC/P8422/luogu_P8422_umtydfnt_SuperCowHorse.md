> 纪念我写出的第三道大模拟。——德州消消乐

---

[题目传送门](https://www.luogu.com.cn/problem/P8422)。

题目很简单，其实只要直接按题意模拟就能过了。

~~废话。~~

那我们就一个个模块来看吧！

注意：与我的麻将模拟器题解相同（在洛谷博客里），一些前面没有的函数我会在后面讲到，因为我认为按照这篇文章的顺序会更容易理解，作者语文不好，敬请谅解。

还有，注释直接略过即可。~~不想删了。~~

首先是读入。我拿了一个数组 $Map$ 存放每一个方块的颜色，$Spe$ 表示特殊的技能。

```cpp
inline void input(){
    scanf("%d%d%d%d",&n,&m,&k,&Q);
    for(int i=1;i<=n;++i){
        for(int j=1;j<=m;++j){
            scanf("%d",&Map[i][j]);
        }
    }
    for(int i=1;i<=n;++i){
        for(int j=1;j<=m;++j){
            scanf("%d",&Spe[i][j]);
        }
    }
}
```

然后就是按题意模拟了。

```cpp
for(int q=1;q<=Q;++q)
```

首先，我们需要判断操作是否合法。

不合法有 $4$ 种情况：

1. 超出边界。

2. 两点不相邻。

3. 两点之间任意一个点是空气。

4. 两点交换后无法引起消除。

直接模拟即可。

```cpp
int sx,sy,ex,ey;
scanf("%d%d%d%d",&sx,&sy,&ex,&ey);
if(!Check(sx,sy,ex,ey)){
    Flg=1;//统计终局奖分要用
    continue;
}
```

以下是 $\operatorname{Check}$ 函数：

```cpp
inline bool Over(int x,int y){//判读是否超出边界
    return (x>=1&&x<=n&&y>=1&&y<=m);
}
inline int Dist(int sx,int sy,int ex,int ey){//判断距离是多少
    return abs(sx-ex)+abs(sy-ey);
}
inline bool Judge1(int x,int y){//判断一个方块在不在一个三色连通块中，这个待会儿还有用
    if(Map[x][y]==0) return 0;
    if(Same(x,y,0,1)&&Same(x,y,0,-1)){
        return 1;
    }
    if(Same(x,y,0,2)&&Same(x,y,0,1)){
        return 1;
    }
    if(Same(x,y,0,-2)&&Same(x,y,0,-1)){
        return 1;
    }
    if(Same(x,y,1,0)&&Same(x,y,-1,0)){
        return 1;
    }
    if(Same(x,y,2,0)&&Same(x,y,1,0)){
        return 1;
    }
    if(Same(x,y,-2,0)&&Same(x,y,-1,0)){
        return 1;
    }
    return 0;
}
inline bool Check(int sx,int sy,int ex,int ey){//判断是否合法
    if(!Over(sx,sy)||!Over(ex,ey)) return 0;//
    if(Dist(sx,sy,ex,ey)!=1) return 0;
    if(Map[sx][sy]==0||Map[ex][ey]==0) return 0;
    swap(Map[sx][sy],Map[ex][ey]);
    swap(Spe[sx][sy],Spe[ex][ey]);
    bool p=Judge();
    swap(Map[sx][sy],Map[ex][ey]);
    swap(Spe[sx][sy],Spe[ex][ey]);
    return p;
}
```

然后就是消除了。由于可能会有连锁消除的发生，我们需要将函数写成递归的形式。具体见代码。

```cpp
++Now;
ans+=80ll*sqr(Remove(1,sx,sy,ex,ey)-1);//Remove 函数是消除方块的意思，统计连锁奖分
```

$\operatorname{Remove}$ 函数实现：

```cpp
inline int Remove(int Query,int sx,int sy,int ex,int ey){//消除
    pair<int,int>P;//记录颜色
    memset(vis,0,sizeof(vis));//记录这一轮内是否被消除
    if(sx!=-1){//如果是第一次消除，则要统计主颜色（MainColor）
        P=(pair<int,int>)mp(-1,-1);
        swap(Map[sx][sy],Map[ex][ey]);
        swap(Spe[sx][sy],Spe[ex][ey]);
        if(Judge1(sx,sy)){
            if(P.first==-1){
                P.first=Map[sx][sy];
            }
            else{
                P.second=Map[sx][sy];
            }
        }
        if(Judge1(ex,ey)){
            if(P.first==-1){
                P.first=Map[ex][ey];
            }
            else{
                P.second=Map[ex][ey];
            }
        }
        MaCol.push_back(P);//统计主颜色
    }
    for(int i=1;i<=n;++i){
        for(int j=1;j<=m;++j){
            if(!vis[i][j]&&Judge1(i,j)){//如果还没被消除并且在一个三色连通块中
                ans+=50*sqr(bfs(i,j)-3);//统计组合奖分
            }
        }
    }
    ll sum=0;//统计被消除颜色之和，方便计算消除奖分
    bool fl=1;
    while(fl==1){
        fl=0;
        for(int i=1;i<=n;++i){
            for(int j=1;j<=m;++j){
                if(vis[i][j]){
                    fl=1;
                    Update(i,j,Spe[i][j]);//如果有技能，就放出来
                    sum+=1ll*Map[i][j];
                    Map[i][j]=0;Spe[i][j]=0;
                    vis[i][j]=0;
                }
            }
        }
    }
    ans+=1ll*Query*sum;//统计消除奖分
    Drop();//下落
    int res=0;
    if(Judge()){
        res=Remove(Query+1,-1,-1,-1,-1);//深度加一，继续递归
    }
    return res+1;
}
```

现在在 $\operatorname{Remove}$ 函数中还咕咕咕的函数有：$\operatorname{bfs,Update,Drop}$。

先来说 $\operatorname{bfs}$。

作用：顾名思义，找到某一个点所在的连通块，并返回连通块大小，统计组合奖分。

```cpp
inline int bfs(int sx,int sy){
    int res=0;
    queue<pair<int,int> >q;
    q.push(mp(sx,sy));vis[sx][sy]=1;
    while(!q.empty()){
        pair<int,int>p=q.front();
        int x=p.first;
        int y=p.second;
        q.pop();++res;//统计连通块大小
        for(int i=0;i<4;++i){
            int xx=x+dx[i];
            int yy=y+dy[i];
            if(!Over(xx,yy)) continue;//超出边界
            if(vis[xx][yy]||Map[x][y]!=Map[xx][yy]) continue;//颜色或已经访问不同
            if(!Judge1(xx,yy)) continue;//如果不在同一个三色连通块内
            q.push(mp(xx,yy));vis[xx][yy]=1;//标记
        }
//        Update(x,y,Spe[x][y]);
    }
    return res;
}
```

下一个就是 $\operatorname{Update}$ 了。

作用：释放有特殊技能的方块，并消除。

```cpp
inline void Update1(int x,int y){//同一行
    for(int j=1;j<=m;++j){
//        Update(x,j,Spe[x][j]);
        vis[x][j]=1;
    }
}
inline void Update2(int x,int y){//同一列
    for(int i=1;i<=n;++i){
//        Update(i,y,Spe[i][y]);
        vis[i][y]=1;
    }
}
inline void Update3(int x,int y){//同一行和同一列
    for(int j=1;j<=m;++j){
//        Update(x,j,Spe[x][j]);
        vis[x][j]=1;
    }
    for(int i=1;i<=n;++i){
//        Update(i,y,Spe[i][y]);
        vis[i][y]=1;
    }
}
inline void Update4(int x,int y){//3*3正方形
    for(int i=x-1;i<=x+1;++i){
        for(int j=y-1;j<=y+1;++j){
            if(!Over(i,j)) continue;
//            Update(i,j,Spe[i][j]);
            vis[i][j]=1;
        }
    }
}
inline void Update5(int x,int y){//5*5正方形
    for(int i=x-2;i<=x+2;++i){
        for(int j=y-2;j<=y+2;++j){
            if(!Over(i,j)) continue;
//            Update(i,j,Spe[i][j]);
            vis[i][j]=1;
        }
    }
}
inline void Update6(int x,int y){//所有相同颜色
    for(int i=1;i<=n;++i){
        for(int j=1;j<=m;++j){
            if(Map[i][j]==Map[x][y]){
//                Update(i,j,Spe[i][j]);
                vis[i][j]=1;
            }
        }
    }
}
inline void Update(int x,int y,int op){
//    if(vis[x][y]) return;
    switch(op){
        case 0:{
            break;
        }
        case 1:{
            Update1(x,y);
            break;
        }
        case 2:{
            Update2(x,y);
            break;
        }
        case 3:{
            Update3(x,y);
            break;
        }
        case 4:{
            Update4(x,y);
            break;
        }
        case 5:{
            Update5(x,y);
            break;
        }
        case 6:{
            Update6(x,y);
            break;
        }
    }
    Spe[x][y]=0;//更新完了就清零
}
```

还有 $\operatorname{Drop}$。

作用：方块下落。

没啥好说的，直接模拟就行。~~这不就是大模拟吗。~~

```cpp
inline void Drop(){//下落
    for(int j=1;j<=m;++j){
        for(int i=n-1;i>=1;--i){
            int now=i;
            while(now<n&&Map[now+1][j]==0&&Map[now][j]!=0){//模拟空节点
                swap(Map[now+1][j],Map[now][j]);//交换
                swap(Spe[now+1][j],Spe[now][j]);
                ++now;
            }

        }
    }
}
```

然后每 $5$ 轮统计牌型奖分。

由于我们已经预处理好了主颜色，最多只有 $2^5=32$ 种可能，直接 $\operatorname{dfs}$ 枚举排列即可。

```cpp
if(Now%5==0){//每 5 轮统计一次
    ans+=1ll*Clac();
    MaCol.clear();
}
```

$\operatorname{Clac}$ 和 $\operatorname{dfs}$ 函数：

```cpp
inline void dfs(int x){//枚举全排列
    if(x==5){
        res=max(res,clac());
        for(int i=1;i<=5;++i){//注意：一定要存 c 数组！不然排序后 c 数组会改变！！3h 的教训 
            c[i]=r[i];
        }
        return;
    }
    if(MaCol[x].first!=-1){
        c[++tot]=MaCol[x].first;
        dfs(x+1);
        --tot;
    }
    if(MaCol[x].second!=-1){
        c[++tot]=MaCol[x].second;
        dfs(x+1);
        --tot;
    }
}
inline int Clac(){//求最大牌型值
    res=-1;
    dfs(0);
    return res;
}
```

统计牌型时，先把所有不同的牌丢进 `vector` 里，然后统计开一个桶，统计每一个数出现几次。

讨论 `vector` 元素容量：

1. 容量为 $1$：$5$ 个相同，凑成五条。

2. 容量为 $2$：讨论：
   
   - 若有相同的 $4$ 个元素，凑成四条。
   
   - 否则是葫芦。

3. 容量为 $3$：讨论：
   
   - 若有相同的 $3$ 个元素，凑成三条。
   
   - 否则是两对。

4. 容量为 $4$，凑成一对。

5. 容量为 $5$，凑成高牌。

```cpp
inline int clac(){
    for(int i=1;i<=5;++i){//存 c 数组
        r[i]=c[i];
    }
    sort(c+1,c+6);//排序
    map<int,int>p;
    vector<int>q;
    for(int i=1;i<=5;++i){//用桶统计
        ++p[c[i]];
    }
    for(int i=1;i<=5;++i){//将没有压入过的压入vector
        if(p[c[i]]<=5){
            q.push_back(p[c[i]]);
            p[c[i]]+=5;
        }
    }
    for(int i=1;i<=5;++i){
        if(p[c[i]]>5){
            p[c[i]]-=5;
        }
    }
    //枚举vector的容量
    if(q.size()==5){
        return 50+c[5];
    }
    if(q.size()==4){
        for(int i=1;i<=5;++i){
            if(p[c[i]]==2){
                return 100+c[i]*2;
            }
        }
    }
    if(q.size()==3){
        int mx=-1,mn=1e9;
        for(int i=1;i<=5;++i){
            if(p[c[i]]==3){
                return 300+c[i]*3;
            }
            if(p[c[i]]==2){
                mx=max(mx,c[i]);
                mn=min(mn,c[i]);
            }
        }
        return 200+mx*2+mn;
    }
    if(q.size()==2){
        int u=-1,v=-1;
        for(int i=1;i<=5;++i){
            if(p[c[i]]==4){
                return 750+c[i]*5;
            }
            if(p[c[i]]==3){
                u=c[i];
            }
            if(p[c[i]]==2){
                v=c[i];
            }
        }
        return 500+u*3+v;
    }
    if(q.size()==1){
        return 1000+c[1]*10;
    }
    return 114514;//不返回会报错
}
```

终局奖分直接统计就行。

```cpp
if(!Flg){
    ans+=1000;
}
if(Chk()){
    ans+=10000;
}
```

没了？

没了。

完整代码：

```cpp
//CowHorse
#include<bits/stdc++.h>
using namespace std;

//----------Set----------

//Define.
#define pb push_back
#define mp make_pair
#define fi first
#define se second

//Typedef.
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
typedef unsigned int ui;
typedef pair<int,int> pii;
typedef pair<ll,ll> pll;
typedef vector<int> vi;
typedef vector<ll> vl;
typedef vector<pii> vpii;
typedef vector<pll> vpll;
typedef map<int,int> mii;
typedef map<int,bool> mib;
typedef map<string,int> msi;
typedef map<string,bool> msb;
typedef map<pii,pii> mpp;

//Const.
const int maxn=55;
const int maxm=1e5+5;
const ll inf=0x3f3f3f3f;
const int mod=998244353;
const ld eps=1e-6;
const ld dl=0.9969;
const int dx[]={-1,0,1,0};
const int dy[]={0,1,0,-1};

//----------Finished----------
int n,m,k,Q,Now;ll ans;
vector<pair<int,int> >MaCol;
bool vis[maxn][maxn];
int Map[maxn][maxn],Spe[maxn][maxn];
inline int sqr(int x){
    return x*x;
}
inline void input(){
    scanf("%d%d%d%d",&n,&m,&k,&Q);
    for(int i=1;i<=n;++i){
        for(int j=1;j<=m;++j){
            scanf("%d",&Map[i][j]);
        }
    }
    for(int i=1;i<=n;++i){
        for(int j=1;j<=m;++j){
            scanf("%d",&Spe[i][j]);
        }
    }
}
inline int Dist(int sx,int sy,int ex,int ey){
    return abs(sx-ex)+abs(sy-ey);
}
inline bool Judge(){
    for(int i=1;i<n-1;++i){
        for(int j=1;j<=m;++j){
            if(Map[i][j]==Map[i+1][j]&&Map[i][j]==Map[i+2][j]&&Map[i][j]!=0){
                return 1;
            }
        }
    }
    for(int i=1;i<=n;++i){
        for(int j=1;j<m-1;++j){
            if(Map[i][j]==Map[i][j+1]&&Map[i][j]==Map[i][j+2]&&Map[i][j]!=0){
                return 1;
            }
        }
    }
    return 0;
}
inline bool Over(int x,int y){
    return (x>=1&&x<=n&&y>=1&&y<=m);
}
inline bool Same(int x,int y,int dx,int dy){
//    printf("%d %d %d %d\n",x,y,x+dx,y+dy);
    if(!Over(x+dx,y+dy)||!Over(x,y)) return 0;
    return Map[x][y]==Map[x+dx][y+dy];
}
inline bool Judge1(int x,int y){
    if(Map[x][y]==0) return 0;
    if(Same(x,y,0,1)&&Same(x,y,0,-1)){
        return 1;
    }
    if(Same(x,y,0,2)&&Same(x,y,0,1)){
        return 1;
    }
    if(Same(x,y,0,-2)&&Same(x,y,0,-1)){
        return 1;
    }
    if(Same(x,y,1,0)&&Same(x,y,-1,0)){
        return 1;
    }
    if(Same(x,y,2,0)&&Same(x,y,1,0)){
        return 1;
    }
    if(Same(x,y,-2,0)&&Same(x,y,-1,0)){
        return 1;
    }
    return 0;
}
inline bool Check(int sx,int sy,int ex,int ey){
    if(!Over(sx,sy)||!Over(ex,ey)) return 0;
    if(Dist(sx,sy,ex,ey)!=1) return 0;
    if(Map[sx][sy]==0||Map[ex][ey]==0) return 0;
    swap(Map[sx][sy],Map[ex][ey]);
    swap(Spe[sx][sy],Spe[ex][ey]);
    bool p=Judge();
    swap(Map[sx][sy],Map[ex][ey]);
    swap(Spe[sx][sy],Spe[ex][ey]);
    return p;
}
inline void Drop(){
    for(int j=1;j<=m;++j){
        for(int i=n-1;i>=1;--i){
            int now=i;
            while(now<n&&Map[now+1][j]==0&&Map[now][j]!=0){
                swap(Map[now+1][j],Map[now][j]);
                swap(Spe[now+1][j],Spe[now][j]);
                ++now;
            }
        }
    }
}
inline void Update(int x,int y,int op);
inline void Update1(int x,int y){
    for(int j=1;j<=m;++j){
//        Update(x,j,Spe[x][j]);
        vis[x][j]=1;
    }
}
inline void Update2(int x,int y){
    for(int i=1;i<=n;++i){
//        Update(i,y,Spe[i][y]);
        vis[i][y]=1;
    }
}
inline void Update3(int x,int y){
    for(int j=1;j<=m;++j){
//        Update(x,j,Spe[x][j]);
        vis[x][j]=1;
    }
    for(int i=1;i<=n;++i){
//        Update(i,y,Spe[i][y]);
        vis[i][y]=1;
    }
}
inline void Update4(int x,int y){
    for(int i=x-1;i<=x+1;++i){
        for(int j=y-1;j<=y+1;++j){
            if(!Over(i,j)) continue;
//            Update(i,j,Spe[i][j]);
            vis[i][j]=1;
        }
    }
}
inline void Update5(int x,int y){
    for(int i=x-2;i<=x+2;++i){
        for(int j=y-2;j<=y+2;++j){
            if(!Over(i,j)) continue;
//            Update(i,j,Spe[i][j]);
            vis[i][j]=1;
        }
    }
}
inline void Update6(int x,int y){
    for(int i=1;i<=n;++i){
        for(int j=1;j<=m;++j){
            if(Map[i][j]==Map[x][y]){
//                Update(i,j,Spe[i][j]);
                vis[i][j]=1;
            }
        }
    }
}
inline void Update(int x,int y,int op){
//    if(vis[x][y]) return;
    switch(op){
        case 0:{
            break;
        }
        case 1:{
            Update1(x,y);
            break;
        }
        case 2:{
            Update2(x,y);
            break;
        }
        case 3:{
            Update3(x,y);
            break;
        }
        case 4:{
            Update4(x,y);
            break;
        }
        case 5:{
            Update5(x,y);
            break;
        }
        case 6:{
            Update6(x,y);
            break;
        }
    }
    Spe[x][y]=0;
}
inline int bfs(int sx,int sy){
    int res=0;
    queue<pair<int,int> >q;
    q.push(mp(sx,sy));vis[sx][sy]=1;
    while(!q.empty()){
        pair<int,int>p=q.front();
        int x=p.first;
        int y=p.second;
        q.pop();++res;
        for(int i=0;i<4;++i){
            int xx=x+dx[i];
            int yy=y+dy[i];
            if(!Over(xx,yy)) continue;
            if(vis[xx][yy]||Map[x][y]!=Map[xx][yy]) continue;
            if(!Judge1(xx,yy)) continue;
            q.push(mp(xx,yy));vis[xx][yy]=1;
        }
//        Update(x,y,Spe[x][y]);
    }
    return res;
}
inline int Remove(int Query,int sx,int sy,int ex,int ey){
    pair<int,int>P;
    memset(vis,0,sizeof(vis));
    if(sx!=-1){
        P=(pair<int,int>)mp(-1,-1);
        swap(Map[sx][sy],Map[ex][ey]);
        swap(Spe[sx][sy],Spe[ex][ey]);
        if(Judge1(sx,sy)){
            if(P.first==-1){
                P.first=Map[sx][sy];
            }
            else{
                P.second=Map[sx][sy];
            }
        }
        if(Judge1(ex,ey)){
            if(P.first==-1){
                P.first=Map[ex][ey];
            }
            else{
                P.second=Map[ex][ey];
            }
        }
        MaCol.push_back(P);
    }
    for(int i=1;i<=n;++i){
        for(int j=1;j<=m;++j){
            if(!vis[i][j]&&Judge1(i,j)){
                ans+=50*sqr(bfs(i,j)-3);
            }
        }
    }
    ll sum=0;
    bool fl=1;
    while(fl==1){
        fl=0;
        for(int i=1;i<=n;++i){
            for(int j=1;j<=m;++j){
                if(vis[i][j]){
                    fl=1;
                    Update(i,j,Spe[i][j]);
                    sum+=1ll*Map[i][j];
                    Map[i][j]=0;Spe[i][j]=0;
                    vis[i][j]=0;
                }
            }
        }
    }
    ans+=1ll*Query*sum;
    Drop();
    int res=0;
    if(Judge()){
        res=Remove(Query+1,-1,-1,-1,-1);
    }
    return res+1;
}
int res;
int c[7],tot,r[7];
inline int clac(){
    for(int i=1;i<=5;++i){
        r[i]=c[i];
    }
    sort(c+1,c+6);
    map<int,int>p;
    vector<int>q;
    for(int i=1;i<=5;++i){
        ++p[c[i]];
    }
    for(int i=1;i<=5;++i){
        if(p[c[i]]<=5){
            q.push_back(p[c[i]]);
            p[c[i]]+=5;
        }
    }
    for(int i=1;i<=5;++i){
        if(p[c[i]]>5){
            p[c[i]]-=5;
        }
    }
    if(q.size()==5){
        return 50+c[5];
    }
    if(q.size()==4){
        for(int i=1;i<=5;++i){
            if(p[c[i]]==2){
                return 100+c[i]*2;
            }
        }
    }
    if(q.size()==3){
        int mx=-1,mn=1e9;
        for(int i=1;i<=5;++i){
            if(p[c[i]]==3){
                return 300+c[i]*3;
            }
            if(p[c[i]]==2){
                mx=max(mx,c[i]);
                mn=min(mn,c[i]);
            }
        }
        return 200+mx*2+mn;
    }
    if(q.size()==2){
        int u=-1,v=-1;
        for(int i=1;i<=5;++i){
            if(p[c[i]]==4){
                return 750+c[i]*5;
            }
            if(p[c[i]]==3){
                u=c[i];
            }
            if(p[c[i]]==2){
                v=c[i];
            }
        }
        return 500+u*3+v;
    }
    if(q.size()==1){
        return 1000+c[1]*10;
    }
    return 114514;
}
inline void dfs(int x){
    if(x==5){
        res=max(res,clac());
        for(int i=1;i<=5;++i){
            c[i]=r[i];
        }
        return;
    }
    if(MaCol[x].first!=-1){
        c[++tot]=MaCol[x].first;
        dfs(x+1);
        --tot;
    }
    if(MaCol[x].second!=-1){
        c[++tot]=MaCol[x].second;
        dfs(x+1);
        --tot;
    }
}
inline int Clac(){
    res=-1;
    dfs(0);
    return res;
}
inline bool Chk(){
    for(int i=1;i<=n;++i){
        for(int j=1;j<=m;++j){
            if(Map[i][j]!=0){
                return 0;
            }
        }
    }
    return 1;
}
bool Flg;
inline void Debug(){
    putchar('\n');
    for(int i=1;i<=n;++i){
        for(int j=1;j<=m;++j){
            printf("%d%c",Map[i][j]," \n"[j==m]);
        }
    }
    putchar('\n');
//    for(int i=1;i<=n;++i){
//        for(int j=1;j<=m;++j){
//            printf("%d%c",Spe[i][j]," \n"[j==m]);
//        }
//    }
}
inline void Playing(){
    for(int q=1;q<=Q;++q){
        int sx,sy,ex,ey;
        scanf("%d%d%d%d",&sx,&sy,&ex,&ey);
        if(!Check(sx,sy,ex,ey)){
            Flg=1;
            continue;
        }
        ++Now;
        ans+=80ll*sqr(Remove(1,sx,sy,ex,ey)-1);
//        printf("%d\n",ans);
        if(Now%5==0){
//            for(int i=0;i<5;++i){
//                printf("%d %d\n",MaCol[i].first,MaCol[i].second);
//            }
            ans+=1ll*Clac();
            MaCol.clear();
        }
//        printf("C%d\n",ans);
//        printf("%lld\n",ans);
//        Debug();
    }
    if(!Flg){
        ans+=1000;
    }
    if(Chk()){
        ans+=10000;
    }
    printf("%lld",ans);
}
inline void solve(){
    input();
    Playing();
}
signed main(){
    int T=1;
    for(;T;--T) solve();
    return 0;
}
```
