## 前置知识

动态规划

[矩阵快速幂](https://www.luogu.com.cn/problem/solution/P3390)

[矩阵快速幂加速递推](https://www.luogu.com.cn/problem/solution/P1962)

## 题面展示

求满足下列条件的数列的数量：

- 长度为 $n$；
- 每个数均为正整数，且在 $[1,m]$ 区间内。
- 所有数的和是 $p$ 的倍数。
- 数列中有至少一个质数。

## 题目思路

数据范围中 $n \le 10^9$，似乎难以下手，让我们先从朴素做法入手。

容易想到动态规划。

**设计状态：**

设 $f_{i,j}$ 为满足下列条件的数列的数量：
- 长度为 $i$；
- 每个数均为正整数，且在 $[1,m]$ 区间内；
- 所有数的和在模 $p$ 意义下同余于 $j$。

设 $g_{i,j}$ 为满足下列条件的数列的数量：
- 长度为 $i$；
- 每个数均为正整数，且在 $[1,m]$ 区间内；
- 所有数的和在模 $p$ 意义下同余于 $j$；
- 区间中没有质数。

显然，我们想要的答案是 $f_{n,0} - g_{n,0}$。

**初始状态：**

$f_{1,i} = \sum \limits_{k=1}^m [k \equiv i]  \pmod p$

$g_{1,i} = \sum \limits_{k=1}^m [k \notin \mathbb P][k \equiv i] \pmod p$

这两个式子由定义就可以得到：

我们取第一个数，显然直接取一个模 $p$ 同余于 $i$ 的整数不就好了。



**状态转移：**

以 $f_{i,j}$ 的转移为例，假设我们把前 $i-1$ 位都处理好了，我们第 $i$ 位显然要放一个 $[1,m]$ 中的正整数，放的数称为 $k$。

那么既然我们放了一个 $k$ 以后，数列之和模 $p$ 的值变成了 $j$，那么前 $i-1$ 位之和模 $p$ 的值必然是 $(j-k)\mod p$。

（因为 $j-k$ 可能是负数，代码里需要写成 `((j-k)%p+p)%p`。）

因此我们就可以得出转移方程：

$$f_{i,j}=  \sum \limits_{k=1}^m f_{i-1,(j-k)\mod p}$$

同理地 $g_{i,j}$ 的转移方程是：

$$g_{i,j}=  \sum \limits_{k=1}^m [k \notin \mathbb P]g_{i-1,(j-k)\mod p}$$

这样朴素地 dp 可以得到 $20$ 分。

**优化1：**

（这个优化不能多拿分，它的目的是方便后续处理）

注意到当 $m$ 远大于 $p$ 时，$f_{i-1,x}$ 会在数组中出现很多次，我们可以将它们整合起来。

我们可以预处理出：

$\text{total}_i = \sum \limits_{k=1}^m [k \equiv i] \pmod p$

$\text{compo}_i = \sum \limits_{k=1}^m [k \notin \mathbb P][k \equiv i] \pmod p$

$\text{total}_i$ 的意义为：$[1,m]$ 的整数中，模 $p$ 余 $i$ 的数的数量。

$\text{compo}_i$ 的意义为：$[1,m]$ 的整数中，模 $p$ 余 $i$ 的**非质数**的数量。

这两个数组预处理起来比较方便，预处理完以后，状态转移方程可以变成下面这个看着更舒服的样子：

$$f_{i,j}=  \sum \limits_{k=0}^{p-1} f_{i-1,k} \times \text{total}_{(j-k)\mod p}$$

$$g_{i,j}=  \sum \limits_{k=0}^{p-1} g_{i-1,k} \times  _{(j-k)\mod p}$$

当然初始状态也简化了，非常清爽：

$f_{1,i} = \text{total}_i$

$g_{1,i} = \text{compo}_i$

没反应过来的可以往前翻初始状态，和两个数组的定义对照一下。

**优化2：**

由于 $n$ 实在是太大了，我们不禁可以联想到**矩阵快速幂加速递推**。当然这里应该叫**矩阵快速幂加速** **dp** 了。

首先，我们形象地把 $f$ 数组和 $g$ 数组的每一行形象地转化成一个行向量（现阶段我们可以这样形象地理解：行向量就是只有 $1$ 行的矩阵）：

定义 $F_i = \begin{bmatrix} f_{i,0} & f_{i,1} & \dots & f_{i,p-1} \end{bmatrix}$，

$G_i = \begin{bmatrix} g_{i,0} & g_{i,1} & \dots & g_{i,p-1} \end{bmatrix}$。

接下来，我们可以变形一下状态转移方程，将数组 $\text{total}$ 和 $\text{compo}$ 都变成矩阵，顺便下标里的 $(j-k)\mod p$ 没了，转移方程也会更加清爽：

定义 $\text{Total}_{i,j} = \text{total}_{(j-i) \mod p}$，

$\text{Compo}_{i,j} = \text{compo}_{(j-i) \mod p}$。

这样以后，我们就可以重新梳理 dp 的初始状态了：

$$F_1 = \begin{bmatrix} \text{total}_0 & \text{total}_1 & \dots & \text{total}_{p-1} \end{bmatrix}$$

$$G_1 = \begin{bmatrix} \text{compo}_0 & \text{compo}_1 & \dots & \text{compo}_{p-1} \end{bmatrix}$$

转移方程方面，我们先整理一下原方程：

$$f_{i,j}=  \sum \limits_{k=0}^{p-1} f_{i-1,k} \times \text{Total}_{k,j}$$

$$g_{i,j}=  \sum \limits_{k=0}^{p-1} g_{i-1,k} \times  \text{Compo}_{k,j}$$

这不就是矩阵乘法的公式吗！

用矩阵的方法写就是这个令人舒适的式子了：

$$F_i=  F_{i-1} \times \text{Total}$$

$$G_i= G_{i-1} \times  \text{Compo}$$

矩阵的通项公式是：

$$F_n=  F_{1} \times \text{Total}^{n-1}$$

$$G_n= G_{1} \times  \text{Compo}^{n-1}$$

最后别忘了我们要的是什么：$f_{n,0} - g_{n,0}$，它们分别就是 $F_n$ 和 $G_n$ 的首项。

## 核心代码展示

- 矩阵 & 快速幂

```cpp
struct Matrix{
    int a[105][105];
    Matrix(){memset(a,0,sizeof(a));}
    int* operator [](int index){
        return a[index];
    }
    Matrix operator *(Matrix b){
        Matrix ans;
        for (int i=0;i<100;i++){
            for (int j=0;j<100;j++){
                for (int k=0;k<100;k++){
                    ans[i][j]+=a[i][k]*b.a[k][j]%M;
                    ans[i][j]%=M;
                }
            }
        }
        return ans;
    }
}F,G,T,C;

Matrix qpow(Matrix a,int b){
    if (b==1)return a;
    if (b&1)return qpow(a,b^1)*a;
    Matrix tmp=qpow(a,b>>1);
    return tmp*tmp;
}
```

- 预处理

```cpp
void init(){
    //预处理出质数
    for (int i=2;i<=m;i++){
        ispr[i]=true;
    }
    for (int i=2;i<=m;i++){
        if (ispr[i]){
            for (int j=i*i;j<=m;j+=i){
                ispr[j]=false;
            }
            //if (i>=100000)cout<<i<<" "<<i*i<<endl;
        }
    }
    for (int i=1;i<=m;i++){
        ++total[i%p];
        if (!ispr[i])++compo[i%p];
    }
}
void initMatrix(){
    for (int i=0;i<p;i++){
        for (int j=0;j<p;j++){
            T[i][j]=total[(j-i+p)%p];
            C[i][j]=compo[(j-i+p)%p];
        }
        F[0][i]=total[i];
        G[0][i]=compo[i];
    }
}
```

- 主函数

```
cin>>n>>m>>p;
init();
initMatrix();
if (n==1)cout<<(F[0][0]-G[0][0]+M)%M<<endl;
if (n>=1)cout<<((F*qpow(T,n-1))[0][0]-(G*qpow(C,n-1))[0][0]+M)%M<<endl;
return 0;
