# 线性规划
## 题意
$n$ 个变量，我们要最大化 $z=\sum_{i=1}^n x_ic_i$，同时满足 $m$ 个约束形如 $\forall i\in [1,m],\sum_{j=1^m} a_{i,j}x_j\le b_j,x_i\ge 0$。

注意到这个不等式烦人，考虑变成等式，将 $b$ 平移 $n$ 位，新加入 $m$ 个变量 $x_{n+1},x_{n+2}\dots x_{n+m}$ 让不等号取等，这些变量称为**基本变量**记作 $S$，初始的 $n$ 个变量称为**非基本变量**记作 $N$，那么限制变为 $\forall i\in[1,m],x_{i+n}=b_{i+n}-\sum_{j=1}^m a_{i,j}x_j,\forall i\in [1,n+m] x_i\ge 0$，同时令 $z=v+\sum_{i=1}^n c_ix_i$，初始 $v=0$，显然这是等价的。

## 举例

假设问题如下：

$$\begin{aligned}
\max \quad & 10x_1 + 12x_2 + 12x_3 \\
\text{subject to} \quad & x_1 + 2x_2 + 2x_3 \le 20, \\
& 2x_1 + x_2 + 2x_3 \le 20, \\
& 2x_1 + 2x_2 + x_3 \le 20, \\
& x_1, x_2, x_3 \ge 0.
\end{aligned}$$

通过添加松弛变量，就得到它的标准形式：

$$\begin{aligned}
\min \quad & -10x_1 - 12x_2 - 12x_3 \\
\text{subject to} \quad & x_1 + 2x_2 + 2x_3 + x_4 = 20, \\
& 2x_1 + x_2 + 2x_3 + x_5 = 20, \\
& 2x_1 + 2x_2 + x_3 + x_6 = 20, \\
& x_1, x_2, x_3, x_4, x_5, x_6 \ge 0.
\end{aligned}$$

假设我们已经有了一组解（$x_1=x_2=x_3=0,x_4=x_5=x_6=20$），该如何扩展呢？在上述例子中，显然可以增加 $x_1,x_2,x_3$ 的值，因为 $\min$ 中 $x_1,x_2,x_3$ 的系数都是负数，所以只要增加就可以减少 $\min$ 从而增大 $\max$，假设增加 $x_1$，那么其最多增加到 $\min(\frac{20}1,\frac{20}2,\frac{20}2)=10$，以上操作可以看成是交换一个基本变量和非基本变量（把 $x_1$ 变成 $10$，$x_5,x_6$ 变成 $0$），假设选择 $x_5=0$，将 $x_1=10-0.5x_6-0.5x_2-x_3$ 代入到原来的问题中，就可以将原问题改写作：

$$
\begin{aligned}
\min_{x_i \ge 0} \quad z = & -100 & + 5x_5 & - 7x_2 & - 2x_3 \\
\text{subject to} \quad x_4 = & \phantom{-0}10 & + 0.5x_5 & - 1.5x_2 & - x_3, \\
x_1 = & \phantom{-0}10 & - 0.5x_5 & - 0.5x_2 & - x_3, \\
x_6 = & \phantom{-00}0 & + x_5 & - x_2 & + x_3.
\end{aligned}
$$

这就回到了初始的情形，解为 $x_1=x_4=10,x_2=x_3=x_5=x_6=0$。

继续观察当前的状态，非基本变量 $x_3$ 的系数仍然是负数．可以考虑增加 $x_3$ 的值。为了保证 $x_4, x_1, x_6 \ge 0$，变量 $x_3$ 最多只能增加到 $\min ( \frac{10}{1}, \frac{10}{1} ) = 10$。

