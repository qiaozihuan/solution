每次询问能确定一个三个变量组成的方程，总共 $\frac{n(n-1)}{2}=4950$ 条边就要 $4950$ 次询问。发现这样刚好卡在最后一档部分分，且确定性做法似乎不能提供更多信息，考虑随机化。

发现当询问出的答案为 $0,3$ 时可以直接确定三条边的状态。但这样正确率还不如一个个问（我随了一下发现即使是随机生成的图也只有 $25\%$ 的概率问出这样的点对）。因此考虑让某次询问能获得更多信息的概率更大。

先套用确定性做法，考虑增量。从确定的一个子集 $S$ 开始加入一个点 $x$。我们把 $S$ 拼成一个环 $p$，$|S|$ 次询问 $(x,p_i,p_{(i+1)\bmod |S|})$。这样我们可以知道 $e(x,p_i)+e(x,p_{(i+1)\bmod |S|})=c\ (c\subseteq\{0,1,2\})$。

感性理解上 $c$ 取到 $0,2$ 的概率高了很多，而取到这个意味着我们用一次询问知道了两条边的状态，就可以少花一次询问了。

实现上我使用了栈维护所有的 $e(x,p_i)+e(x,p_{(i+1)\bmod |S|})=c)$ 方程。每次可以是加入一个 $c=1$ 的询问或 $c=0,3$ 因此把栈弹空。细节还是挺多的，场上可能写了 1h。这里的 $p$ 在每次做前都 shuffle 下，且我把图的编号打乱了。

最后发现询问次数刚好卡在 $3400$ 附近（随机数据下大概两三百次会出现一个 $3400$ 或 $3401$ 次的询问），可以通过。

```cpp
// Code by UniGravity
// #include"graph.h"
#include<bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define forto(i,a,b) for(int i=(a),_##i(b);i<=_##i;i++)
#define forbk(i,a,b) for(int i=(a),_##i(b);i>=_##i;i--)
#define forv(i,a) for(int i(0),_##i(a);i<_##i;i++)
#define fst first
#define snd second
#define il inline
#define eb emplace_back
#define mkp make_pair
using namespace std;

const int N=105;
int n=100,p[N],ans[N][N][N],e[N][N];

mt19937 rnd(random_device{}());
il int qry(int a,int b,int c){
    if(ans[a][b][c]!=-1)return ans[a][b][c];
    printf("? %d %d %d\n",p[a],p[b],p[c]),fflush(stdout);
    scanf("%d",&ans[a][b][c]);return ans[a][b][c];
    // ans[a][b][c]=query(p[a],p[b],p[c]);
}
// il void rep(int a,int b){report(p[a],p[b]);}
il void sete(int x,int y,int v){e[x][y]=e[y][x]=v;}
il bool rndeg(int &x,int &y,int &z){
    do{x=rnd()%n+1,y=rnd()%n+1,z=rnd()%n+1;}while(x==y||x==z||y==z);
    // x=1,y=3,z=6;
    int t=qry(x,y,z);
    if(t!=0&&t!=3)return 0;
    e[x][y]=e[y][x]=e[x][z]=e[z][x]=e[y][z]=e[z][y]=(t==3);
    return 1;
}
bool vis[N];
struct F{pii a,b;int s;};
int e2[N][N];

signed main(){
    forto(i,1,n)p[i]=i;shuffle(p+1,p+n+1,rnd);
    memset(e,-1,sizeof(e)),memset(ans,-1,sizeof(ans)),memset(vis,0,sizeof(vis));
    int x,y,z;while(!rndeg(x,y,z));
    vector<int>v;v.eb(x),v.eb(y),v.eb(z),vis[x]=vis[y]=vis[z]=1;
    forto(_,4,n){
        shuffle(v.begin(),v.end(),rnd);
        // for(int x:v)cerr<<x<<' ';cerr<<'\n';
        // forto(i,1,n){forto(j,1,n)if(e[i][j]==-1)cerr<<"x ";else cerr<<e[i][j]<<' ';cerr<<'\n';}
        int i=-1;
        forto(j,1,n)if(!vis[j]){i=j;break;}
        // cerr<<"i: "<<i<<'\n';
        vector<F>f;
        forto(j,0,v.size()-2){
            int c=qry(v[j],v[j+1],i)-e[v[j]][v[j+1]];
            if(c==1){
                f.eb((F){mkp(v[j],i),mkp(v[j+1],i),1});
            }else{
                // cerr<<"sp "<<v[j]<<' '<<v[j+1]<<' '<<(c==2)<<'\n';
                e[v[j]][i]=e[i][v[j]]=e[v[j+1]][i]=e[i][v[j+1]]=(c==2);
                while(f.size()){
                    F t=f.back();f.pop_back();
                    sete(t.a.first,t.a.second,t.s-e[t.b.first][t.b.second]);
                }
                j++;
            }
        }
        if(f.size()==v.size()-1){
            if(v.size()%2){
                int c=qry(v.back(),v[0],i)-e[v.back()][v[0]];
                int fg=(c==2);
                forv(j,v.size())sete(i,v[j],fg),fg^=1;
            }else{
                int c=qry(v[v.size()-2],v[0],i)-e[v[v.size()-2]][v[0]];
                int fg=(c==2);
                forv(j,v.size()-1)sete(i,v[j],fg),fg^=1;
                sete(i,v.back(),fg);
            }
        }else{
            int c=qry(v.back(),v[0],i)-e[v.back()][v[0]];
            sete(i,v.back(),c-e[v[0]][i]);
            while(f.size()){
                F t=f.back();f.pop_back();
                sete(t.a.first,t.a.second,t.s-e[t.b.first][t.b.second]);
            }
        }
        v.eb(i),vis[i]=1;
    }
    printf("!\n");
    forto(i,1,n)forto(j,i+1,n)if(e[i][j])e2[p[i]][p[j]]=e2[p[j]][p[i]]=1;
    forto(i,1,n){forto(j,1,n)printf("%d",e2[i][j]);puts("");}
    fflush(stdout);
}
```
