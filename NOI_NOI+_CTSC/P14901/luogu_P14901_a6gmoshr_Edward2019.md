怎么没题解。

考虑将给定 $n\times m$ 矩阵 $A$ 化为标准形，即:
$$
PAQ=\begin{bmatrix}
I_r  & 0\\
0  & 0
\end{bmatrix}
$$
其中 $P$ 是 $n$ 阶可逆方阵（行变换的乘积）， $Q$ 是 $m$ 阶可逆方阵（列变换的乘积）,$r=\operatorname{rank}(A)$。

$\operatorname{F_2}$ 上翻转位置 $(i,j)$ 相当于把 $A$ 加上 $e_ie_j^\top$，也就是相当于把 $PAQ$ 变成了 $P A Q + P e_i e_j^\top Q$。

定义长度为 $n$ 的列向量 $u=Pe_i$，长度为 $m$ 的列向量 $v=Q^Te_j$。则翻转 $(i,j)$ 后的矩阵等于：

$$
\begin{bmatrix}
I_r  & 0\\
0  & 0
\end{bmatrix}+uv^\top
$$
考虑分块分析 $u$ 和 $v$。

将 $u$ 和 $v$ 按标准形的分块方式划分为：
$$
u = \begin{bmatrix} x_1 \\ x_2 \end{bmatrix}, \quad
v = \begin{bmatrix} y_1 \\ y_2 \end{bmatrix}
$$
其中：
- $x_1$ 长 $r$，是 $u$ 的前 $r$ 个分量，$x_2$ 是后面部分；
- $y_1$ 长 $r$，是 $v$ 的前 $r$ 个分量，$y_2$ 是后面部分。

则矩阵相当于
$$
\begin{pmatrix} I_r & 0 \\ 0 & 0 \end{pmatrix} + u v^\top
= \begin{pmatrix} I_r + x_1 y_1^\top & x_1 y_2^\top \\ x_2 y_1^\top & x_2 y_2^\top \end{pmatrix}
$$

然后就可以分类讨论了。

### $x_2=y_2=0$

此时矩阵直接变成了这样：
$$
\begin{bmatrix} I_r + x_1 y_1^\top & 0 \\ 0 & 0 \end{bmatrix}
$$
那么考虑 Matrix Determinant Lemma，$
\det(I_r + x_1 y_1^\top) = 1 + y_1^\top x_1 $。

所以如果 $x_1\cdot y_1 = 1 $，秩会下降，否则不变。
当然这里的运算都是在 $\operatorname{F_2}$ 上讨论。

### $x2\neq0,y2\neq0$

结论：秩一定上升。

证明：首先这时 $A$ 不可能已经满秩，否则 $x_2,y_2$ 的长度都是 $0$.

因为 $y_2 \neq 0$，所以存在某个编号 $>r$ 的列和 $u$ 相等。

尝试证明前 $r$ 列和那个和 $u$ 列相等的列线性无关。

假设存在向量 $\alpha \in \mathbf{F}_2^r$ 和标量 $\beta \in \mathbf{F}_2$ 使得
$$
\begin{pmatrix} I_r + x_1 y_1^\top \\ x_2 y_1^\top \end{pmatrix} \alpha \;+\; \beta u = 0.
\tag{1}
$$
将上半部分和下半部分分开写：

**上半部分**：
$$
\alpha + (y_1^\top \alpha) x_1 + \beta x_1 = 0.
\tag{2}
$$

**下半部分**：
$$
(y_1^\top \alpha) x_2 + \beta x_2 = 0 \quad\Longrightarrow\quad (y_1^\top \alpha + \beta)\, x_2 = 0.
\tag{3}
$$

已知 $x_2 \neq 0$，在 $\mathbf{F}_2$ 上非零向量无法被非零标量零化，因此由 (3) 得到
$$
y_1^\top \alpha + \beta = 0 \quad\Longrightarrow\quad \beta = y_1^\top \alpha.
$$
代入 (2)：
$$
\alpha + (y_1^\top \alpha) x_1 + (y_1^\top \alpha) x_1 = \alpha + 2(y_1^\top \alpha) x_1 = \alpha = 0.
$$