注意到，因为 $x_6$ 的表达式中，$x_3$ 的系数是正数，所以，无论怎么增加 $x_3$ 的值，都不会使得 $x_6$ 变为负数．这就是这次 $\min$ 中只有两项的原因。因为 $x_3$ 增加到 $10$ 的时候，$x_1, x_4$ 都变为零，所以，可以任选其中一个作为新的非基变量，不妨选择 $x_4$，就可以将 $x_3 = 10 + 0.5x_5 - 1.5x_2 - x_4$ 代入上述问题中，问题变形为：

$$
\begin{aligned}
\min_{x_i \ge 0} \quad z = & -120 & + 4x_5 & - 4x_2 & + 2x_4 \\
\text{subject to} \quad x_3 = & \phantom{-0}10 & + 0.5x_5 & - 1.5x_2 & - x_4, \\
x_1 = & \phantom{-00}0 & - x_5 & + x_2 & + x_4, \\
x_6 = & \phantom{-0}10 & + 1.5x_5 & - 2.5x_2 & - x_4.
\end{aligned}
$$

只需要代入 $x_5 = x_2 = x_4 = 0$，就能从这个形式中读出当前的可行解 $x_3=x_6=10,x_1=x_2=x_4=x_5=0$，以及它对应的价值为 $z = -120$。

重复操作。因为 $x_2$ 的系数是负数，可以增加它的值；但为了保持 $x_3, x_6$ 仍然是非负数，只能增加到 $\min (\frac{10}{1.5}, \frac{10}{2.5} ) = 4$

因为大括号中的最小值出现在变量 $x_6$ 的表达式中，所以，它将在 $x_2 = 4$ 时变为零．将表达式 $x_2 = 4 + 0.6x_5 - 0.4x_6 - 0.4x_4$ 代入上述问题，就可以将原问题改写为：

$$
\begin{aligned}
\min_{x_i \ge 0} \quad z = & -136 & + 1.6x_5 & + 1.6x_6 & + 3.6x_4 \\
\text{subject to} \quad x_3 = & \phantom{-00}4 & - 0.4x_5 & + 0.6x_6 & - 0.4x_4, \\
x_1 = & \phantom{-00}4 & - 0.4x_5 & - 0.4x_6 & + 0.6x_4, \\
x_2 = & \phantom{-00}4 & + 1.5x_5 & - 2.5x_6 & - x_4.
\end{aligned}
$$

仍然令非基变量 $x_4,x_5,x_6$ 为零，就可以得到当前的可行解为 $x_1=x_2=x_3=4,x_4=x_5=x_6=0$，对应的价值为 $z = -136$．

因为目标函数中所有非基变量的系数都是正数，无法继续前文所述过程以改进目标函数，所以，当前的可行解就是最优解。算法终止。
## 转动
以上就是如何求解线性规划，其中最重要的操作就是交换一个基本变量和非基本变量，称为**转动**。

假设我们当前处于某个基本可行解的状态，此时基本变量集合为 $B$，非基本变量集合为 $N$。整个松弛型线性规划的等式约束组可以写为：

$$\forall c \in B,x_c = b_c - \sum_{j \in N} a_{c,j} x_j  $$

此时，我们通过选定了一个**替入变量 $x_r$**（$r \in N$）和一个**替出变量 $x_c$**（$c \in B$）。
为了把 $x_r$ 孤立出来，我们必须要求 $x_r$ 在第 $c$ 行的系数**不为 0**，即 $a_{c,r} \neq 0$。

$$x_c = b_c - A_{c,r} x_r - \sum_{j \in N \setminus \{r\}} A_{c,j} x_j $$


我们的目标是解出 $x_r$。


$$a_{c,r} x_r = b_c - x_c - \sum_{j \in N \setminus \{r\}} A_{c,j} x_j$$

$$x_r = \frac{b_c}{A_{c,r}} - \frac{1}{A_{c,r}} x_c - \sum_{j \in N \setminus \{r\}} \frac{A_{c,j}}{A_{c,r}} x_j $$

此时，变量的角色已经发生转变：$x_r$ 变成了左边的基本变量，$x_c$ 变成了右边的非基本变量。\
我们定义**转动后**的新集合：$N' = N \cup \{c\} \setminus \{r\},B' = B \cup \{r\} \setminus \{c\}$

