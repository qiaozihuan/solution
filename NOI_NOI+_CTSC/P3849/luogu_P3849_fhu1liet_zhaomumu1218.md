[我的博客](https://www.cnblogs.com/Link-Cut-Trees/p/20085888)
### 题意
给出 $n,N,M,U$，以及 $6n$ 个实数 $p_{i,0},p_{i,1},p_{i,2},q_{i,0},q_{i,1},q_{i,2}(1\le i\le n)$。   
对于一个 $R_i=\set{r_{i,1},r_{i,2},\dots,r_{i,n}},(r_{i,1},r_{i,2},\dots,r_{i,n}\in\set{0,1,2})$，称 $F(R_i)=\frac M{N\prod_{j=1}^nq_{j,r_{i,j}}}\prod_{j=1}^np_{j,r_{i,j}}$。现在要决定一种方案 $C=\set{c_1,c_2,\dots,c_n},(c_1,c_2,\dots,c_n\subseteq\set{0,1,2})$，使得 $\prod_{i=1}^n\left|c_i\right|\le U$。问题：令 $R=\set{R_i|r_{i,1}\in c_1,r_{i,2}\in c_2,\dots,r_{i,n}\in c_n}$，求出 $\ln(\max_{\left|S\right|\le U}(\sum_{R_i\in R}F(R_i)))$。   
$n,U\le10^4,N,M\le10^9$。
### 思路
设 $a_{i,j}=\frac{p_{i,j}}{q_{i,j}}$，那么要求的是 $\displaystyle\ln(\max_{\left|R\right|\le U}(\frac MN\sum_{R_i\in R}\prod_{j=1}^na_{j,r_{i,j}}))$，把单个拉出来，变成 $\displaystyle\ln(\frac MN\sum_{R_i\in R}\prod_{j=1}^na_{j,r_{i,j}})$。设 $c_i$ 表示第 $i$ 场比赛投注的结果集合，推式子 
$$
\begin{array}{}
\displaystyle\ln(\frac MN)+\ln(\sum_{R_i\in R}\prod_{j=1}^na_{j,r_{i,j}})\\
\displaystyle\ln(\frac MN)+\ln(\prod_{i=1}^n(\sum_{j\in c_i}a_{i,j}))\\
\displaystyle\ln(\frac MN)+\sum_{i=1}^n\ln(\sum_{j\in c_i}a_{i,j})\\
\end{array}
$$
这样就把不同的比赛的贡献分离了，考虑计算答案。发现投注两种结果或以上的比赛最多 $15$ 场，考虑 $DP$，设 $f_{i,j,k}$ 表示前 $i$ 场比赛，投了 $j$ 个两种结果的比赛，$k$ 个三种结果的比赛，最大收益，直接转移即可。
时间复杂度 $\mathcal O(n\log^2U)$。
### 代码
```cpp
// Problem: P3849 [TJOI2007] 足彩投注
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P3849
// Memory Limit: 125 MB
// Time Limit: 3000 ms
// 
// Powered by CP Editor (https://cpeditor.org)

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
    inline void read(double&x){scanf("%lf",&x);}
    void write(double x){printf("%lf",x);}
    inline void read(char&c){c=getchar();while(isspace(c)) c=getchar();}
    inline void write(char c){putchar(c);}
    inline void read(string&s){s.clear();char c;read(c);while(!isspace(c)&&~c) s+=c,c=getchar();}
    inline void write(string s){for(int i=0,len=s.size();i<len;i++) putchar(s[i]);}
    template<typename T>inline void write(T*x){while(*x) putchar(*(x++));}
    template<typename T,typename...T2> inline void read(T&x,T2&...y){read(x),read(y...);}
    template<typename T,typename...T2> inline void write(const T x,const T2...y){write(x),putchar(' '),write(y...),sizeof...(y)==1?putchar('\n'):0;}
}using namespace IO;
const int maxn=10010;
int n,N,M,U,mi2[100],mi3[100];
double p[maxn][4],q[maxn][4],a[maxn][4],f[maxn][20][20];
bool check(int i,int j){return mi2[i]*mi3[j]<=U;}
signed main(){
    mi2[0]=mi3[0]=1;
    for(int i=1;i<=20;i++) mi2[i]=mi2[i-1]*2,mi3[i]=mi3[i-1]*3;
    read(n,N,M,U);
    for(int i=1;i<=n;i++){
        for(int j=0;j<=2;j++) read(p[i][j]);
        for(int j=0;j<=2;j++) read(q[i][j]),a[i][j]=p[i][j]/q[i][j];
    }
    for(int i=1;i<=n+1;i++) for(int j=0;j<=15;j++) for(int k=0;k<=10;k++) f[i][j][k]=-1e18;
    f[1][0][0]=0;
    for(int i=1;i<=n;i++) for(int j=0;j<=min(i,15);j++) for(int k=0;k<=min(i,10);k++){
        if(check(j,k)) f[i+1][j][k]=max(f[i+1][j][k],f[i][j][k]+log(max({a[i][0],a[i][1],a[i][2]})));
        if(check(j+1,k)) f[i+1][j+1][k]=max(f[i+1][j+1][k],f[i][j][k]+log(max({a[i][0]+a[i][1],a[i][0]+a[i][2],a[i][1]+a[i][2]})));
        if(check(j,k+1)) f[i+1][j][k+1]=max(f[i+1][j][k+1],f[i][j][k]+log(a[i][0]+a[i][1]+a[i][2]));
    }
    double ans=0;
    for(int i=0;i<=15;i++) for(int j=0;j<=10;j++) ans=max(ans,f[n+1][i][j]);
    printf("%.3lf",ans+log(M)-log(N));
    return 0;
}
```
