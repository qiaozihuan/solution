## [P3335 [ZJOI2013] 蚂蚁寻路](https://www.luogu.com.cn/problem/P3335)

容易发现围出的形状底部平整，顶部凹凸不平，峰和谷交错排列，共组成了 $2K+1$ 个水平面。既然底部平整，考虑枚举每一行，求以当前行为底的答案。数据范围较小，考虑 dp：

- 要在连续的某些列上选数，考虑把当前列加入状态。
- 有峰和谷的限制，考虑把当前水平面所在行加入状态。
- 要拼出 $2K+1$ 个水平面，考虑把当前已拼出水平面数加入状态。

于是，我们设 $f(i,j,k)$ 为当前列为 $i$，当前水平面所在行为 $j$，当前已拼出水平面数为 $k$，的最大权值和。

考虑转移。设当前枚举到第 $r$ 行，对于 $f(i,j,k)$：

- 可以延长上一列的水平面。
- 可以开一个新的水平面出来：
  - 若 $k$ 为奇数，说明当前水平面是峰，那么上一个水平面要低于当前水平面。
  - 若 $k$ 为偶数，说明当前水平面是谷，那么上一个水平面要高于当前水平面。

即
$$\large
f(i,j,k)=\max\{f(i-1,j,k),t\}+\sum_{h=j}^{r} a_{h,i} \\
$$
其中
$$\large
t=\left\{
\begin{aligned}
& \max_{j<j'\le r} f(i-1,j',k-1) & k\bmod 2=1 \\
& \max_{1\le j'<j} f(i-1,j',k-1) & k\bmod 2=0 \\
\end{aligned}
\right.
$$
预处理 $a$ 的前缀和以及 $f$ 的前缀后缀 $\max$，即可做到单次 $O(1)$ 转移。

考虑初始化。为减少讨论边界，在 $r+1$ 行处假想一个水平面，即令 $\forall 0\le i\le m,f(i,r+1,0)=0$，其余为 $-\infty$ 即可。

考虑统计答案。显然地，对于枚举到的每一行，令 $\displaystyle ans\gets \max\{ans,\max_{1\le i\le m,1\le j\le r} f(i,j,2K+1)\}$ 即可。

时间复杂度 $O(n^2mk)$。

```cpp
#include<iostream>
#include<algorithm>
#include<queue>
#ifdef ONLINE_JUDGE
#define getchar() (p_==q_&&(q_=(p_=b_)+fread(b_,1,s_,stdin),p_==q_)?-1:*p_++)
#define putchar(x_) ((r_-o_<s_)?(*r_++=x_):(fwrite(o_,r_-o_,1,stdout),r_=o_,*r_++=x_))
bool t_=(std::cin.tie(0),std::cout.tie(0),std::ios_base::sync_with_stdio(0));
#endif
using namespace std;constexpr signed s_=1<<20;char b_[s_],o_[s_],*p_=b_,*q_=b_,*r_=o_;struct _{~_(){fwrite(o_,r_-o_,1,stdout);}}_;template<class T_>constexpr bool fr(T_&x_)noexcept{x_=0;char c_=0,f_=0;do{if(c_==-1)return 0;if(c_==45)f_=1;c_=getchar();}while(c_<48||c_>57);do{x_=(x_<<1)+(x_<<3)+(c_^48);c_=getchar();}while(c_>47&&c_<58);if(f_)x_=-x_;return 1;}template<class T_>constexpr void fw(T_ x_)noexcept{char d_[40],l_=-1;if(x_<0)x_=-x_,putchar(45);do d_[++l_]=(x_%10)^48;while(x_/=10);do putchar(d_[l_]);while(~--l_);}

#define tomax(a,b) (a=max(a,b))
constexpr int maxn=100+5,maxk=20+5,inf=0x3f3f3f3f;

int n,m,K;
int a[maxn][maxn];
int sum[maxn][maxn];

int f[maxn][maxn][maxk];
#define f(a,b,c) f[a][b][c]

signed main(){
    fr(n),fr(m),fr(K);
    for(int i=1;i<=n;i++)
        for(int j=1;j<=m;j++)
            fr(a[i][j]);
    for(int i=1;i<=m;i++)
        for(int j=1;j<=n;j++)
            sum[i][j]=sum[i][j-1]+a[j][i];
    int ans=-inf;
    for(int r=1;r<=n;r++){
        fill(**f,**end(f),-inf);
        for(int i=0;i<=m;i++)
            f(i,r+1,0)=0;
        for(int i=1;i<=m;i++){
            for(int k=1;k<=2*K+1;k++){
                static int pre[maxn],suf[maxn];
                fill(pre,end(pre),-inf);
                fill(suf,end(suf),-inf);
                for(int j=1;j<=r+1;j++)
                    pre[j]=max(pre[j-1],f(i-1,j,k-1));
                for(int j=r+1;j>=1;j--)
                    suf[j]=max(suf[j+1],f(i-1,j,k-1));
                for(int j=1;j<=r;j++){
                    int s=sum[i][r]-sum[i][j-1];
                    f(i,j,k)=f(i-1,j,k)+s;
                    if(k&1) // 当前是峰
                        tomax(f(i,j,k),suf[j+1]+s);
                    else // 当前是谷
                        tomax(f(i,j,k),pre[j-1]+s);
                    if(k==2*K+1)tomax(ans,f(i,j,k));
                }
            }
        }
    }
    fw(ans);
    exit(0);
}
```
