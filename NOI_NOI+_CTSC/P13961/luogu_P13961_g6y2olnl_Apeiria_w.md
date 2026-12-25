~~我的天哪！是猎手小姐！！！~~

先考虑 $O(n^3)$ 的暴力，由于手牌数量一定不减，枚举一个位置作为手牌满了的分界点。$f_{i,j,k}$ 表示打完了 $[1,i-1]$ 内的牌，手牌还没满，有 $j$ 张后空翻和 $k$ 张快斩是否可行。$g_{i,j,k}$ 表示手牌满了，还剩 $[i,m]$ 内的牌没打，手牌中有 $j$ 张后空翻和 $k$ 张快斩能否打完。

发现只要确定了 $i$ 和 $j$，就能知道打出了几张后空翻，也就能知道当前手牌大小，那么就能统计答案了。

所以手牌的大小与 $k$ 的取值无关，那么对于 $f_{i,j,k}$，肯定希望 $k$ 越大越好，$g_{i,j,k}$ 的话就是越小越好，可以把 $k$ 那一维去掉。新的 $f_{i,j}$ 和 $g_{i,j}$ 分别表示可行的前提下 $k$ 最大能是多少以及 $k$ 最小能是多少。

```cpp
const int N=5010,mod=998244353;
int n,m,f[N/2][N],g[N/2][N],p[N];
char t[N],s[N];
void ck(int &x,int y){(x<y)&&(x=y);}
int b(char c){return c=='B';}
int q(char c){return c=='Q';}
void misaka(int _ID){
    scanf("%d%d%s%s",&n,&m,s+1,t+1);
    int B=0,Q=0;
    rep(i,1,n) B+=b(s[i]),Q+=q(s[i]);
    p[0]=B;
    rep(i,1,m) p[i]=p[i-1]+b(t[i]);
    rep(i,0,m+1)rep(j,0,p[m]) f[i][j]=-1e9,g[i][j]=1e9;
    f[1][B]=Q;
    rep(i,1,m)rep(j,0,p[i-1])if(f[i][j]>=0){
        int x=f[i][j];
        if(x>0) ck(f[i+1][j+b(t[i])],x-1+q(t[i]));
        if(j>0) ck(f[min(i+2,m+1)][j-1+b(t[i])+b(t[i+1])],x+q(t[i])+q(t[i+1]));
    }
    rep(j,0,p[m]) g[m+1][j]=0;
    per(i,m,1)rep(j,0,p[i-1]){
        g[i][j]=max(1,1+g[i+1][j+b(t[i])]-q(t[i]));
        if(j>0) g[i][j]=min(g[i][j],max(0,g[min(i+2,m+1)][j-1+b(t[i])]-q(t[i])));
    }
    int ans=mod;
    rep(i,1,m+1)rep(j,0,p[i-1])
        if(f[i][j]>=g[i][j]) ans=min(ans,p[i-1]-j+n);
    if(ans==mod) puts("IMPOSSIBLE");
    else printf("%d\n",ans);
}
```
