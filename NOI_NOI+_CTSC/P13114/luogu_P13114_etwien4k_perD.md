### Solution

评紫有点水了。

显然一次切割是把原问题 $x$ 划分成了两个子问题，对每一次纵横的切割可以化为一个后继状态 $(p_0,p_1)$。则 $\mathrm{SG}_{x}=\mathrm{mex}\{\mathrm{SG}_{p_0} \oplus \mathrm{SG}_{p_1}\}$。记忆化搜索求 sg 函数即可。

判断一行或一列是否可选就是在判断其是否全为空格，可以预处理出来每一个格子向上或向左可以延伸到的长度。初始状态的选择是必胜的当且仅当这种选择产生的后继状态是必败的，即 $\mathrm{SG}_{p_0} \oplus \mathrm{SG}_{p_1}=0$。贡献显然为长度。

### Code

```cpp
/* ChongYun */
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define NeedLL 1;
#define NeedGC 1;
using namespace std;
#ifdef NeedLL
#define int ll
#endif
#define pii pair<int,int>
#define fir first
#define sec second
#ifdef NeedGC
#define chLimit(c) (c=='.'||c=='#')
inline char gc(){ 
    register char ch=getchar();
    while(!chLimit(ch)) ch=getchar();
    return ch;
}
#endif
inline int read(){
    register int x=0,f=1;
    register char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9') x=x*10+(ch^48),ch=getchar();
    return x*f;
}
inline void write(int x){
    if(x<0) x=-x,putchar('-');
    if(x>9) write(x/10);
    putchar((x%10)^48);
}
inline void write(int x,char ch){ write(x),putchar(ch); }
inline void write(string Str){ register int i=0,__=Str.size(); while(i<__) putchar(Str[i]),++i; }
inline void write(string Str,char ch){ write(Str),putchar(ch); }
const int N=16;
int test,n,m,ans;
int Up[N][N],Lt[N][N],mp[N][N];
int sg[N][N][N][N],f[N][N][N][N];
int SG(int l,int r,int L,int R){
    if(l>r||L>R) return 0;
    if(sg[l][r][L][R]!=-1) return sg[l][r][L][R];
    int cnt=0,res=0,flg[30]={0};
    for(int i=l,nxt;i<=r;++i){
        if(Lt[i][R]<R-L+1) continue;
        nxt=SG(l,i-1,L,R)^SG(i+1,r,L,R);
        if(!nxt) cnt+=R-L+1;
        if(nxt<30) flg[nxt]=1;
    }
    for(int i=L,nxt;i<=R;++i){
        if(Up[r][i]<r-l+1) continue;
        nxt=SG(l,r,L,i-1)^SG(l,r,i+1,R);
        if(!nxt) cnt+=r-l+1;
        if(nxt<30) flg[nxt]=1;
    }
    while(flg[res]) ++res;
    f[l][r][L][R]=cnt;
    return sg[l][r][L][R]=res;
}
void solve(){
    n=read(),m=read();
    for(int i=1;i<=n;++i){
        for(int j=1;j<=m;++j) mp[i][j]=(gc()=='#'?1:0);
    }
    for(int i=1;i<=n;++i){
        for(int j=1;j<=m;++j){
            Up[i][j]=Lt[i][j]=0;
            for(int ii=i;ii>=1&&!mp[ii][j];--ii) ++Up[i][j];
            for(int jj=j;jj>=1&&!mp[i][jj];--jj) ++Lt[i][j];
        }
    }
    memset(sg,-1,sizeof(sg));
    memset(f,0,sizeof(f));
    SG(1,n,1,m);
    write("Case #"),write(++test),write(": "),write(f[1][n][1][m],'\n');
}
signed main(){
    int T=read();
    while(T--) solve();
    return 0;
}
```
