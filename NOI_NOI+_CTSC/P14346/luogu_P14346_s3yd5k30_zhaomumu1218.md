[我的博客](https://www.cnblogs.com/Link-Cut-Trees/p/19725829)   
观察数据发现有 $E_1=1$ 和 $E_1=2$ 的数据。
那么分类讨论
1. 当选的节点数量为 $1$ 时：   
	直接枚举选定的点，然后计算。
2. 当选的节点数量为 $2$ 时：   
	设只选 $u$ 时的答案为 $z_u$，则选两个点 $u_1,u_2$ 的代价为 $\frac{z_{u_1}+z_{u_2}+dis(u_1,u_2)}2$，其中 $dis(u,v)$ 表示 $u$ 和 $v$ 之间的边权和（正 + 反）
3. 当选定的节点数量大于 $2$ 时：   
	猜测：选 $i+1$ 个（$i>1$）的点中一定有 $i$ 个是选 $i$ 个点时需要选的。   
	感性理解：假设从选 $i$ 个到选 $i+1$ 个抛弃了某些点，那么那些点的贡献是没有把祂们替换下来的点的贡献大的，所以在选 $i$ 个点时也不应该选祂们。   
	先求出只选两个点的答案，然后把选的两个点中间的路径删掉，合成一个点，另祂为根，现在这棵树上的边权是祂到祂儿子的代价。现在每次要在这棵新的树上选一个点，祂到根的路径权值和最大，将祂到根的路径上的边权赋值为 $0$。   
	考虑将树长链剖分，每条长链带上祂到父亲的边，排个序，按顺序取。   
要开 `long long`。
### 代码
写的很丑，勿喷。
```
/*
Luogu P14346 [JOISC 2019] 指定城市 / Designated Cities
2026-03-16
*/
#include<bits/stdc++.h>
using namespace std;
namespace IO{
    template<typename T>
    inline void read(T&x){
        x=0;char c=getchar();bool f=0;
        while(!isdigit(c)) c=='-'?f=1:0,c=getchar();
        while(isdigit(c)) x=x*10+c-'0',c=getchar();
        f?x=-x:0;
    }
    template<typename T>
    inline void write(T x){
        if(x==0){putchar('0');return ;}
        x<0?x=-x,putchar('-'):0;short st[50],top=0;
        while(x) st[++top]=x%10,x/=10;
        while(top) putchar(st[top--]+'0');
    }
    inline void read(char&c){c=getchar();while(isspace(c)) c=getchar();}
    inline void write(char c){putchar(c);}
    inline void read(string&s){s.clear();char c;read(c);while(!isspace(c)&&~c) s+=c,c=getchar();}
    inline void write(string s){for(int i=0,len=s.size();i<len;i++) putchar(s[i]);}
    template<typename T>inline void write(T*x){while(*x) putchar(*(x++));}
    template<typename T,typename...T2> inline void read(T&x,T2&...y){read(x),read(y...);}
    template<typename T,typename...T2> inline void write(const T x,const T2...y){write(x),putchar(' '),write(y...),sizeof...(y)==1?putchar('\n'):0;}
}using namespace IO;
#define ll long long
const int maxn=200010;
int n;
ll ans[maxn],h;
struct EDGE{int u,v,c,d;}edge[maxn];
vector<tuple<int,int,int>>ot_e[maxn];
vector<pair<int,int>>nt_e[maxn];
int u1,u2,father[maxn],real_deep[maxn];
ll sum,zj,ot_deep[maxn],o_ans[maxn],dis[maxn];
int change[maxn],long_son[maxn],fa_val[maxn];
ll lenth[maxn],max_deep[maxn];
bool vis[maxn];
void ot_dfs(int u,int fa=0){
    real_deep[u]=real_deep[fa]+1;
    father[u]=fa;
    for(auto[v,c,d]:ot_e[u]){
        if(v==fa) continue;
        ot_deep[v]=ot_deep[u]-d+c;
        sum+=d;
        ot_dfs(v,u);
    }
}
void dfs_for_zj(int u,int fa=0){
    for(auto[v,c,d]:ot_e[u]){
        if(v==fa) continue;
        dis[v]=dis[u]+c+d;
        dfs_for_zj(v,u);
    }
}
void get_zj(){
    dis[1]=0;dfs_for_zj(1);
    for(int i=1;i<=n;i++) if(dis[i]+o_ans[i]>dis[u1]+o_ans[u1]) u1=i;
    dis[u1]=0;dfs_for_zj(u1);
    for(int i=1;i<=n;i++) if(dis[i]+o_ans[i]>dis[u2]+o_ans[u2]) u2=i;
    zj=dis[u2]+o_ans[u1]+o_ans[u2];
}
void ot_build(){
    for(int i=1;i<n;i++){
        int u,v,c,d;read(u,v,c,d);
        edge[i]={u,v,c,d};h+=c+d;
        ot_e[u].push_back({v,c,d});
        ot_e[v].push_back({u,d,c});
    }
    ot_dfs(1);
    ans[1]=0;
    for(int i=1;i<=n;i++) ans[1]=max(ans[1],o_ans[i]=sum+ot_deep[i]);
    get_zj();
    ans[2]=h-zj/2;
    ans[1]=h-ans[1];
}
void dfs_on_new_tree(int u,int fa=0){
    for(auto[v,c,d]:ot_e[u]){
        if(v==fa||vis[v]) continue;
        nt_e[change[u]].push_back({change[v],c});
        fa_val[change[v]]=c;
        dfs_on_new_tree(v,u);
        max_deep[change[u]]=max(max_deep[change[u]],max_deep[change[v]]+c);
        if(max_deep[change[v]]+c>max_deep[long_son[change[u]]]+fa_val[long_son[change[u]]]) long_son[change[u]]=change[v];
    }
}
void dfs_on_new_tree2(int u,int top,int fa=0){
    if(long_son[u]){
        dfs_on_new_tree2(long_son[u],top,u);
        lenth[top]+=fa_val[long_son[u]];
    }
    for(auto[v,z]:nt_e[u]){
        if(v==fa||v==long_son[u]) continue;
        dfs_on_new_tree2(v,v,u);
        lenth[v]+=z;
    }
}
void build_new_tree(){
    while(u1!=u2){
        if(real_deep[u1]<real_deep[u2]) swap(u1,u2);
        vis[u1]=vis[u2]=1;
        u1=father[u1];
    }
    for(int i=1;i<=n;i++) change[i]=i;
    for(int i=1;i<=n;i++) if(vis[i]) change[i]=u1;
    for(int i=1;i<=n;i++) if(vis[i]) dfs_on_new_tree(i);
    dfs_on_new_tree2(u1,u1);
    sort(lenth+1,lenth+1+n,[](ll a,ll b){return a>b;});
    int w=1;
    for(int i=3;i<=n;i++) ans[i]=ans[i-1]-lenth[w++];
}
signed main(){
    read(n);
    ot_build();
    build_new_tree();
    int q;read(q);
    for(int i=1;i<=q;i++){
        int x;read(x);
        write(ans[x]),write("\n");
    }
    return 0;
}
```
