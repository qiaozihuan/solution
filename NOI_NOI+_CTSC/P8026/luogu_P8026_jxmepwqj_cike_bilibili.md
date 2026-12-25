题意很简单，就是在 $d$ 张图中动态加边，求所有二元组 $(i,j)$ 中满足 $i,j$ 在每一张图中都联通的二元组数量。

首先看到只有动态加边，考虑用并查集维护连通性，那么两个点在一张图中联通当且仅当它们在对应的并查集中根相同，因此，我们只需要将所有图中的根 hash 下来，用 map 维护就行了。

具体合并时，我们使用启发式合并，那么每个点被合并的次数就在 $\log$ 级别，一边合并一边处理变化量即可。

注意二元组是有序的，答案要乘二。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long
using namespace std;
inline int read(){
    int ans=0,w=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
       if(ch=='-')w=-1;
       ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
       ans=(ans<<1)+(ans<<3)+ch-'0';
       ch=getchar();
    }
    return w*ans;
}
int D,n,m;
int fa[205][5005];
int sz[205][5005];
ull p[5005];
ull base=1145141;
ull h[5005];
int zx[205][5005];
vector<int>e[205][5005];
void init(){
    for(int i=1;i<=D;i++){
        for(int j=1;j<=n;j++){
            fa[i][j]=j;
            zx[i][j]=j;
            sz[i][j]=1;
        }
    }
}
int find(int d,int x){
    if(fa[d][x]!=x)return find(d,fa[d][x]);
    return x;
}
unordered_map<ull,int>t;
ll ans=0;
void change(int d,int x,int y){//将以x为根的并查集修改为y
    t[h[x]]--;
    ans-=t[h[x]];
    h[x]-=p[d]*zx[d][x];
    zx[d][x]=y;
    h[x]+=p[d]*zx[d][x];
    ans+=t[h[x]];
    t[h[x]]++;
    
    for(int i:e[d][x])change(d,i,y);
}
void Union(int d,int x,int y){
    int rt_x=find(d,x),rt_y=find(d,y);
    if(rt_x==rt_y)return;
    if(sz[d][rt_x]>sz[d][rt_y]){
        fa[d][rt_y]=rt_x;
        e[d][rt_x].push_back(rt_y);
        sz[d][rt_x]+=sz[d][rt_y];
        change(d,rt_y,rt_x);
    }else{
        fa[d][rt_x]=rt_y;
        e[d][rt_y].push_back(rt_x);
        sz[d][rt_y]+=sz[d][rt_x];
        change(d,rt_x,rt_y);
    }
}
int main(){
    D=read(),n=read(),m=read();
    p[0]=1;
    for(int i=1;i<=5000;i++)p[i]=p[i-1]*base;
    init();
    for(int i=1;i<=n;i++){
        for(int j=1;j<=D;j++)h[i]+=p[j]*zx[j][i];
        t[h[i]]++;
    }
    
    while(m--){
        int x=read(),y=read(),d=read();
        Union(d,x,y);
        cout<<2*ans+n<<'\n';
    }
}
/*
就是把每张图的并查集祖先当做序列hash起来，联通等价于hash值等
*/
```
