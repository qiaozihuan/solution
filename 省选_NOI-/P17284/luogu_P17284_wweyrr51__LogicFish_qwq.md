非常好 DP，使我的大脑旋转。  
这题很考验注意力和思维力，是道不错的训练题。
## 思路
:::info[观前须知]{open}
这里较为详细地记录着我的推敲过程，希望能展现大佬们“一眼就能注意到”的转移方程们都是怎么推到得知的。
:::
感性的复述一下“操作”，就是把一个位置 $i$ 两边的值“堆”到 $i$ 上。因此每次操作后这个值是**只增不减**的，而且两边会出现两个 $0$。  
直觉告诉我，这个 $0$ 很关键。多模拟几次后，发现一个性质：当 $p_{i}\gt 1$ 时，$p_{i-1}=p_{i+1}=0$ 是恒成立的。这个比较废话，但是很重要。  
另一个更加显然的性质是：$p_{i}$ 的总和不变，永远是 $n$。~~谁能想到呢，这句废话竟然是做题的关键。~~  
然后，普通的枚举做法想不到，同时 $n\le 8\times 10^{3}$，这么小的数据很难不让我 DP 啊！所以难点在设计状态和转移方程上。  
首先如果不看乘以 $x_{i}$ 的限制，我们只管序列 $p$ 有多少种。如果多模拟几下，就会发现：对于某一个 $t$，$n=t$ 和 $n=t-1$ 的方案有高度的相似性。所以 DP 数组 $dp$ 的第一维，用来记录“当前枚举到序列第 $i$ 位，即 $p_{i}$”。  
然后，我说过要抓住不变量：**$\bm{p}$ 的总和不变**。然后，我们发现，随便把这个序列劈成两半，两半的算法差不多，我们只需要判断“两边哪些结果可以加一块”就行了。因此，我们可以枚举“给左边这一半分多少余额”。就是说，到第 $i$ 位为止，$\displaystyle\sum_{x=1}^{i}{p_{x}}$ 是多少（左边 $i$ 个能用到多少）。  
还有别的性质能拿来用吗？当然，这就是我上文说过的：**所有 $\bm{p_{i}\gt 1}$ 的点，左右两侧必然是 $\bm{0}$**。此外，如果 $p_{i}=1$，那必然是没动过这个点（我说过，每次操作值**只增不减**），所以左右两边到底是啥值，是没有影响的。因此，考虑再开第三维，用 $0,1,2$ 标记 $p_{i}$ 的值是 $0,1$ 或者 $\gt 1$ 的值。  
总结：$dp_{i,j,0/1/2}$ 表示考虑到第 $i$ 位，前 $i$ 的 $p$ 总和是 $j$，且这一位是 $0\operatorname{or}1\operatorname{or}\gt1$ 的数字，这种情况下的方案数。再乘上 $a_{i}$，就是答案数。  
对了，初始化是 $dp_{0,0,0}=1$，其它为 $0$。  
写出这些转移方程：
$$
dp_{i,j,0}=dp_{i-1,j,0}+dp_{i-1,j,1}+dp_{i-1,j,2}\\
dp_{i,j,1}=\left([j\gt 0]\times dp_{i-1,j-1,0}+[j=i]\times dp_{i-1,j-1,1}\right)\times a_{i}\\
dp_{i,j,2}=\sum_{k=\bm{2}}^{j}{(dp_{i-1,j-k,0}\times a_{i}^{k})}
$$
下面我来一个个解释。  
- $dp_{i,j,0}$ 这一行，因为 $p_{i}=0$，所以对前一位没啥限制。
- $dp_{i,j,1}$ 这一行，前面 $j\gt 0$ 判断 $j$ 前面有没有东西，不然取不到前面为 $0$ 的情况；  
这个 $j=i$ 的判断是有说法的，它表示“前面的那个 $1$ 确实没被动过”。什么意思？因为只有前面分配的值 $j$ 正好能填上这 $i$ 个空，不多也不少，才能保证能得到连续的 $1$。
你问我 $[\dots,1,0,1,\dots]$ 的情况怎么处理？算在 $dp_{i-1,j,0}$ 里了啊。
- $dp_{i,j,2}$ 这一行，首先前面这个数只能是 $0$，不懂的看看上文。其次我们要给这一位的数分配 $k\bm{\gt 1}$ 的值，因此前面的只能使用 $j-k$ 的分配结果。

