# P15343 题解

## 思路

我们先考虑矩阵要维护些什么内容。

有 $f_{n+1} = p \times f_{n} + (n+1)^2 + n+1 + q \times f_{n+1-\Delta(n+1)}$，且 $\Delta(n+1)$ 的取值为 $[2,4]$，所以我们矩阵中需要 $f_{n-3}, f_{n-2}, f_{n-1}, f_{n}, (n+1)^2, n+1, 1$，由于最后求的是 $\sum\limits_{i=1}^n f_i$，所以我们还需要一个 $p_n=\sum\limits_{i=1}^n f_i$。

因此我们令求到前 $n$ 个 $f$ 时的矩阵如下：$\begin{pmatrix} f_{n-3}, f_{n-2}, f_{n-1}, f_{n}, p_n, (n+1)^2, n+1, 1 \end{pmatrix}$，我们现在就是要利用 $n$ 的信息推出 $n+1$，接下来根据不同的 $\Delta(n+1)$ 的取值来选定不同的递推方式。

当 $\Delta(n+1)=2$ 时，考虑乘上 $A=\begin{pmatrix} 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\ 0&1&0&q&q&0&0&0\\ 0&0&1&p&p&0&0&0\\ 0&0&0&0&1&0&0&0\\ 0&0&0&1&1&1&0&0\\ 0&0&0&1&1&2&0&0\\ 0&0&0&0&0&1&1&1 \end{pmatrix}$，简单解释一下这个矩阵的含义，第一列，我们让 $f_{n-2}$ 项的系数为 $1$，于是下一个 $f_{n-3}$ 的位置就变成了 $f_{n-2}$，接下来两项如此，然后 $f_n$ 按照题目给的式子表示一下即可，$p_n$ 在 $f_n$ 的基础上加上上一次的 $p_n$，接着 $(n+2)^2 = (n+1)^2 + 2(n+1) + 1$，剩下 $n$ 和 $1$ 就没必要再讲了。

当 $\Delta(n+1)=3$ 时，考虑乘上 $B=\begin{pmatrix} 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & q & q & 0 & 0 & 0 \\ 0&1&0&0&0&0&0&0\\ 0&0&1&p&p&0&0&0\\ 0&0&0&0&1&0&0&0\\ 0&0&0&1&1&1&0&0\\ 0&0&0&1&1&2&0&0\\ 0&0&0&0&0&1&1&1 \end{pmatrix}$。

当 $\Delta(n+1)=4$ 时，考虑乘上 $C=\begin{pmatrix} 0 & 0 & 0 & q & q & 0 & 0 & 0 \\ 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\ 0&1&0&0&0&0&0&0\\ 0&0&1&p&p&0&0&0\\ 0&0&0&0&1&0&0&0\\ 0&0&0&1&1&1&0&0\\ 0&0&0&1&1&2&0&0\\ 0&0&0&0&0&1&1&1 \end{pmatrix}$。

然后令初始的矩阵为 $G=\begin{pmatrix} f_{1}, f_{2}, f_{3}, f_{4}, p_4, 25, 5, 1 \end{pmatrix}$，也就是初始的时候计算到了 $n=4$ 的答案，令 $g=\lfloor\frac{k-4}{3}\rfloor,cur=4$，然后令 $res \leftarrow G \times (A \times C \times B)^g, cur \leftarrow cur+3g$，剩下的暴力地去乘，直到 $cur=n$，矩阵 $res$ 的第五项即为 $p_n = \sum\limits_{i=1}^n f_i$。

## 代码

赛时不会 Barrett Reduction，赛后加上 Barrett Reduction 和循环展开，最后一部分测试点可以卡到 0.93s 左右。

