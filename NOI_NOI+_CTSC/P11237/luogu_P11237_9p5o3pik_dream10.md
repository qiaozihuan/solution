## Hint

看完所有部分分，链和菊花，$V1\leq V2$，路径长度小，分别有什么用意？

## Solution

### Step 1

首先，观察到警察一定向小偷方向走，小偷一定走简单路径，那么枚举这个简单路径即可做到 $O(nQ)$。具体地，到 $path(P,T)$ 上一点，然后到最深的叶子，进行 dfs 即可。

### Step 2

需要更为定量的表示，设小偷从 $T$ 到达 $X$，设 $X$ 出发到达最深的叶子深度有 $mx[X]$，设 $d1[X]=dist(P,X),d2[X]=dist(T,X)$。

简单的分讨：

- 在 $X$ 处警察没有追到
- 要么走到底等着被抓
- 要么走的时候被追到

前者的上界是 

$$\frac{d1[X]+mx[X]}{V1} \qquad(1)$$

后者在 $V1>V2$ 时上界是 

$$\frac{d1[X]}{V1}+(\frac{d1[X]}{V1}-\frac{d2[X]}{V2})\frac{V2}{V1-V2}=\frac{d1[X]-d2[X]}{V1-V2}\qquad(2)$$

在其他情况是 $\infty$。

还需要满足 

$$\frac{d1[X]}{V1}>\frac{d2[X]}{V2} \qquad(3)$$

两者取 $\min$。

### Step 3

如果枚举 $X$ 是路径上的一个点，然后一个个判断是可以得到分的。但是需要得到
一个点向外最深的叶子，这个可以通过换根 dp 得到，然后枚举 $P\rightarrow LCA(P,T)\rightarrow T$，上的点，$LCA(P,T)$ 要去掉两个子树，还要加上上面的外子树。使用倍增等你喜欢的数据结构维护。

### Step 4

但是如果路径长怎么办，我们先考虑 $V1\leq V2$。

对于 $(3)$ 式，发现满足这个式子的点是 $path(P,T)$ 上从 $T$ 开始的一段路径。可以使用数据结构找到。

对于 $(1)$ 式，可以使用数据结构维护最值。

这里的数据结构使用树上倍增。

### Step 5

如果将 $(2)$ 式加入，数据结构是没法维护的。（如果真的有这种科技，请务必要联系笔者，或者在评论区介绍。）

那么发现一下 $(2)$ 式的性质，发现在路径上，这个式子是单调的，但是是随着 $(1)$ 的增加而减少。考虑到最后答案是取 $\min$，那么有用的点只有中间相交的 $O(1)$ 个点。

那使用数据结构找到相交的位置，判断一下，注意同时考虑 $(3)$ 的限制。

这里的数据结构还是使用树上倍增。

### Step 6

笔者调试了很久，附上代码供对拍+参考。