为了让其回归标准的松弛型表达形态（即 $x_r = b'_r - \sum_{j \in N'} A'_{r,j} x_j$），我们**强制定义新矩阵的系数**：$b'_r = \frac{b_c}{A_{c,r}},A'_{r,c} = \frac{1}{A_{c,r}},A'_{r,j\ne c} = \frac{A_{c,j}}{A_{c,r}}$



把这些新系数代入，变回标准等式：


$$x_r = b'_r - A'_{r,c} x_c - \sum_{j \in N \setminus \{r\}} A'_{r,j} x_j$$

现在主元行（新方程组的第 $r$ 行）已经重构完毕。但是，对于方程组中**其他的基本变量 $x_t$（其中 $t \in B \setminus \{c\}$）**，它们的等式右边仍然残留着旧的 $x_r$。于是将新的式子代入，这里可以用类似高斯消元的方式。

给出一个代码：

```cpp
void pivot(int r,int c,int op)//op看后面理解
{
    swap(id[c],id[r+n+op]);
    double t=-a[r][c];
    a[r][c]=-1;
    for(int i=0;i<=n+op;i++)
        a[r][i]/=t;
    for(int i=0;i<=m;i++)
    {
        if(i!=r&&abs(a[i][c])>eps)
        {
            t=a[i][c],a[i][c]=0;
            for(int j=0;j<=n+op;j++) a[i][j]+=t*a[r][j];
        }
    }
}
```
## 求解
有了转动操作后，我们应该如何选取 $r,c$ 呢，考虑选取一个系数非负的 $r$，以及一个限制最严格的 $c$。

什么是限制最严格的呢？对于一个非基本变量约束 $x_{i}= b_{i}-\sum_{j\in  N }a_{i,j}x_j=b_{i}-a_{i,k}x_k-\sum_{j\in  N -\{k\}}a_{i,j}x_j$

由于非基本变量皆为 $0$，所以有 $x_i=b_{i}-a_{i,k}x_k\ge 0$，所以有 $a_{i,k}x_k\le b_{i}$

若 $a_{i,k}\le0$ 显然成立，否则有 $x_k\le \frac{b_{i}}{a_{i,k}}$。

所以选择 $\frac {b_i}{a_{i,k}}$ 最小的约束。
## 构造
聪明的读者可能发现，例子中的构造是全为 $0$，只有当所有 $b_i\ge 0$ 才成立，所以引入 $x_0=-z$，将约束左边强制加入 $x_0$，因为 $x_0\ge 0$，所以当 $x_0=0$ 最大值时，就能解出一组合法的解。

考虑取出最小的 $b_{st}$，对 $st,x_0$ 转动一次，那么之后一定非负。

证明：

我们把第 $st$ 行方程单独拿出来看（此时 $x_0$ 前面的系数是 $+1$）：

$$x_{st} = b_{st} + x_0 - \sum_{j \in N} a_{st,j} x_j$$

$$x_0 = -b_{st} + x_{st} + \sum_{j \in N} a_{st,j} x_j$$

因为 $b_{st}$ 是最负的负数，那么 **$-b_{st}$ 必然是一个正数**！
此时非基变量（包括新换到右边的 $x_{st}$）全取 0，那么 $x_0 = -b_{st} > 0$，**主元行合法了！**。

那其他原本也是负数的行 $t$ 呢？我们用把这个新 $x_0$ 的代数式代入到其他任意第 $t$ 行中：


$$x_t = b_t + \left( -b_{st} + x_{st} + \sum_{j \in N} a_{st,j} x_j \right) - \sum_{j \in N} a_{t,j} x_j$$


合并常数项后，其他行的新常数项变成了：


$$b'_t = b_t - b_{st}$$

因为 $b_{st}$ 最负，所以 $b'_t = b_t - b_{st} \ge 0$。