```cpp
#define _rep(i,a,b) for (int i=(a);i<=(b);++i)
#define reg register

int Mod;
u64 invm;

inline int modulo(u64 a) {
    u64 x=(u64)(((u128)a*invm)>>64);
    u64 v=(u64)(a-x*Mod);
    if (v>=Mod) v-=Mod;
    return v;
}

struct Matrix {
    int n,m;
    int mat[N][N];
    Matrix() {
        memset(mat,0,sizeof(mat));
    }
    Matrix(int n,int m) {
        this->n=n;
        this->m=m;
        _rep(i,1,n) _rep(j,1,m) mat[i][j]=0;
    }
    int* operator [] (signed i) {
        return mat[i];
    }
    friend Matrix operator * (Matrix a,Matrix b) {
        reg int n,m,p;
        n=a.n,m=a.m,p=b.m;
        Matrix mat(n,p);
        if (n==8 && m==8 && p==8) {
            _rep(i,1,n) {
                // =============================================================================
                if (a[i][1] && b[1][1]) mat[i][1]=modulo((u64)a[i][1]*b[1][1]+mat[i][1]);
                if (a[i][2] && b[2][1]) mat[i][1]=modulo((u64)a[i][2]*b[2][1]+mat[i][1]);
                if (a[i][3] && b[3][1]) mat[i][1]=modulo((u64)a[i][3]*b[3][1]+mat[i][1]);
                if (a[i][4] && b[4][1]) mat[i][1]=modulo((u64)a[i][4]*b[4][1]+mat[i][1]);
                if (a[i][5] && b[5][1]) mat[i][1]=modulo((u64)a[i][5]*b[5][1]+mat[i][1]);
                if (a[i][6] && b[6][1]) mat[i][1]=modulo((u64)a[i][6]*b[6][1]+mat[i][1]);
                if (a[i][7] && b[7][1]) mat[i][1]=modulo((u64)a[i][7]*b[7][1]+mat[i][1]);
                if (a[i][8] && b[8][1]) mat[i][1]=modulo((u64)a[i][8]*b[8][1]+mat[i][1]);
                // =============================================================================
                if (a[i][1] && b[1][2]) mat[i][2]=modulo((u64)a[i][1]*b[1][2]+mat[i][2]);
                if (a[i][2] && b[2][2]) mat[i][2]=modulo((u64)a[i][2]*b[2][2]+mat[i][2]);
                if (a[i][3] && b[3][2]) mat[i][2]=modulo((u64)a[i][3]*b[3][2]+mat[i][2]);
                if (a[i][4] && b[4][2]) mat[i][2]=modulo((u64)a[i][4]*b[4][2]+mat[i][2]);
                if (a[i][5] && b[5][2]) mat[i][2]=modulo((u64)a[i][5]*b[5][2]+mat[i][2]);
                if (a[i][6] && b[6][2]) mat[i][2]=modulo((u64)a[i][6]*b[6][2]+mat[i][2]);
                if (a[i][7] && b[7][2]) mat[i][2]=modulo((u64)a[i][7]*b[7][2]+mat[i][2]);
                if (a[i][8] && b[8][2]) mat[i][2]=modulo((u64)a[i][8]*b[8][2]+mat[i][2]);
                // =============================================================================
                if (a[i][1] && b[1][3]) mat[i][3]=modulo((u64)a[i][1]*b[1][3]+mat[i][3]);
                if (a[i][2] && b[2][3]) mat[i][3]=modulo((u64)a[i][2]*b[2][3]+mat[i][3]);
                if (a[i][3] && b[3][3]) mat[i][3]=modulo((u64)a[i][3]*b[3][3]+mat[i][3]);
                if (a[i][4] && b[4][3]) mat[i][3]=modulo((u64)a[i][4]*b[4][3]+mat[i][3]);
                if (a[i][5] && b[5][3]) mat[i][3]=modulo((u64)a[i][5]*b[5][3]+mat[i][3]);
                if (a[i][6] && b[6][3]) mat[i][3]=modulo((u64)a[i][6]*b[6][3]+mat[i][3]);
                if (a[i][7] && b[7][3]) mat[i][3]=modulo((u64)a[i][7]*b[7][3]+mat[i][3]);
                if (a[i][8] && b[8][3]) mat[i][3]=modulo((u64)a[i][8]*b[8][3]+mat[i][3]);
                // =============================================================================
                if (a[i][1] && b[1][4]) mat[i][4]=modulo((u64)a[i][1]*b[1][4]+mat[i][4]);
                if (a[i][2] && b[2][4]) mat[i][4]=modulo((u64)a[i][2]*b[2][4]+mat[i][4]);
                if (a[i][3] && b[3][4]) mat[i][4]=modulo((u64)a[i][3]*b[3][4]+mat[i][4]);
                if (a[i][4] && b[4][4]) mat[i][4]=modulo((u64)a[i][4]*b[4][4]+mat[i][4]);
                if (a[i][5] && b[5][4]) mat[i][4]=modulo((u64)a[i][5]*b[5][4]+mat[i][4]);
                if (a[i][6] && b[6][4]) mat[i][4]=modulo((u64)a[i][6]*b[6][4]+mat[i][4]);
                if (a[i][7] && b[7][4]) mat[i][4]=modulo((u64)a[i][7]*b[7][4]+mat[i][4]);
                if (a[i][8] && b[8][4]) mat[i][4]=modulo((u64)a[i][8]*b[8][4]+mat[i][4]);
                // =============================================================================
                if (a[i][1] && b[1][5]) mat[i][5]=modulo((u64)a[i][1]*b[1][5]+mat[i][5]);
                if (a[i][2] && b[2][5]) mat[i][5]=modulo((u64)a[i][2]*b[2][5]+mat[i][5]);
                if (a[i][3] && b[3][5]) mat[i][5]=modulo((u64)a[i][3]*b[3][5]+mat[i][5]);
                if (a[i][4] && b[4][5]) mat[i][5]=modulo((u64)a[i][4]*b[4][5]+mat[i][5]);
                if (a[i][5] && b[5][5]) mat[i][5]=modulo((u64)a[i][5]*b[5][5]+mat[i][5]);
                if (a[i][6] && b[6][5]) mat[i][5]=modulo((u64)a[i][6]*b[6][5]+mat[i][5]);
                if (a[i][7] && b[7][5]) mat[i][5]=modulo((u64)a[i][7]*b[7][5]+mat[i][5]);
                if (a[i][8] && b[8][5]) mat[i][5]=modulo((u64)a[i][8]*b[8][5]+mat[i][5]);
                // =============================================================================
                if (a[i][1] && b[1][6]) mat[i][6]=modulo((u64)a[i][1]*b[1][6]+mat[i][6]);
                if (a[i][2] && b[2][6]) mat[i][6]=modulo((u64)a[i][2]*b[2][6]+mat[i][6]);
                if (a[i][3] && b[3][6]) mat[i][6]=modulo((u64)a[i][3]*b[3][6]+mat[i][6]);
                if (a[i][4] && b[4][6]) mat[i][6]=modulo((u64)a[i][4]*b[4][6]+mat[i][6]);
                if (a[i][5] && b[5][6]) mat[i][6]=modulo((u64)a[i][5]*b[5][6]+mat[i][6]);
                if (a[i][6] && b[6][6]) mat[i][6]=modulo((u64)a[i][6]*b[6][6]+mat[i][6]);
                if (a[i][7] && b[7][6]) mat[i][6]=modulo((u64)a[i][7]*b[7][6]+mat[i][6]);
                if (a[i][8] && b[8][6]) mat[i][6]=modulo((u64)a[i][8]*b[8][6]+mat[i][6]);
                // =============================================================================
                if (a[i][1] && b[1][7]) mat[i][7]=modulo((u64)a[i][1]*b[1][7]+mat[i][7]);
                if (a[i][2] && b[2][7]) mat[i][7]=modulo((u64)a[i][2]*b[2][7]+mat[i][7]);
                if (a[i][3] && b[3][7]) mat[i][7]=modulo((u64)a[i][3]*b[3][7]+mat[i][7]);
                if (a[i][4] && b[4][7]) mat[i][7]=modulo((u64)a[i][4]*b[4][7]+mat[i][7]);
                if (a[i][5] && b[5][7]) mat[i][7]=modulo((u64)a[i][5]*b[5][7]+mat[i][7]);
                if (a[i][6] && b[6][7]) mat[i][7]=modulo((u64)a[i][6]*b[6][7]+mat[i][7]);
                if (a[i][7] && b[7][7]) mat[i][7]=modulo((u64)a[i][7]*b[7][7]+mat[i][7]);
                if (a[i][8] && b[8][7]) mat[i][7]=modulo((u64)a[i][8]*b[8][7]+mat[i][7]);
                // =============================================================================
                if (a[i][1] && b[1][8]) mat[i][8]=modulo((u64)a[i][1]*b[1][8]+mat[i][8]);
                if (a[i][2] && b[2][8]) mat[i][8]=modulo((u64)a[i][2]*b[2][8]+mat[i][8]);
                if (a[i][3] && b[3][8]) mat[i][8]=modulo((u64)a[i][3]*b[3][8]+mat[i][8]);
                if (a[i][4] && b[4][8]) mat[i][8]=modulo((u64)a[i][4]*b[4][8]+mat[i][8]);
                if (a[i][5] && b[5][8]) mat[i][8]=modulo((u64)a[i][5]*b[5][8]+mat[i][8]);
                if (a[i][6] && b[6][8]) mat[i][8]=modulo((u64)a[i][6]*b[6][8]+mat[i][8]);
                if (a[i][7] && b[7][8]) mat[i][8]=modulo((u64)a[i][7]*b[7][8]+mat[i][8]);
                if (a[i][8] && b[8][8]) mat[i][8]=modulo((u64)a[i][8]*b[8][8]+mat[i][8]);
            }
        } else {
            _rep(i,1,n) _rep(j,1,p) _rep(k,1,m) if (a[i][k] && b[k][j]) mat[i][j]=modulo((u64)a[i][k]*b[k][j]+mat[i][j]);
        }
        return mat;
    }
};

int T,a,b,c,p,q,m;
i64 n;
Matrix A,B,C,D;
Matrix G;

inline void init() {
    A.n=A.m=B.n=B.m=C.n=C.m=8;
    // =================================
    A[2][1]=1;
    A[3][2]=1,A[3][4]=q,A[3][5]=q;
    A[4][3]=1,A[4][4]=p,A[4][5]=p;
    A[5][5]=1;
    A[6][4]=1,A[6][5]=1,A[6][6]=1;
    A[7][4]=1,A[7][5]=1,A[7][6]=2,A[7][7]=1;
    A[8][6]=1,A[8][7]=1,A[8][8]=1;
    // =================================
    B[2][1]=1,B[2][4]=q,B[2][5]=q;
    B[3][2]=1;
    B[4][3]=1,B[4][4]=p,B[4][5]=p;
    B[5][5]=1;
    B[6][4]=1,B[6][5]=1,B[6][6]=1;
    B[7][4]=1,B[7][5]=1,B[7][6]=2,B[7][7]=1;
    B[8][6]=1,B[8][7]=1,B[8][8]=1;
    // =================================
    C[1][4]=q,C[1][5]=q;
    C[2][1]=1;
    C[3][2]=1;
    C[4][3]=1,C[4][4]=p,C[4][5]=p;
    C[5][5]=1;
    C[6][4]=1,C[6][5]=1,C[6][6]=1;
    C[7][4]=1,C[7][5]=1,C[7][6]=2,C[7][7]=1;
    C[8][6]=1,C[8][7]=1,C[8][8]=1;
    // =================================
    D=A*C*B;
    // =================================
    G.n=1,G.m=8;
    G[1][1]=a%Mod,G[1][2]=b%Mod,G[1][3]=c%Mod,G[1][4]=((i64)p*c+20+(i64)q*a)%Mod;
    G[1][5]=((i64)G[1][1]+G[1][2]+G[1][3]+G[1][4])%Mod;
    G[1][6]=25,G[1][7]=5,G[1][8]=1;
}

inline Matrix ksm(Matrix a,i64 b) {
    Matrix ans(8,8);
    _rep(i,1,8) ans.mat[i][i]=1;
    while (b) {
        if (b&1) ans=ans*a;
        a=a*a;
        b>>=1;
    }
    return ans;
}

int main() {
    read(T);
    while (T--) {
        read(a,b,c,p,q,n,m),Mod=m;
        invm=((u128)1<<64)/Mod;
        init();
        if (n==1) writeln(a%m);
        else if (n==2) writeln(((i64)a+b)%m);
        else if (n==3) writeln(((i64)a+b+c)%m);
        else {
            reg i64 cur=4;
            reg i64 g=(n-4)/3;
            auto res=G;
            if (g) res=G*ksm(D,g);
            cur+=g*3;
            while (cur<n) {
                cur++;
                if (cur%3==2) res=res*A;
                else if (cur%3==1) res=res*B;
                else res=res*C;
            }
            // cout<<"final matrix res: ";
            // _rep(i,1,8) cout<<res[1][i]<<" ";
            // cout<<endl;
            writeln(res[1][5]);
        }
    }
    return 0;
}
```
