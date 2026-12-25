### P1398 [NOI2013] 书法家 Sol

题解区怎么全都是大粪 $10$ 维 $\rm dp$，理论上是 $\mathcal O(n^2m)$ 但是绝大多数跑不过我的 $\mathcal O(n^2m+nm^2)$。

大体思路肯定是对于每条竖线求出左侧的最大 $\rm N$，右侧的最大 $\rm OI$，拼一下。

考虑求右侧的最大 $\rm OI$，首先要对于每条竖线求出右侧的最大的 $\rm I$，感觉不是很好做，你发现可以从右往左扫描。

$f_{i,l,r,t}$ 表示扫描到 $i$，$\rm I$ 的上下端点是 $l,r$，$t$ 是阶段，转移就是第一阶段加单点，第二阶段加区间，第三阶段加单点。

然后是 $\rm O$，为了统计 $\rm N,I$，你可以从下往上扫，$g_{i,l,r,t}$ 表示扫描到 $i$，$\rm O$ 的左右端点是 $l,r$，$t$ 是阶段，转移同理。

接下来就是这个最不顺眼的 $\rm N$ 了，按照套路我们肯定要从左往右扫，注意到把 $\rm N$ 的每个矩形拆成一条一条矩形也是符合条件的，而且每个矩形的限制仅仅依赖上一个矩形，所以直接记录 $h_{i,l,r,t}$ 表示扫描到 $i$，上一个矩形的上下端是 $l,r$，$t$ 表示该矩形是第一个、中间的或最后一个。

听上去很美好，但其实是 $\mathcal O(n^4m)$ 的，因为转移也有复杂度。

但还能救，写出转移式：

$$\begin{aligned}h_{i,l,r,1}&\gets h_{i-1,l,r,1}+S(i,l,r)\\h_{i,l,r,2}&\gets \max_{k>r}(h_{i-1,l,k,1}+S(i,l,r))\\h_{i,l,r,2}&\gets\max_{u\le l,v\in[l-1,r]}(h_{i-1,u,v,2}+S(i,l,r))\\h_{i,l,r,3}&\gets\max_{k>l}(h_{i-1,k,r,2}+S(i,l,r))\\h_{i,l,r,3}&\gets h_{i-1,l,r,3}+S(i,l,r)\end{aligned}$$

你发现第二个、第四个转移式可以轻松变为 $\mathcal O(n^2m)$，第三个有点小困难，可以先对 $u$ 这一维做前缀 $\max$，然后 $r\to r+1$ 那就多一列 $v$ 对应的一堆 $u$，于是转移成立。

```cpp
#include<bits/stdc++.h>
#define Z(x,y) (x=max(x,y))
#define UF(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define F(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
using namespace std;typedef long long ll;
#define gc() getchar()
int read() {
	int s=0,w=0;char ch=gc();
	while(ch<'0'||ch>'9') w|=(ch=='-'),ch=gc();
	while(ch>='0'&&ch<='9') s=(s<<3)+(s<<1)+(ch^48),ch=gc();
	return w?-s:s;
} const int N=155,M=505,inf=0x3f3f3f3f;
int n,m,a[N][M],S[N][M],S2[N][M],f[2][N][N][3],rI[N],h[2][N][N][3],th[N][N],g[2][M][M][2],ansN[M],ansI[M];
ll ans=-1e17;
auto init_h=[](int j,auto &h) {
    memset(h,-0x3f,sizeof h);
    memset(th,-0x3f,sizeof th);
    F(l,1,n) F(r,l+1,n) h[l][r][0]=S2[r][j]-S2[l-1][j];
};
auto init_f=[](int j,auto &f) {
    memset(f,-0x3f,sizeof f);
    F(l,1,n) F(r,l+2,n) f[l][r][0]=a[r][j]+a[l][j];
};
auto init_g=[](int i,auto &g) {
    memset(g,-0x3f,sizeof g);
    F(l,1,m) F(r,l+2,m) g[l][r][0]=S[i][r]-S[i][l-1];
};
int main() {
	n=read();m=read();
    F(i,1,n) F(j,1,m) a[i][j]=read(),S[i][j]=S[i][j-1]+a[i][j],S2[i][j]=S2[i-1][j]+a[i][j];
    memset(ansN,-0x3f,sizeof ansN);memset(ansI,-0x3f,sizeof ansI);
    int x=1,s=0;
    init_h(1,h[x]);init_h(2,h[s]);
    F(j,2,m) {
        F(l,1,n) F(r,l,n) Z(h[s][l][r][0],h[x][l][r][0]+S2[r][j]-S2[l-1][j]),Z(h[s][l][r][2],h[x][l][r][2]+S2[r][j]-S2[l-1][j]);
        F(l,1,n) UF(r,n,1) Z(h[x][l][r][0],h[x][l][r+1][0]);
        F(l,1,n) F(r,l,n) Z(h[s][l][r][1],h[x][l][r+1][0]+S2[r][j]-S2[l-1][j]);
        F(r,1,n) UF(l,n,1) th[l][r]=max(h[x][l][r][1],th[l+1][r]);
        F(r,1,n) F(l,1,n) Z(h[x][l][r][1],h[x][l-1][r][1]);
        F(l,1,n) F(r,l,n) Z(h[s][l][r][2],th[l+1][r]+S2[r][j]-S2[l-1][j]);
        F(l,1,n) {
            int res=h[x][l][l-1][1];
            F(r,l,n) Z(res,h[x][l][r][1]),Z(h[s][l][r][1],res+S2[r][j]-S2[l-1][j]);
        }
        swap(x,s);init_h(j+1,h[s]);
        F(l,1,n) F(r,l,n) Z(ansN[j],h[x][l][r][2]);
    }
    x=1,s=0;
    init_f(m,f[x]);init_f(m-1,f[s]);
    UF(j,m-1,1) {
        F(l,1,n) F(r,l+2,n) Z(f[s][l][r][0],f[x][l][r][0]+a[r][j]+a[l][j]),Z(f[s][l][r][1],max(f[x][l][r][1],f[x][l][r][0])+S2[r][j]-S2[l-1][j]),Z(f[s][l][r][2],max(f[x][l][r][2],f[x][l][r][1])+a[r][j]+a[l][j]);
        swap(x,s);init_f(j-1,f[s]);
        F(l,1,n) F(r,l+2,n) Z(ansI[j],f[x][l][r][2]);
    }
    F(i,1,m) Z(ansN[i],ansN[i-1]);
    UF(i,m,1) Z(ansI[i],ansI[i+1]);
    x=1,s=0;
    init_g(1,g[x]);init_g(2,g[s]);
    F(i,2,n) {
        F(l,3,m) F(r,l+2,m) Z(g[s][l][r][1],max(g[x][l][r][1],g[x][l][r][0])+a[i][l]+a[i][r]),Z(ans,0ll+g[x][l][r][1]+S[i][r]-S[i][l-1]+ansN[l-2]+ansI[r+2]);
        swap(x,s);init_g(i+1,g[s]);
    } cout<<ans<<endl;
	return 0;
}