核心就这么多，DP 方程还是很好推的，对着公式敲一遍就会得到 $O(n^{3})$ 的算法和前 $45\operatorname{pts}$。
:::success[Code (45 only)]
```cpp
#define int long long
#define rep(v,s,e) for(int v=(s);v<=(e);v++)
#define dec(v,e,s) for(int v=(e);v>=(s);v--)
const int MAXN=8e3,MOD=1e9+7;
int n,a[MAXN+5],ans;
int dp[2][MAXN+5][3];
inline int Zip(int i){return i&1;}
inline int Pre(int i){return Zip(i)^1;}
inline int qpow(int x,int y);
//...
//以下为核心代码
void Solve(){
    dp[0][0][0]=1;
    if(n==1) return;
    rep(i,1,n) rep(j,0,n){
        dp[Zip(i)][j][0]=(dp[Pre(i)][j][0] + dp[Pre(i)][j][1] + dp[Pre(i)][j][2])%MOD;
        dp[Zip(i)][j][1]=((j>0)*dp[Pre(i)][j-1][0] + (j==i)*(dp[Pre(i)][j-1][1])) *a[i]%MOD;//省去判断
        dp[Zip(i)][j][2]=0;
        rep(k,2,j) (dp[Zip(i)][j][2]+=dp[Pre(i)][j-k][0] * qpow(a[i],k))%=MOD;//暴力写一遍
    }
    (ans=dp[Zip(n)][n][0] + dp[Zip(n)][n][1] + dp[Zip(n)][n][2])%=MOD;
}
void Answer(){
    std::cout<<ans;
}
inline int qpow(int x,int y){//快速幂板子
    int res=1;
    if(x==0) return y==0;
    while(y){
        if(y&1) (res*=x)%=MOD;
        (x*=x)%=MOD,y>>=1;
    }
    return res%MOD;
};
```
:::
## 优化
瓶颈显然在对 $dp_{i,j,2}$ 的处理上，我们用了一整个循环加上去。现在对这个略显丑陋的式子进行改写：
$$
\begin{equation}\begin{split}
dp_{i,j,2}&=\sum_{k=2}^{j}{(dp_{i-1,j-k,0}\times a_{i}^{k})}
\end{split}\end{equation}
$$
我们用 $t$ 替代 $j-k$：
$$
\begin{equation}\begin{split}
dp_{i,j,2}&=\sum_{t=0}^{j-2}{(dp_{i-1,t,0}\times a_{i}^{j-t})}\\
&=a_{i}^{j}\sum_{t=0}^{j-2}{(dp_{i-1,t,0}\times a_{i}^{-t})}
\end{split}\end{equation}
$$
把 $a_{i}^{j}$ 提出来有点多了，会把 $a_{i}$ 上面的指数变成负数，用 $a_{i}^{2}$ 试试，这样就能把 $a_{i}$ 的指数里凑一个 $j-2$ 出来：
$$
\begin{equation}\begin{split}
dp_{i,j,2}&=\sum_{t=0}^{j-2}{(dp_{i-1,t,0}\times a_{i}^{j-t})}\\
&=a_{i}^{2}\sum_{t=0}^{j-2}{(dp_{i-1,t,0}\times a_{i}^{j-2-t})}
\end{split}\end{equation}
$$
我们再用 $u$ 替换 $j-2$：
$$
\begin{equation}\begin{split}
dp_{i,j,2}&=a_{i}^{2}\sum_{t=0}^{j-2}{(dp_{i-1,t,0}\times a_{i}^{j-2-t})}\\
&=a_{i}^{2}\sum_{t=0}^{u}{(dp_{i-1,t,0}\times a_{i}^{u-t})}
\end{split}\end{equation}
$$
至此，我们得到了这个神奇的东西，使得 $dp$ 与 $a_{i}$ 都是恰好 $u+1$ 项。如此一来我们就可以用两个数组相乘快速得出来。定义辅助数组 $g_{t}$，使得：
$$
\begin{equation}\begin{split}
g_{u}&=\sum_{t=0}^{u}{(dp_{i-1,t,0}\times a_{i}^{u-t})}\\
&=\sum_{t=0}^{u-1}{(dp_{i-1,t,0}\times a_{i}^{u-t})}+(dp_{i-1,u,0}\times a_{i}^{u-u})\\
&=\sum_{t=0}^{\bm{u-1}}{(dp_{i-1,t,0}\times a_{i}^{\bm{u-1}-t}\times a_{i})}+(dp_{i-1,u,0}\times a_{i}^{0})\\
&=a_
{i}\sum_{t=0}^{\bm{u-1}}{(dp_{i-1,t,0}\times a_{i}^{\bm{u-1}-t})}+(dp_{i-1,u,0}\times a_{i}^{0})\\
&=a_{i}\times g_{u-1}+dp_{i-1,u,0}
\end{split}\end{equation}
$$
这里是把和的最后一项 $t=u$ 拿出来，化简的过程，发现正好是个递推式，可以 $O(n)$ 求解；同时，在 $(3)$ 式中：
$$
\begin{equation}\begin{split}
dp_{i,j,2}&=a_{i}^{2}\sum_{t=0}^{j-2}{(dp_{i-1,t,0}\times a_{i}^{j-2-t})}\\
&=a_{i}^{2}\times g_{j-2}
\end{split}\end{equation}
$$
自此，我们就压缩了一个循环嵌套——也就是，预处理拆分出总和的递推式，然后再把 $dp$ 顺着推出来。这样，我们就成功的用 $O(n^{2})$ 的复杂度过了这题。
## 代码
:::success[AC Code]
```cpp
//Someone tell Vedal there is a problem with my AI.
#include<iostream>
#include<cstdio>
//#include<vector>
#define int long long
#define rep(v,s,e) for(int v=(s);v<=(e);v++)
#define dec(v,e,s) for(int v=(e);v>=(s);v--)
const int MAXN=8e3,MOD=1e9+7;
int n,a[MAXN+5],ans;
int dp[2][MAXN+5][3];
int tmp[MAXN+5];
inline int Zip(int i){return i&1;}
inline int Pre(int i){return Zip(i)^1;}
inline int qpow(int x,int y);
void Init(),PreSolve(),Input(),Solve(),Answer(),AC();
signed main(){
    AC();
    return 0;
}
void Init(){
    std::ios::sync_with_stdio(false),
    std::cin.tie(0),std::cout.tie(0);
    #ifndef ONLINE_JUDGE
    std::freopen("FLIE.in" ,"r",stdin );
    std::freopen("FLIE.out","w",stdout);
    #endif
}
void AC(){
    Init();
    int T=1;
    //T=io.read();
    while(T--){
        PreSolve();
        Input();
        Solve();
        Answer();
    }
}
void PreSolve(){}
void Input(){
    std::cin>>n;
    rep(i,1,n) std::cin>>a[i];
}
void Solve(){
    dp[0][0][0]=1;
    if(n==1) return;
    rep(i,1,n){
        rep(j,0,n)
            dp[Zip(i)][j][0]=(dp[Pre(i)][j][0] + dp[Pre(i)][j][1] + dp[Pre(i)][j][2])%MOD;
        rep(j,0,n)
            dp[Zip(i)][j][1]=((j>0)*dp[Pre(i)][j-1][0] + (j<=i)*(dp[Pre(i)][j-1][1]))*a[i]%MOD;
        rep(j,0,n)//初始化
            dp[Zip(i)][j][2]=0;
        tmp[0]=dp[Pre(i)][0][0];//辅助数组
        rep(j,1,n)
            tmp[j]=((a[i]*tmp[j-1]%MOD) + dp[Pre(i)][j][0])%MOD;//递推式
        rep(j,2,n)
            dp[Zip(i)][j][2]=(tmp[j-2]*a[i]%MOD)*a[i]%MOD;
    }
    (ans=dp[Zip(n)][n][0]+dp[Zip(n)][n][1]+dp[Zip(n)][n][2])%=MOD;
}
void Answer(){
    std::cout<<ans;
}
```
:::
## 注意事项
- 这题显然是要压维的，第 $i$ 位仅仅与第 $i-1$ 位的答案有关。因此，在压维的时候**一定要注意哪一行对应当前，哪一行对应上一次**（可以开两个函数来解决？）。
- 既然压行了，**千万要初始化**，否则会被前几轮的数据污染！
- 注意取模。
