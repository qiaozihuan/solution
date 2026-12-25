# 序言
第 $1$ 道认真做出来的黑色题。

~~没想到八年多了还能交题解~~。

本篇题解中，以左上角作为 $(1,1)$，区间 $l\sim r$ 指的是一列中上端点为 $l$ ,下端点为 $r$ 的区间。
# 题意翻译
我认为本题对写字的限制还是挺绕的，故在此总结一下写字的要求。
![](https://cdn.luogu.com.cn/upload/image_hosting/cnvm6kj8.png)
![](https://cdn.luogu.com.cn/upload/image_hosting/itdx9cuf.png)
![](https://cdn.luogu.com.cn/upload/image_hosting/6ptkgn6c.png)
**并且每个字母之间必须至少有一列空白**。总体来说，就是要求你写出来的字得是 NOI 的形状。
# 算法分析
本题数据范围有个特殊的点，$n,m$ 不是一个量级。而且我们发现可以**把每个字母竖着划分为3个部分**。
![](https://cdn.luogu.com.cn/upload/image_hosting/zkn2e5qe.png)
这样我们就可以统一以每一列的视角来看这个问题。每个字母三个部分一共九个部分，再加上 NO、OI 之间的空白，每一列有 $11$ 种情况。由于**每一列选择哪些方格写字受且仅受前一列的影响**，所以满足最优子结构性和无后效性，可以使用动态规划。枚举每一列，枚举所有可能的区间，进行状态转移。
# 状态设计
根据上文我们可以设 $N_1(i,l,r)$ 表示前 $i$ 列，第 $i$ 列是 N 左边的竖选择 $l\sim r$ 这几个格子，所能获得的最大幸运值，其他的类似。O 中间部分，I 两边部分由于空心，则改定义为选择 $l,r$ 两个格子。$W_1,W_2$ 是当列为 NO，OI 之间的空白时最大的幸运值。第一维可以滚动数组优化掉。
# 状态转移
转移还是比较简单的。先做前缀和 $s(l,r)=\sum_{i=l}^rluck_i$。结合对写字的限制模拟即可。这里我以最难的一部分，N 的中间斜杠的部分举例。

本列作为 N 中间的斜杠，那么前一列有两种情况。

- 前一列是 N 的左边一竖
$$N_2(i,l,r)=\max_{j=r+1}^n{N_1(i-1,l,j) }+s(l,r)$$
- 前一列是 N 中间斜杠
$$N_2(i,l,r)=\max_{a\in [1,l],b\in [l-1,r]}N_2(i-1,a,b)+s(l,r)$$

其他部分类似。
# 优化
如何快速转移有些难度。首先要前缀和记录一段区间的幸运值，其次对于转移式中的 max 操作，定义辅助数组
$$ mxN_2(l,r)=\max_{k=1}^l N_2(k,r)$$
则可以
$$ mxN_2(l,r)=\max(mxN_2(l-1,r),N_2(l,r))$$
递推转移，这样计算时只需
$$N_2(l,r)=\max_{k=l-1}^{r}mxN_2(l,k)$$
新建一变量记录前缀最大值即可。
时间复杂度 $O(n^2m)$。
# 注意事项
滚动数组的动态规划，一定要注意转移的顺序。
# 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
template<typename T>void read(T &x){
	x=0;int f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
	x*=f;
}
template<typename T,typename ...Args>
void read(T &x,Args &...rest){read(x);read(rest...);}
const int N=155,M=505,INF=2e9;
int n,m,luck[N][M],sum[N],pre=0,cur=1;
int N1[N][N],N2[N][N],N3[N][N];
int O1[N][N],O2[N][N],O3[N][N];
int I1[N][N],I2[N][N],I3[N][N];
int mx_N1[N][N],mx_N2[N][N];
int W1=-INF,W2=-INF,ans=-INF;
inline int s(int l,int r){return sum[r]-sum[l-1];}
inline void chkmax(int &a,int b){if(b>a)a=b;}
int main(){
    read(n,m);
    for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)read(luck[i][j]);
    memset(N1,128,sizeof(N1));memset(N2,128,sizeof(N2));memset(N3,128,sizeof(N3));
    memset(O1,128,sizeof(O1));memset(O2,128,sizeof(O2));memset(O3,128,sizeof(O3));
    memset(I1,128,sizeof(I1));memset(I2,128,sizeof(I2));memset(I3,128,sizeof(I3));
    memset(mx_N1,128,sizeof(mx_N1));memset(mx_N2,128,sizeof(mx_N2));
    #define rep(i,a,b) for(int i=a;i<=b;i++)
    #define per(i,a,b) for(int i=a;i>=b;i--)
    rep(i,1,m){
        rep(j,1,n)sum[j]=sum[j-1]+luck[j][i];
        rep(l,1,n)rep(r,l+2,n)I3[l][r]=max(I3[l][r],I2[l][r])+s(l,l)+s(r,r);
		rep(l,1,n)rep(r,l+2,n)chkmax(ans,I3[l][r]);
        rep(l,1,n)rep(r,l+2,n)I2[l][r]=max(I1[l][r],I2[l][r])+s(l,r);
        rep(l,1,n)rep(r,l+2,n)I1[l][r]=max(W2,I1[l][r])+s(l,l)+s(r,r);
        rep(l,1,n)rep(r,l+2,n)chkmax(W2,O3[l][r]);
        rep(l,1,n)rep(r,l+2,n)O3[l][r]=O2[l][r]+s(l,r);
        rep(l,1,n)rep(r,l+2,n)O2[l][r]=max(O1[l][r],O2[l][r])+s(l,l)+s(r,r);
        rep(l,1,n)rep(r,l+2,n)O1[l][r]=W1+s(l,r);
        rep(l,1,n)rep(r,l+1,n)chkmax(W1,N3[l][r]);
        rep(r,1,n){
            int _max=-INF;
            per(l,r-1,1){
                chkmax(_max,N2[l+1][r]);
                N3[l][r]=max(_max,N3[l][r])+s(l,r);
            }
        }       
        rep(l,1,n){
            int _max=mx_N2[l-1][l-1];
            rep(r,l,n){
                chkmax(_max,mx_N2[l][r]);
                N2[l][r]=max(mx_N1[l][r+1],_max)+s(l,r);
            }
        }
        rep(l,1,n)rep(r,l+1,n)N1[l][r]=max(N1[l][r],0)+s(l,r);
        rep(l,1,n)per(r,n,l+1)mx_N1[l][r]=max(mx_N1[l][r+1],N1[l][r]);
        rep(r,1,n)rep(l,1,r)mx_N2[l][r]=max(mx_N2[l-1][r],N2[l][r]);
    }
    printf("%d\n",ans);
    return 0;
}
```
