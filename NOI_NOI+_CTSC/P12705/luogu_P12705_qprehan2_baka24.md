好题。

考虑 $q=1$ 如何做，可以枚举四元环上的一个点 $u$，那么只要存在 $x,y,a_{x,u}=1,a_{y,u}=1$ 满足 $\exist k,a_{x,k}=a_{y,k}=1$ 就有四元环了。换句话说没有四元环相当于考虑所有 $a_{x,u}=1$ 的 $x$ 时，它们 $u$ 以外的位置两两不交。

之后就可以枚举 $u$ 了之后记一下哪些位置有过 $1$ 了，找到重复的就直接返回，复杂度对于单个 $u$ 是 $O(n)$ 的。

那么思考一下什么样的 $u$ 肯定不会出现在四元环里，我们就没有必要去检查它。

然后就会发现，如果一个点 $u$ 被检查过，发现它并没有出现在四元环里，那么在出现一条以它为端点的边之前，它肯定不会出现在四元环里。

于是我们可以维护一个点集 $S$，表示所有有可能出现在四元环中的端点。加入一条边的时候把这条边的端点也加入 $S$。查询的时候枚举 $S$ 内的点 $u$ 并检查是否有四元环，如果没有的话就删掉 $u$，复杂度均摊是 $O(n^2+nq)$ 的。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define sht short
#define pb push_back
bool AAA;
int read(){int x=0,f=1;char c=getchar();while(c>'9'||c<'0'){if(c=='-')f=-1;c=getchar();}while(c>='0'&&c<='9')x=(x<<1)+(x<<3)+(c^48),c=getchar();return x*f;}
const int MAXN=10010;
int n,q,m,k,ans;bool ins[MAXN];
char s[MAXN];
vector<sht>G[MAXN],S;
sht p[MAXN][MAXN];
bool ck[MAXN];
bool qry(){
    while(!S.empty()){
        int u=S.back();
        for(int i=1;i<=n;i++)ck[i]=0;
        for(auto o:G[u])for(auto e:G[o])if(e!=u){
            if(ck[e])return 1;
            else ck[e]=1;
        }
        ins[u]=0,S.pop_back();
    }
    return 0;
}
void erase(int x,int y){
    int tmp=G[x].back();
    swap(G[x][p[x][y]-1],G[x][p[x][tmp]-1]);
    swap(p[x][y],p[x][tmp]);
    p[x][y]=0,G[x].pop_back();
}
void insert(int x,int y){
    G[x].pb(y);
    p[x][y]=G[x].size();
}
void slv(){
    n=read(),q=read();
	for(int i=1;i<=n;i++){
		scanf("%s",s);
		for(int j=0;j<n;j++){
            bool x=((s[j>>2]-'0')>>(j&3))&1;
            if(x)G[i].pb(j+1),p[i][j+1]=G[i].size();
            else p[i][j+1]=0;
        }
	}
    for(int i=1;i<=n;i++)S.pb(i);
    while(q--){
        int x=read(),y=read();
        if(p[x][y])erase(x,y),erase(y,x);
        else {
            insert(x,y),insert(y,x);
            if(!ins[x])ins[x]=1,S.pb(x);
        }
        puts(qry()?"Yes":"No");
    }
}
bool BBB;
signed main(){
    freopen("1.in","r",stdin);freopen("1.out","w",stdout);
    // int _=read();while(_--)
    slv();
    cerr<<clock()*1.0/CLOCKS_PER_SEC<<"s\n";
    cerr<<((&AAA)-(&BBB))/1024.0/1024<<"MB\n";
    return 0;
}
```
