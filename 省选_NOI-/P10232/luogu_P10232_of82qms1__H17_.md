## 前言

别写这个题，这是个大模拟卡时间卡空间题。

## 题目分析

注意到我们只有关键的点（我这里把转方向的和提问的点都当作关键点了）有作用，同时按照不同方向可以拆开。观察新图的性质，发现关键点形成了一大堆简单环（也有自环）——每个点会唯一指向一个点，这个被指的点也一定不会被别的点指。

考虑把环内的贡献通过前缀和处理出来，然后快速回答询问即可。

时间复杂度 $O((k+q)\log(k+q))$，不要使用 `map`，尽量用数组或 `gp_hash_table,cc_hash_table` 代替（这两个可以试试哪个快）。

## 代码

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
//#define int long long
#define ALL(x) x.begin(),x.end()
#define getchar getchar_unlocked
#define putchar putchar_unlocked
using namespace std;
using namespace __gnu_pbds;
constexpr int N=2.8e6+1,L=1e6+1,Inf=0x3f3f3f3f;
__inline void read(int&x){
    x=0;
    char ch=getchar();
    while(!isdigit(ch))
        ch=getchar();
    while(isdigit(ch))
        x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
    return;
}
__inline void write(int val){
    if(val<0){
        putchar('-');
        return write(-val);
    }
    if(val>=10)
        write(val/10);
    putchar((val%10)^48);
    return;
}
__inline void writeln(int x){
	write(x);
	putchar('\n');
	return;
}
__inline void read(char&ch){
    do ch=getchar();
    while(ch!='L'&&ch!='R');
    return;
}
int n,m,k,q,ctot,vis[N],pos[N],nxt[N],val[N],ptot;
vector<tuple<int,int,int,int> >queries;
vector<int>col[N],row[N];
gp_hash_table<long long,int>pts;
vector<int>cycle[N];
__inline long long get_val(int x,int y,int dir){
    return(((x-1ll)*m+y-1)*4+dir+1);
}
__inline int get_id(int x,int y,int dir){
    return pts[get_val(x,y,dir)];
}
void dfs(int x,int color){
    cycle[color].push_back(bool(val[x]));
    vis[x]=color,pos[x]=cycle[color].size()-1;
    if(!vis[nxt[x]])
        dfs(nxt[x],color);
    return;
}
int qval(int x,int l,int r){
    if(l==r)
        return 0;
    l=(l+1)%cycle[x].size();
    if(l<=r)
        return cycle[x][l]-cycle[x][r];
    else
        return cycle[x][l]+(cycle[x][0]-cycle[x][r]);
}
signed main(){
    read(n),read(m),read(k);
    for(int i=1,x,y;i<=k;i++){
        char op;
        read(x),read(y),read(op);
        pts[get_val(x,y,0)]=(++ptot),
        pts[get_val(x,y,1)]=(++ptot),
        pts[get_val(x,y,2)]=(++ptot),
        pts[get_val(x,y,3)]=(++ptot);
        val[ptot]=val[ptot-1]=val[ptot-2]=val[ptot-3]=(op=='R'?1:-1);
        row[x].push_back(y),col[y].push_back(x);
    }
    read(q);
    for(int i=1,a,b,c,d;i<=q;i++){
        read(a),read(b),read(c),read(d);
        for(int j=0;j<4;j++){
            if(!pts[get_val(a,b,j)])
                pts[get_val(a,b,j)]=(++ptot);
            if(!pts[get_val(c,d,j)])
                pts[get_val(c,d,j)]=(++ptot);
        }
        row[a].push_back(b),row[c].push_back(d),
        col[b].push_back(a),col[d].push_back(c);
        queries.push_back(make_tuple(a,b,c,d));
    }
    for(int x=0;x<L;x++){
        auto&ys=row[x];
        sort(ALL(ys)),ys.erase(unique(ALL(ys)),ys.end());
        for(int i=0,y,ny;i<ys.size();i++){
            y=ys[i],ny=ys[(i+1)%ys.size()];
            nxt[get_id(x,y,2)]=get_id(x,ny,(2+val[get_id(x,ny,0)])%4),
            nxt[get_id(x,ny,0)]=get_id(x,y,(4+val[get_id(x,y,0)])%4);
        }
    }
    for(int y=0;y<L;y++){
        auto&xs=col[y];
        sort(ALL(xs)),xs.erase(unique(ALL(xs)),xs.end());
        for(int i=0,x,nx;i<xs.size();i++){
            x=xs[i],nx=xs[(i+1)%xs.size()];
            nxt[get_id(x,y,3)]=get_id(nx,y,(3+val[get_id(nx,y,0)])%4),
            nxt[get_id(nx,y,1)]=get_id(x,y,(1+val[get_id(x,y,0)])%4);
        }
    }
    for(int i=1;i<=ptot;i++)
        if(!vis[i])
            dfs(i,(++ctot));
    for(int i=1;i<=ctot;i++)
        for(int j=cycle[i].size()-2;j>=0;j--)
            cycle[i][j]+=cycle[i][j+1];
    for(auto[a,b,c,d]:queries){
        int ans=Inf,u,v;
        if(a==c&&b==d){
            writeln(0);
            continue;
        }
        for(int i=0;i<4;i++)
            for(int j=0;j<4;j++){
                u=get_id(a,b,i),v=get_id(c,d,j);
                if(vis[u]!=vis[v])
                    continue;
                ans=min(ans,qval(vis[u],pos[u],pos[v]));
            }
        writeln(ans==Inf?-1:ans);
    }
    return 0;
}
```