**证毕**！

有了这个合法的起点，尝试让 $x_0=0$，如果不行一定无解。如果 $x_0$ 在基本变量里，强行扔到非基本变量里，然后消除影响。

然后就可以愉快的求解了。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=210;
double eps=1e-10;
double a[N][N],c[N];
int n,m,id[N],tp[N];
void pivot(int r,int c,int op)
{
    swap(id[c],id[r+n+op]);
    double t=-a[r][c];
    a[r][c]=-1;
    for(int i=0;i<=n+op;i++)
        a[r][i]/=t;
    for(int i=0;i<=m;i++)
    {
        if(i!=r&&abs(a[i][c])>eps)
        {
            t=a[i][c],a[i][c]=0;
            for(int j=0;j<=n+op;j++) a[i][j]+=t*a[r][j];
        }
    }
}
bool scale(int op)
{
    while(1)
    {
        int i=0,j=0;
        double w=1e18;
        for(int k=1;k<=n+op;k++)
            if(a[0][k]>eps) 
            {
                j=k;
                break;
            }
        if(!j) break;
        for(int k=1;k<=m;k++)
            if(a[k][j]<-eps&&(!i||-a[k][0]/a[k][j]<w||(fabs(-a[k][0]/a[k][j]-w)<eps&&id[k]<id[i]))) w=-a[k][0]/a[k][j],i=k;//输入时取负了
        if(!i) return 1;
        pivot(i,j,op);
    }
    return 0;
}
void linear()
{
    for(int i=1;i<=n+m+1;i++) id[i]=i;
    double w=-eps,t;
    int st=0;
    for(int i=1;i<=m;i++)
        if(a[i][0]<w) w=a[i][0],st=i;
    if(st)
    {
        for(int k=1;k<=n;k++) c[k]=a[0][k],a[0][k]=0;
        for(int k=1;k<=m;k++) a[k][n+1]=1;
        a[0][n+1]=-1;
        pivot(st,n+1,1);
        if(scale(1)||abs(a[0][0])>eps) 
        {
            cout<<"Infeasible";
            return;
        }
        for(int i=n+2;i<=n+m+1;i++)
            if(id[i]==n+1)
            {
                for(int j=1;j<=n+1;j++)
                    if(abs(a[i-n-1][j])>eps)
                    {
                        pivot(i-n-1,j,1);
                        break;
                    }
                break;
            }
        for(int i=1;i<=n;i++)
            if(id[i]==n+1)
            {
                swap(id[i],id[n+1]);
    		    for(int p=0;p<=m;p++) swap(a[p][i],a[p][n+1]);
    	    }
    	for(int i=n+1;i<=n+m;i++) id[i]=id[i+1];
    	for(int i=1;i<=n+m;i++) id[i]-=(id[i]>n);
        for(int i=0;i<=n;i++) a[0][i]=0;
    	for(int i=0;i<=m;i++) a[i][n+1]=0; 
        for(int i=1;i<=n;i++)
            if(id[i]<=n) a[0][i]+=c[id[i]];
    	for(int i=1;i<=m;i++) 
            if(id[i+n]<=n)
                for(int j=0;j<=n;j++) 
                    a[0][j]+=c[id[i+n]]*a[i][j];
    }
    if(scale(0))
    {
        cout<<"Unbounded";
        return;
    }
    printf("%.10lf\n",a[0][0]);
    for(int i=n+1;i<=n+m;i++)
        if(id[i]<=n) tp[id[i]]=i-n;
    for(int i=1;i<=n;i++)
    {
        if(!tp[i]) cout<<0<<" ";
        else printf("%.10lf ",a[tp[i]][0]);
    }
}
signed main()
{
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>c[i],a[0][i]=c[i];
    for(int i=1;i<=m;i++)
    {
        for(int j=1;j<=n;j++) cin>>a[i][j],a[i][j]*=-1;
        cin>>a[i][0];
    }
    linear();
    return 0;
}
```