```
#include<bits/stdc++.h>
using namespace std;
std::vector<std::array<long long, 2>> police_thief(std::vector<int> A, std::vector<int> B, std::vector<int> D, std::vector<int> P, std::vector<int> V1, std::vector<int> T, std::vector<int> V2);
template<typename T>
void read(T &a){
    #define gc getchar()
    char c;a=0;int f=1;
    while(!isdigit(c=gc))if(c=='-')f=-1;
    do a=a*10+c-'0';
    while(isdigit(c=gc));
    a*=f;
}
template<typename T>
void write(T a){
    if(a<0)putchar('-'),a=-a;
    if(a>=10)write(a/10);
    putchar('0'+a%10);
}
char GC(){
    char c=getchar();
    while(c<=32)c=getchar();
    return c;
}
template<typename T>
void chmin(T &x,T y){if(x>y)x=y;}
template<typename T>
void chmax(T &x,T y){if(x<y)x=y;}
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
typedef unsigned int ui;
typedef pair<int,int> PII;
typedef pair<ll,int> PLI;

typedef long long ll;
const int MAXN=200010;
struct Edge{
    int ne,to,val;
}e[MAXN<<1];int eid;
int h[MAXN];
void add_edge(int x,int y,int z){
    e[eid].val=z;e[eid].ne=h[x];e[eid].to=y;h[x]=eid++;
}
int n,Q,s,t;
ll v1,v2;
struct Frac{
    ll p,q;
    Frac(){}
    Frac(ll p,ll q):p(p),q(q){
    }
    Frac operator+(const Frac B){
        return Frac(p*B.q+B.p*q,q*B.q);
    }
    Frac operator-(const Frac B){
        return Frac(p*B.q-B.p*q,q*B.q);
    }
    Frac operator*(const Frac B){
        return Frac(p*B.p,q*B.q);
    }
};
typedef __int128 lll;
bool operator < (const Frac A,const Frac B){
    return (lll)A.p*B.q<(lll)B.p*A.q;
}
bool operator <= (const Frac A,const Frac B){
    return (lll)A.p*B.q<=(lll)B.p*A.q;
}
bool operator > (const Frac A,const Frac B){
    return (lll)A.p*B.q>(lll)B.p*A.q;
}
bool operator >= (const Frac A,const Frac B){
    return (lll)A.p*B.q>=(lll)B.p*A.q;
}
Frac ans;
pair<ll,int> mx[MAXN][3];//每个子树往下最深的路径没有就是(0,-1)
ll mxf[MAXN];
ll Dep[MAXN];int dep[MAXN];
int dfn[MAXN],dfc,siz[MAXN];
int fa[17][MAXN],lg[MAXN];
ll f[17][MAXN],g[17][MAXN];//f:Dep[fa]+mx[fa] g:-Dep[fa]+mx[fa]
void dfs(int x){
    for(int i=1;i<=lg[dep[x]];++i)
        fa[i][x]=fa[i-1][fa[i-1][x]];
    mx[x][0]=mx[x][1]=mx[x][2]={0,-1};
    dfn[x]=++dfc;siz[x]=1;
    for(int i=h[x];~i;i=e[i].ne){
        int y=e[i].to;
        if(y==fa[0][x])continue;
        fa[0][y]=x;
        dep[y]=dep[x]+1;
        Dep[y]=Dep[x]+e[i].val;
        dfs(y);
        for(int j=0;j<3;++j)
            if(e[i].val+mx[y][0].first>mx[x][j].first){
                for(int k=2;k>j;--k)swap(mx[x][k],mx[x][k-1]);
                mx[x][j]={mx[y][0].first+e[i].val,y};
                break;
            }
        siz[x]+=siz[y];
    }
}
void dfs2(int x){
    if(dep[x]>0)f[0][x]=(mx[fa[0][x]][0].second==x?mx[fa[0][x]][1].first:mx[fa[0][x]][0].first)+Dep[fa[0][x]];
    for(int i=1;i<=lg[dep[x]];++i)
        f[i][x]=max(f[i-1][x],f[i-1][fa[i-1][x]]);
    if(dep[x]>0)g[0][x]=(mx[fa[0][x]][0].second==x?mx[fa[0][x]][1].first:mx[fa[0][x]][0].first)-Dep[fa[0][x]];
    for(int i=1;i<=lg[dep[x]];++i)
        g[i][x]=max(g[i-1][x],g[i-1][fa[i-1][x]]);
    for(int i=h[x];~i;i=e[i].ne){
        int y=e[i].to;
        if(y==fa[0][x])continue;
        mxf[y]=mxf[x]+e[i].val;
        if(mx[x][0].second!=y)chmax(mxf[y],mx[x][0].first+e[i].val);
        else chmax(mxf[y],mx[x][1].first+e[i].val);
        dfs2(y);
    }
}
int lca(int x,int y){
    if(dep[x]<dep[y])swap(x,y);
    for(int i=lg[dep[x]-dep[y]];i>=0;--i)
        if(dep[fa[i][x]]>=dep[y])
            x=fa[i][x];
    if(x==y)return x;
    for(int i=lg[dep[x]];i>=0;--i)
        if(fa[i][x]!=fa[i][y])
            x=fa[i][x],y=fa[i][y];
    return fa[0][x];
}
bool inSubT(int x,int y){//x\in T(y)?
    if(y==-1)return 0;
    return dfn[x]>=dfn[y]&&dfn[x]<=dfn[y]+siz[y]-1;
}
vector<array<long long, 2>> police_thief(vector<int> A, vector<int> B, vector<int> D, vector<int> P, vector<int> V1, vector<int> T, vector<int> V2){
    lg[0]=-1;for(int i=1;i<=100000;++i)lg[i]=lg[i>>1]+1;
    n=A.size()+1;
    Q=P.size();
    memset(h,-1,sizeof h);
    for(int i=1,u,v,w;i<=n-1;++i){
        u=A[i-1],v=B[i-1],w=D[i-1];
        ++u,++v;
        add_edge(u,v,w);
        add_edge(v,u,w);
    }
    dep[0]=-1;
    dep[1]=0;
    fa[0][1]=0;
    dfs(1);
    mxf[1]=0;
    dfs2(1);
    vector<array<ll,2>> fans;
    for(int qqq=0;qqq<Q;++qqq){
        s=P[qqq],t=T[qqq];
        v1=V1[qqq],v2=V2[qqq];
        ++s,++t;
        int o=lca(s,t);
        auto check=[&](ll dis1,ll dis2)->bool {
            return Frac(dis1,v1)>Frac(dis2,v2);
        };
        ans.p=0,ans.q=v1;
        if(t!=o){
            ans.p=Dep[s]+Dep[t]-Dep[o]-Dep[o]+mx[t][0].first;
            ans.q=v1;
        }else{
            ans.p=Dep[s]+Dep[t]-Dep[o]-Dep[o]+max((inSubT(s,mx[t][0].second)?mx[t][1].first:mx[t][0].first),mxf[t]);
            ans.q=v1;
        }
        if(v1>v2)ans=min(ans,Frac(Dep[s]+Dep[t]-Dep[o]*2,v1-v2));
        if(v1<=v2){
            if(t!=o){
                int u=t;
                for(int i=lg[dep[u]];i>=0;--i)
                    if(dep[fa[i][u]]>dep[o]&&check(Dep[s]-Dep[o]+Dep[fa[i][u]]-Dep[o],Dep[t]-Dep[fa[i][u]])){
                        ans.p=max(ans.p,f[i][u]+Dep[s]-Dep[o]*2);
                        u=fa[i][u];
                    }
            }
            if(check(Dep[s]-Dep[o],Dep[t]-Dep[o])){
                if(!inSubT(s,mx[o][0].second)&&!inSubT(t,mx[o][0].second))
                    ans.p=max(ans.p,Dep[s]-Dep[o]+mx[o][0].first);
                else if(!inSubT(s,mx[o][1].second)&&!inSubT(t,mx[o][1].second))
                    ans.p=max(ans.p,Dep[s]-Dep[o]+mx[o][1].first);
                else 
                    ans.p=max(ans.p,Dep[s]-Dep[o]+mx[o][2].first);
                ans.p=max(ans.p,mxf[o]+Dep[s]-Dep[o]);
                if(s!=o){
                    int u=s;
                    for(int i=lg[dep[u]];i>=0;--i)
                        if(dep[fa[i][u]]>dep[o]&&
                            !check(Dep[s]-Dep[fa[i][u]],Dep[fa[i][u]]+Dep[t]-Dep[o]-Dep[o])){
                                u=fa[i][u];
                            }
                    for(int i=lg[dep[u]];i>=0;--i){
                        if(dep[fa[i][u]]>dep[o]){
                            chmax(ans.p,g[i][u]+Dep[s]);
                            u=fa[i][u];
                        }
                    }
                }
            }
        }else{
            Frac tmp(0,v1);//关于能拓展出去的链的最大值
            bool fl=0;
            if(t!=o){
                int u=t;
                for(int i=lg[dep[u]];i>=0;--i)
                    if(dep[fa[i][u]]>dep[o]&&
                            check(Dep[s]-Dep[o]+Dep[fa[i][u]]-Dep[o],Dep[t]-Dep[fa[i][u]])&&
                            Frac((Dep[s]-Dep[o]+Dep[fa[i][u]]-Dep[o])-(Dep[t]-Dep[fa[i][u]]),v1-v2)
                                >=max(tmp,Frac(f[i][u]+Dep[s]-Dep[o]*2,v1))){
                        tmp=max(tmp,Frac(f[i][u]+Dep[s]-Dep[o]*2,v1));
                        u=fa[i][u];
                    }
                if(fa[0][u]!=o){
                    ans=max(ans,
                        min(Frac(f[0][u]+Dep[s]-Dep[o]*2,v1),
                        Frac((Dep[s]-Dep[o]+Dep[fa[0][u]]-Dep[o])-(Dep[t]-Dep[fa[0][u]]),v1-v2)));
                }
            }
            if(check(Dep[s]-Dep[o],Dep[t]-Dep[o])){
                Frac val;
                if(!inSubT(s,mx[o][0].second)&&!inSubT(t,mx[o][0].second))
                    val=Frac(Dep[s]-Dep[o]+mx[o][0].first,v1);
                else if(!inSubT(s,mx[o][1].second)&&!inSubT(t,mx[o][1].second))
                    val=Frac(Dep[s]-Dep[o]+mx[o][1].first,v1);
                else 
                    val=Frac(Dep[s]-Dep[o]+mx[o][2].first,v1);
                val=max(val,Frac(mxf[o]+Dep[s]-Dep[o],v1));

                ans=max(ans,
                    min(val,
                    Frac((Dep[s]-Dep[o])-(Dep[t]-Dep[o]),v1-v2)));
                
                if(max(val,tmp)<=Frac((Dep[s]-Dep[o])-(Dep[t]-Dep[o]),v1-v2)){
                    tmp=max(val,tmp);
                    if(s!=o){
                        int u=s;
                        for(int i=lg[dep[u]];i>=0;--i)
                            if(dep[fa[i][u]]>dep[o]&&
                                !check(Dep[s]-Dep[fa[i][u]],Dep[fa[i][u]]+Dep[t]-Dep[o]-Dep[o])){
                                    u=fa[i][u];
                                }
                        if(fa[0][u]!=o){
                            vector<pair<int,int>> a;
                            for(int i=lg[dep[u]];i>=0;--i){
                                if(dep[fa[i][u]]>dep[o]){
                                    a.emplace_back(u,i);
                                    u=fa[i][u];
                                }
                            }
                            reverse(a.begin(),a.end());
                            for(auto i:a){
                                int u=i.first,k=i.second;
                                if(Frac((Dep[s]-Dep[fa[0][u]])-(Dep[fa[0][u]]+Dep[t]-Dep[o]-Dep[o]),v1-v2)
                                    >=max(tmp,Frac(g[k][u]+Dep[s],v1))){
                                        tmp=max(tmp,Frac(g[k][u]+Dep[s],v1));
                                    }
                                else{
                                    while(k>0){
                                        int v=fa[k-1][u];
                                        if(Frac((Dep[s]-Dep[v])-(Dep[v]+Dep[t]-Dep[o]-Dep[o]),v1-v2)
                                            >=max(tmp,Frac(g[k-1][v]+Dep[s],v1))){
                                                tmp=max(tmp,Frac(g[k-1][v]+Dep[s],v1));
                                                u=u;
                                                --k;
                                            }
                                        else{
                                            u=v;
                                            --k;
                                        }
                                    }
                                    ans=max(ans,min(Frac((Dep[s]-Dep[fa[0][u]])-(Dep[fa[0][u]]+Dep[t]-Dep[o]-Dep[o]),v1-v2),Frac(g[0][u]+Dep[s],v1)));
                                    break;
                                }
                            }
                        }
                    }
                }
            }
            ans=max(ans,tmp);
        }
        ll g=__gcd(ans.p,ans.q);
        ans.p/=g,ans.q/=g;
        fans.emplace_back(array<ll,2>{ans.p,ans.q});
    }
    return fans;
}
// int main(){
// 	int N, Q;
// 	scanf("%d %d", &N, &Q);
// 	std::vector<int> A(N - 1), B(N - 1), D(N - 1), P(Q), T(Q), V1(Q), V2(Q);
// 	for(int i = 0; i < N - 1; i++){
// 		scanf("%d %d %d", &A[i], &B[i], &D[i]);
// 	}
// 	for(int i = 0; i < Q; i++){
// 		scanf("%d %d %d %d", &P[i], &V1[i], &T[i], &V2[i]);
// 	}
// 	std::vector<std::array<long long, 2>> C = police_thief(A, B, D, P, V1, T, V2);
// 	if((int)C.size() != Q){
// 		puts("Wrong size");
// 		return 0;
// 	}
// 	for(int i = 0; i < Q; i++) printf("%lld %lld\n", C[i][0], C[i][1]);
// 	return 0;
// }
```
