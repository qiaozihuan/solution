# 前言

来推广一下[另一题](https://www.luogu.com.cn/problem/CF1705F)中[题解](https://www.luogu.com.cn/article/ht6dfq1v)的做法。

构造矩阵的方法很神奇！

# 解题

由于我太蒻了，所以没有一步一步深入思考过程，就直接给构造方法了，见谅。

## 初步转化

原题意可以转化为：现在有一个未知的长度为 $n$ 的 $01$ 向量 $T$，需要构造一个 $q\times n$ 的 $01$ 矩阵 $B$ 使得我们能够求出该向量。

对于两个数 $a,b\in\{0,1\}$，$[a=b]$ 并不好直观表达，考虑转化为加减乘：$[a=b]=1-(a+b)+2ab$。

$a+b$ 一项在下面的问题中，可以额外花费一次机会并对询问的值求和得到，$1$ 的累加即为长度。

## 解法一

考虑一个弱一些的问题：$B$ 矩阵允许出现 $-1$。此时令其为 $A$。

那么 $n=1$ 时，$q=1$ 即可解决，此时 $A$ 可以任取为 $(0)$ 或 $(1)$。

考虑如下构造：

$$A^\prime=\begin{vmatrix}A&-A&I\\A&A&0\end{vmatrix},q^\prime=2q,n^\prime=q+2n$$

其中 $I$ 表示单位矩阵，$0$ 表示全 $0$ 的矩阵。

在递归求解时，将第 $i$ 行和第 $i+q$ 行的结果进行配对，相加的二进制位表示对应在 $I$ 中的答案，减去后，解二元一次方程组即可向两个 $q\times n$ 的小矩阵进行递归。

值得注意的是，在实际求解中，$-A$ 部分的负号需要关注，不要忽略，具体参考代码。

分析 $q$ 的规模，考虑作商，由递推关系有 $\frac{n^\prime}{q^\prime}=\frac{n}{q}+\frac{1}{2}$。

则可以用 $\log{q}$ 来刻画该常数，则有 $\frac{n}{q}=\frac{1}{2}\log{q}+1$。

:::info[一些数学分析]
变形有 $8n=4q\log{4q}$，令 $n^\prime=8n,q^\prime=4q$，即为 $n^\prime=q^\prime\log{q^\prime}$。（形式上整齐一些）

很遗憾，这是一个超越方程，难以直接给出准确结果，考虑放出一个上界。

首先猜测 $q^\prime=\frac{n^\prime}{\log{n^\prime}}$，然而 $\frac{n^\prime}{\log{n^\prime}}\log{\frac{n^\prime}{\log{n^\prime}}}<\frac{n^\prime}{\log{n^\prime}}\log{n^\prime}=n$。

不妨直接设法把 $\log{\frac{n^\prime}{\log{n^\prime}}}$ 消去，考虑 $q^\prime=\frac{n^\prime}{\log{n^\prime}-\log{\log{n^\prime}}}$，

则 $q^\prime\log{q^\prime}>\frac{n^\prime}{\log{n^\prime}-\log{\log{n^\prime}}}\log{\frac{n^\prime}{\log{n^\prime}}}=n^\prime$，是一个满足条件的上界。

对应为 $n,q$ 即为：$q<\frac{2n}{3+\log{n}-\log{\log{8n}}}$，据此得：$q$ 的规模为 $O(\frac{n}{\log{n}})$。
:::

然而我们能取到的 $q$ 形如 $2^k$，可以通过代码打表，按递推式递推即可，取 $n$ 的时候可以向上取更大的，然后补齐即可。

补齐时，询问需要截断过多的部分，然后可以假装后面的都是 $0$，据此进行数学推导，不影响结果。

## 解法二

现在不允许出现 $-1$，则 $n=1$ 时，我们可以考虑用 $q=2$ 来解决。

:::info[注]
虽然 $q=1$ 也足以解决，但是 $q=2$ 时，递归形式更整齐，最后可以发现且仅仅少问了一列的结果。
:::

考虑如下构造：有一个 $q\times n$ 的矩阵 $B$，一个 $q\times n_A$ 的矩阵 $A$，其中 $n_A=\frac{1}{2}q\log{q}+q$，则：

$$B^\prime=\begin{vmatrix}B&A_1\\B&A_2\end{vmatrix},n^\prime=n+n_A,q^\prime=2q$$

其中 $A_1,A_2$ 满足 $A_1-A_2=A$，一种可行的构造方式：$A$ 为 $1$ 时，$A_1$ 对应位为 $1$；为 $-1$ 时，$A_2$ 对应位为 $1$。否则设置为 $0$。

递归求解时，将第 $i$ 行与第 $i+q$ 行的结果配对相减，即可得到 $A$ 的结果，先递归求解 $A$，再回代消元，再递归求解 $B$。

在运行过程中，每个位置只会被操作 $O(1)$ 次（赋值，消去），故算法时间复杂度为 $O(nq)$。

操作次数 $q$ 满足：$\frac{n^\prime}{q^\prime}=\frac{n}{2q}+\frac{\log{q}}{4}+\frac{1}{2}$，若令 $r_i=\frac{n}{q}$ 即有：$r_{i+1}=\frac{r_i}{2}+\frac{i}{4}+\frac{1}{2}$，边界为 $r_1=\frac{1}{2}$。

通过一些数学手段有：$2^xr_x=2r_1+\sum_{i=1}^{x-1}2^i(\frac{i}{2}+1)=x2^{x-1}$，故 $\frac{n}{q}=\frac{\log{q}}{2}$，

给出一个 $q$ 的上界：$q<\frac{2n}{\log{2n}-\log{\log{2n}}}$，规模为 $O(\frac{n}{\log{n}})$。

在此题中，取 $q=256,n=1024$，即可用 $257$ 次求解出 $1024$ 个位置（多的一次是查询总和），空间上可以接受，总次数也很宽裕（本题界限很松）。

# 实现

注意构造矩阵只需要构造一次，常数会小一些。

:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;

extern "C" {
extern int ask(int m,vector<int>w,vector<bool>ans);

vector<bool>res,S,T;//res 是临时的答案，最后转存到 T 中
vector<int>Q;

int QA[15],QB[15],tot,cntA[260],cntB[260];
int A[260][1050],B[260][1050],ret;

void buildA(int lq){//lq ->log q
    if(lq==0) return A[1][1]=1,void();
    buildA(lq-1);int q=1<<lq-1,m=QA[lq-1];
    for(int i=1;i<=q;i++){//这里的 q 是一半
        for(int j=1;j<=m;j++) A[i][j+m]=-A[i][j];
    }
    for(int i=1;i<=q;i++){
        for(int j=1;j<=m;j++) A[i+q][j]=A[i][j];
        for(int j=1;j<=m;j++) A[i+q][j+m]=A[i][j];
    }
    for(int i=1;i<=q;i++) A[i][i+m+m]=1;//单位矩阵
}

void buildB(int lq){
    if(lq==0) return;
    buildB(lq-1);int q=1<<lq-1,m=QB[lq-1];
    for(int i=1;i<=q;i++){
        for(int j=1;j<=m;j++) B[i+q][j]=B[i][j];
    }
    for(int i=1;i<=q;i++){
        for(int j=1;j<=QA[lq-1];j++){
            B[i][j+m]=0,B[i+q][j+m]=0;
            if(A[i][j]==1) B[i][j+m]=1;
            else if(A[i][j]==-1) B[i+q][j+m]=1;
        }
    }
}

void solveA(int L,int R,int lq){//L:在 res 上的偏移，R:在 A 上的偏移
    if(lq==0) return res[L+R+1]=(bool)(A[1][R+1]*cntA[1]),void();
    int q=1<<lq-1,m=QA[lq-1];
    for(int i=1,t,x,u=(m<<1)+R;i<=q;i++){
        t=(A[i][u+i]*(cntA[i+q]+cntA[i]))&1;
        x=cntA[i]-A[i][u+i]*t,cntA[i]=(x+cntA[i+q])/2;
        cntA[i+q]=-(cntA[i+q]-x)/2,res[L+u+i]=(bool)t;
    }
    solveA(L,R,lq-1);
    for(int i=1;i<=q;i++) cntA[i]=cntA[i+q];
    solveA(L,R+m,lq-1);
}

void solveB(int lq){
    if(lq==0) return res[0]=(bool)(cntB[1]*B[1][1]),void();
    int q=1<<lq-1,m=QB[lq-1];
    for(int i=1;i<=q;i++) cntA[i]=cntB[i]-cntB[i+q];
    solveA(m-1,0,lq-1);//L -1 表示 0 开始下标
    for(int i=1;i<=q;i++){
        for(int j=1;j<=QA[lq-1];j++) cntB[i]-=res[j+m-1]*B[i][j+m];
    }
    solveB(lq-1);
}

void solve(int L,int R){
    int n=R-L+1,lq=lower_bound(QB,QB+10,n)-QB;
    res.clear(),Q.clear(),S.clear();
    res.resize(n),S.resize(n);
    for(int i=L;i<=R;i++) Q.emplace_back(i);
    for(int i=0;i<n;i++) res[i]=0,S[i]=1;
    int tot=ask(n,Q,S),q=1<<lq;
    for(int i=1,c=0;i<=q;i++,c=0){
        for(int j=0;j<n;j++) S[j]=B[i][j+1],c+=B[i][j+1];
        ret=ask(n,Q,S),cntB[i]=(tot+ret+c-n)/2;
    }
    solveB(lq);
}

void subtask(int n){
    QA[0]=1;
    // QB[0]=1;//这里可以测试一下
    for(int i=1;i<=10;i++) QA[i]=QA[i-1]*2+(1<<i-1);
    for(int i=1;i<=10;i++) QB[i]=QB[i-1]+QA[i-1];
    buildA(7),buildB(8);
    for(int l=1,r;l<=n;l=r+1){
        r=min(l+1023,n),solve(l,r);
        for(int i=l,j=0;i<=r;i++,j++) T[i-1]=res[j];
    } 
}

vector<bool> work(int n){
    T.resize(n);
    if(n<=60000){//避免一些 corner case
        for(int i=1;i<=n;i++) T[i-1]=(bool)ask(1,{i},{1});
    }
    else subtask(n);
    return T;
}
}
```
:::
