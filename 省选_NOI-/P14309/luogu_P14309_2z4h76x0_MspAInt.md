爱吃吧，哎，补一个非常暴力的最劣解。

显然两个配对路径不相交，否则可以调整。故一个子树中最多有一条路径往上走。

交换两点视为一个 0 变 1 称为加，一个 1 变 0 称为删。

若 $\sum c$ 为奇数，相当于要求多删一个点。

设 $f_{u,i,j,k}$ 表示 $u$ 为根，不变/加/删/加删，是否有路径往上走，是否额外删除。

初始全部设为正无穷，此外：

* 若 $c_u=1$，$f_{u,0,1,0}=f_{u,1,0,0}=0$。令当 $\sum c$ 为奇数，$f_{u,0,0,1}=0$。
* 否则，$f_{u,0,0,0}=f_{2,1,0}=0$。

转移时：

* 第二维容易讨论。
* 第三维在加入 $j=1$ 的子树 $v$ 时，有贡献边权 $w$。状态变化描述为该维加起来再 $\bmod 2$。即要求配对。可以发现配对顺序无用。
* 第四维相加即可。

具体在代码里。

:::success
```cpp
#include<bits/stdc++.h>
#define LL long long
#define fi first
#define se second
using namespace std;

const int N=1e6+10;
int n,c[N],s,sz[N];
vector<pair<int,int>>e[N];
LL dep[N],f[N][4][3][2];
//u为根，不变/删/加/都有，链数

int read(){
    int x=0;
    char ch=getchar();
    while(ch<'0'||ch>'9')ch=getchar();
    while(ch>='0' && ch<='9')x=x*10+ch-'0',ch=getchar();
    return x;
}

void Min(LL &x,LL y){x=min(x,y);}
void dfs(int u,int fa){
    sz[u]=c[u];
    LL g[2][4][3][2];
    memset(g,0x3f,sizeof(g));
    if(c[u]){
        g[0][0][1][0]=0;
        g[0][1][0][0]=0;
        if(s)g[0][0][0][1]=0;
    }else{
        g[0][0][0][0]=0;
        g[0][2][1][0]=0;
    }
    int x=0,y=1;
    for(auto E:e[u]){
        int v=E.fi,w=E.se;
        if(v==fa)continue;
        dfs(v,u);
        sz[u]+=sz[v];
        for(int i=0;i<4;i++)for(int j=0;j<3;j++)for(int k=0;k<=s;k++){
            LL &h=g[x][i][j][k];
            for(int a=0;a<=3-i;a++)if(!(i==1&&a==1))for(int b=0;b<3;b++)for(int c=0;c<=s-k;c++){
                int o=b==1?j+b:j;
                int t=i+a;
                Min(g[y][t][o%2][k+c],h+f[v][a][b][c]+(b==1)*w);
            }
            h=4e18;
        }
        swap(x,y);
    }
    for(int i=0;i<4;i++)
        for(int j=0;j<3;j++)
            for(int k=0;k<=s;k++)
                f[u][i][j][k]=g[x][i][j][k];
}

signed main(){
    // freopen("match4.in","r",stdin);
    // freopen("match.out","w",stdout);
    // clock_t A=clock();
    n=read();
    for(int i=1;i<=n;i++)c[i]=read(),s+=c[i];
    s%=2;
    for(int i=1,x,y,z;i<n;i++)x=read(),y=read(),z=read(),e[x].push_back({y,z}),e[y].push_back({x,z});
    dfs(1,0);
    // for(int i=1;i<=n;i++){
    //     LL p=min({f[i][0][0][s],f[i][0][2][s],f[i][3][0][s],f[i][3][2][s]});
    //     if(p>=4e18&&sz[i]%2==s%2)printf("%d!!!!!\n",i);
    // }
    // printf("%lld %lld %lld %lld \n",f[1][0][0][s],f[1][0][2][s],f[1][3][0][s],f[1][3][2][s]);
    printf("%lld\n",min({f[1][0][0][s],f[1][0][2][s],f[1][3][0][s],f[1][3][2][s]}));
    // cerr<<clock()-A;
    return 0;
}
// 97
// 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 1 1 0 1 1 0 0 0 0 0 1 1 0 1 1 0 0 1 0 0 0 1 0 0 1 0 1 1 0 0 1 0 0 1 0 0 1 0 0 1
```
:::

vp 的时候 A 用了 30min，B 用了 3h，本题确有代码难度。