于是 $\alpha = 0$，进而 $\beta = 0$。这说明 (1) 只有零解，即这 $r+1$ 列线性无关。又因为矩阵秩的经典性质 $\operatorname{rank}(A+B)\le \operatorname{rank}(A)+\operatorname{rank}(B)$，所以新的秩一定是 $r+1$。

### $x2，y2$ 恰好有一个不是零向量

结论：秩一定不变。

证明：我们这里只考虑 $x2\neq0$ 的情况，另一种情况是对称的。

此时矩阵为
$$
\begin{pmatrix} I_r + x_1 y_1^\top & 0 \\ x_2 y_1^\top & 0 \end{pmatrix}.
$$
所有列的后 $m-r$ 个分量全为 0，因此列空间完全由前 $r$ 列张成。  
考虑前 $r$ 列组成的 $n \times r$ 矩阵
$$
L = \begin{pmatrix} I_r + x_1 y_1^\top \\ x_2 y_1^\top \end{pmatrix}.
$$
考虑证明 $L$ 列满秩。

设 $\alpha \in \mathbf{F}_2^r$ 使得 $L\alpha = 0$。分块写出：
$$
\begin{cases}
\alpha + (y_1^\top \alpha) x_1 = 0 \\
(y_1^\top \alpha) x_2 = 0 
\end{cases}
$$
由下半部分$x_2 \neq 0$，所以只能是 $y_1^\top \alpha = 0$。代入上半部分得 $\alpha = 0$。

因此 $L$ 的列线性无关，$\operatorname{rank}(L) = r$。所以原矩阵的秩一定不变。

这样我们就做完了。把原矩阵 $A$ 高斯消元成标准形，同时维护 $P,Q$ 即可。需要注意一下实现，设 $n,m$ 同阶，这样可以做到 $O(\frac{n^3}{w})$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1010;
bitset<N>a[N],p[N],q[N],x[N],y[N];
bool fx[N],fy[N],t;
int n,m,rk;
char c;
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=0;i<n;i++)for(int j=0;j<m;j++)cin>>c,a[i][j]=c^48;
    for(int i=0;i<n;i++)p[i][i]=1;
    for(int i=0;i<m;i++)q[i][i]=1;
    for(int i=0,nw=m-1;i<min(n,m);i++){
        int u,flg=0,to=i;
        while(!flg){
            u=i;
            while(u<n&&!a[u][to])u++;
            if(u>=n){
                if(i>=nw)break;
                to=nw--;
                continue;
            }
            flg=1;break;
        }
        if(!flg)break;
        for(int j=0;j<n;j++)t=a[j][i],a[j][i]=a[j][to],a[j][to]=t;
        swap(q[i],q[to]);
        rk++,swap(a[i],a[u]),swap(p[i],p[u]);
        for(int j=i+1;j<n;j++)if(a[j][i])a[j]^=a[i],p[j]^=p[i];
        for(int j=0;j<i;j++)if(a[j][i])a[j]^=a[i],p[j]^=p[i];
    }
    for(int j=rk;j<m;j++)for(int i=0;i<rk;i++)if(a[i][j])q[j]^=q[i];
    for(int i=0;i<n;i++){
        for(int j=0;j<rk;j++)x[i][j]=p[j][i];
        for(int j=0;j<n-rk;j++)fx[i]|=p[j+rk][i];
    }
    for(int i=0;i<m;i++){
        for(int j=0;j<rk;j++)y[i][j]=q[j][i];
        for(int j=0;j<m-rk;j++)fy[i]|=q[j+rk][i];
    }
    for(int i=0;i<n;i++){
        for(int j=0;j<m;j++){
            if(fx[i]&&fy[j])cout<<"+";
            else if(fx[i]||fy[j])cout<<0;
            else{
                if((x[i]&y[j]).count()&1)cout<<"-";
                else cout<<0;
            }
        }
        cout<<"\n";
    }
    return 0;
}
```
