这是一篇李超树题解。

约定：$fa_x$ 表示 $x$ 的祖先集合，$s_x$ 表示 $x$ 到根节点的边权和。

看到题目，很显然有一个朴素的 dp 想法：

定义 $f_i$ 表示 $i$ 号点抵达首都的最小代价，则转移为：

$$f_i \gets \min_{j \in fa_i} \{f_j + P_i \times (s_i-s_j) + Q_i\}.$$

这个式子显然是斜率优化的形式，重写一下：

$$f_i \gets \min_{j \in fa_i} \{-s_j \times P_i + f_j + P_i \times s_i + Q_i\}.$$

令 $k=-s_j$，$b=f_j$，$x=P_i$，则有：

$$f_i \gets \min_{j \in fa_i} \{k \times x + b + P_i \times s_i + Q_i\}.$$

考虑按 DFS 顺序转移答案，那么我们就是要支持插入直线、查询最小值以及回退到父亲节点三个操作。

前两个操作可以使用李超线段树快速维护，但注意到李超树不支持回退操作，这里我们考虑类比可持久化线段树的思想，对李超树进行动态开点，每插入一条直线就在原来的线段树基础上复制节点并进行修改。~~可持久化李超树。~~

这样的空间复杂度是 $\mathcal{O}(n\log V)$ 的，大概是 $700$ 多 MB，无法通过本题。但是我们注意到当 DFS 一颗子树完成之后，为了维护子树中新增直线所新开的节点都没有用了，所以这些节点可以直接删除。加入这个优化后空间被压缩到了大约 $300$ MB，可以通过本题。

### code

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
using namespace std;
using pii=pair<int,int>;
using ll=long long;
const int maxn=1e6+5,INF=INT_MAX;
int n,rt[maxn],tot,ch[maxn*32][2],p[maxn],q[maxn];
ll s[maxn],f[maxn];
vector<pii> G[maxn];
struct line{
    ll k,b;
    inline ll calc(int x){return k*x+b;}
}tree[maxn*32];
inline int read(){
	int ret=0,f=1;
	char c=getchar();
	while(!isdigit(c)){if(c=='-')f=-f;c=getchar();}
	while(isdigit(c)){ret=ret*10+c-'0';c=getchar();}
	return ret*f;
}
inline int newnode(int k){ch[++tot][0]=ch[k][0],ch[tot][1]=ch[k][1],tree[tot]=tree[k];return tot;}
inline void update(int &k,int L,int R,line now){
    k=newnode(k);if(!tree[k].k&&!tree[k].b)return tree[k]=now,void();
    int mid=L+R>>1;
    ll La=tree[k].calc(L),Ra=tree[k].calc(R);
    ll Lb=now.calc(L),Rb=now.calc(R);
    if(La>Lb&&Ra>Rb)return tree[k]=now,void();
    if(La<=Lb&&Ra<=Rb)return;
    if(tree[k].k<now.k){ 
        if(tree[k].calc(mid)<now.calc(mid))update(ch[k][0],L,mid,now);
        else update(ch[k][1],mid+1,R,tree[k]),tree[k]=now;
    }else{
        if(tree[k].calc(mid)<now.calc(mid))update(ch[k][1],mid+1,R,now);
        else update(ch[k][0],L,mid,tree[k]),tree[k]=now;
    }
}
inline ll query(int k,int L,int R,int x){
    if(L==R)return tree[k].calc(x);
    int mid=L+R>>1;
    if(x<=mid)return min(tree[k].calc(x),query(ch[k][0],L,mid,x));
    else return min(tree[k].calc(x),query(ch[k][1],mid+1,R,x));
}
inline void DFS(int x){
    update(rt[x],0,INF,{-s[x],f[x]});int now=tot;
    for(auto to:G[x]){
        s[to.fi]=s[x]+to.se;
        f[to.fi]=query(rt[x],0,INF,p[to.fi])+p[to.fi]*s[to.fi]+q[to.fi];
        rt[to.fi]=rt[x],DFS(to.fi),tot=now;
    }
}
signed main(){
    n=read();
    for(int i=2;i<=n;i++){
        int f=read(),w=read();p[i]=read(),q[i]=read();
        G[f].emplace_back(i,w);
    }
    DFS(1);
    for(int i=2;i<=n;i++)printf("%lld\n",f[i]);
	return 0;
}
```
