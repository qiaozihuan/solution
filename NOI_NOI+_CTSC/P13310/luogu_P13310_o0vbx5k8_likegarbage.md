首先考虑答案怎么算.设序列 $R$ 表示所有红色极大连通块的大小，$B$ 同理为蓝色，那么最后的答案就是 $ab = (\sum_{i} R_i^2)(\sum_{j} B_j^2) = \sum_{i}\sum_{j}R_i^2 B_j^2$。考虑其组合意义，就是在两个异色的极大联通块内分别有顺序可重复地选择两个位置，直接无脑树形 DP 即可。

设 $f_{x,0/1,1/2/3}$ 表示当前做到 $x$ 这棵子树，第二维为零表示红色，否则蓝色，第三维我设得比较奇怪：

1. $f_{x,i,1}$ 表示在 $x$ 所在的极大连通块选了 $i$ 这种颜色的位置恰好 $1$ 个。
2. $f_{x,i,2}$ 表示在 $x$ 所在的极大连通块选了 $i$ 这种颜色的位置恰好 $2$ 个 **或者** 在 $x$ 的子树但不在 $x$ 所在的极大连通块内选了 $i$ 这种颜色的位置（不需要知道选了多少个）。
3. $f_{x,i,3}$ 表示在 $x$ 所在的极大连通块选了 $i$ 这种颜色的位置选了恰好 $1$ 个且在 $x$ 的子树内选了异色位置。

再设一个 $ans_x$ 用来统计已经选位置已经选好（不能再选）的答案，$kind_x$ 表示什么都不选的方案数，具体的转移就分类讨论即可。

然后就简单地做完了，一些注意事项：

1. 未染色的其实就是要么红色要么蓝色（其实就是分开做再加一起）。
2. $f_{x,i,3}$ 这种情况是可再选的，不能加到 $ans_x$ 中。
3. 敲代码前将思路捋一遍，免得最后调的时候忘了自己写什么。

具体实现详见代码。

```c++
#include<vector>
#include<iostream>
using namespace std;
namespace Fast_IO{
    const int BUF=1<<20;
    char rbuf[BUF],*p1=rbuf,*p2=rbuf;
    char wbuf[BUF],*p3=wbuf;
    char _getchar(){return (p1==p2)&&(p2=(p1=rbuf)+fread(rbuf,1,BUF,stdin),p1==p2)?EOF:*p1++;}
    void _putchar(char ch){*p3++=ch;if(p3-wbuf==BUF)fwrite(wbuf,1,BUF,stdout),p3=wbuf;}
    template<typename T>
    void read(T &x){
        x=0;static char ch;T f=1;
        do{ch=_getchar();if(ch=='-')f=-f;}
        while(!isdigit(ch));do{x=(x<<1)+(x<<3)+(ch^48);ch=_getchar();}
        while(isdigit(ch));
        x*=f;
    }
    void read(char *chr){
        static char ch;
        do ch=_getchar();
        while(ch=='\n'||ch==' '||ch=='\r'||ch=='\t');
        do *chr++=ch,ch=_getchar();while(ch!='\n'&&ch!=' '&&ch!='\r'&&ch!='\t'&&ch!=EOF);
        *chr='\0';
    }
    template<typename T,typename... Args>
    void read(T &x,Args &...args){read(x),read(args...);}
    template<typename T>
    void write(T x){
        if(x<0)_putchar('-'),x=-x;
        static char stack[1<<9],*tmp;
        tmp=stack;
        do*tmp++=(x%10)^48;while(x/=10);
        while(tmp!=stack)_putchar(*--tmp);
    }
    template<typename T,typename... Args>
    void write(T x,Args... args){write(x),write(args...);}
    void flush(){fwrite(wbuf,1,p3-wbuf,stdout),p3=wbuf;}
    struct TMP{~TMP(){flush();}}tmp;
}
using Fast_IO::read;
using Fast_IO::write;
const int N=2e6+7;
using ll=long long;
const ll mod=998244353;
ll f[N][2][4],g[2][4],kind[N],ans[N];
int n;
vector<int> L[N];
char col[N];
void dp(int u,int ls,int c){
    kind[u]=f[u][c][1]=1;
    for(int v:L[u])if(v!=ls){
        ll ku=kind[u],kv=kind[v];
        ans[u]=((ans[u]*kv)
                +(f[u][c][3]*f[v][c][1]*2)
                +(f[u][c][2]*(f[v][!c][1]+f[v][!c][2]))%mod
                +(f[u][c][1]*f[v][c][3]*2)
                +(f[u][!c][2]*f[v][c][2])
                +(ku*(ans[v]+f[v][!c][3])))%mod;
        f[u][c][3]=((f[u][c][3]*kv)
                    +(f[u][!c][2]*f[v][c][1])
                    +(f[u][c][1]*(f[v][!c][1]+f[v][!c][2]))
                    +(ku*f[v][c][3]))%mod;
        f[u][c][2]=((f[u][c][2]*kv)
                    +(2*f[u][c][1]*f[v][c][1])
                    +(ku*f[v][c][2]))%mod;
        f[u][!c][2]=((f[u][!c][2]*kv)
                    +(ku*(f[v][!c][1]+f[v][!c][2])))%mod;
        f[u][c][1]=((f[u][c][1]*kv)
                    +(ku*f[v][c][1]))%mod;
        kind[u]=ku*kv%mod;
    }
}
void calc(int u,int ls){
    for(int v:L[u])if(v!=ls)
        calc(v,u);
    if(col[u]=='r'||col[u]=='w')
        dp(u,ls,0);
    if(col[u]=='w'){
        g[0][0]=kind[u]；
        g[1][0]=ans[u]；
        kind[u]=ans[u]=0;
        for(int i=0;i<2;++i)for(int j=1;j<4;++j){
            g[i][j]=f[u][i][j];
            f[u][i][j]=0;
        }
    }
    if(col[u]=='b'||col[u]=='w')
        dp(u,ls,1);
    if(col[u]=='w'){
        kind[u]=(kind[u]+g[0][0])%mod;
        ans[u]=(ans[u]+g[1][0])%mod;
        for(int i=0;i<2;++i)for(int j=1;j<4;++j)
            f[u][i][j]=(f[u][i][j]+g[i][j])%mod;
    }
}
int main(){
    read(n);
    for(int i=1,u,v;i<n;++i){
        read(u,v);
        L[u].push_back(v);
        L[v].push_back(u);
    }
    read(col+1);
    calc(1,0);
    write((ans[1]+f[1][1][3]+f[1][0][3])%mod);
    return 0;
}
```
