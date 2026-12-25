## 思路

首先考虑离线下来，我们一个一个往后面添加 $a_i$，然后把所有询问按照右端点挂在 $a$ 的下标上。

我们维护一个序列，第 $j$ 项表示区间 $[j,i]$ 的颜色数除以 $2$ 的余数，则每次添加一个数，记 $a_i$ 上一次出现的位置为 $L$，则 $j\in [L+1,i]$ 都会对序列造成影响，其余的不会影响，并且这些影响是取反。取反可以看成是进行了一个函数 $f(x)=-x+1$。

对于询问，我们可以看成是询问一个历史和。可以用矩阵 + 线段树维护。我的转移矩阵好像和其他题解不一样。

具体来说，对于第 $i$ 个叶子结点，我们维护一个向量：

$$
\begin{bmatrix}
f& g& 1
\end{bmatrix}
$$

其中 $f$ 表示除以二的余数，$g$ 表示历史和。

则取反可以看成乘上一个转移矩阵：

$$
\begin{bmatrix}
-1&0&1\\
0&1&0\\
1&0&1
\end{bmatrix}
$$

然后我们需要更新全局历史和，相当于乘上一个转移矩阵：

$$
\begin{bmatrix}
1&1&1\\
0&1&0\\
0&0&1
\end{bmatrix}
$$

时间复杂度 $O(m\log n)$。

## 实现（卡常）技巧

- 更换语言，减少 C++ 11 新特性，使用 C++ 98 提交。
- `register` 和 快读快输。
- 矩阵乘法避免使用二维数组，改为使用变量存储方便编译器进行 SIMD 优化。
- 矩阵乘法循环展开。
- 矩阵乘法将一些一定为 $0$ 的点不参与乘法。具体来说，$3\times 3$ 的矩阵 $a$ 中的 $a_{21},a_{13},a_{23}$。
- 在下传标记中，不要什么标记都下传，我们改为用一个 `bool` 数组来存储一个点是否具有标记（判断是否为单位矩阵会造成额外常数），然后对于没有标记的点，不需要下传标记，下传标记到没有标记的点的时候，直接赋值即可。
- 在全局更新历史和的时候，可以将矩阵直接乘到根节点上。

## 代码

需要 C++ 98 和 O2，[贡献一组大样例，可用于本地测试速度](https://xiezheyuan.lanzouh.com/igjZm2786d3a)。

```cpp
#include <bits/stdc++.h>
#define rint register int
#define ls (i << 1)
#define rs (i << 1 | 1)
#define mid ((l + r) >> 1)
#define getchar getchar_unlocked
#define putchar putchar_unlocked
using namespace std;

const int N = 1e6 + 5;
int n, q;

template<class T>
inline void read(T& x){
	x=0; rint f=1; char ch = getchar();
	while(ch<'0'||ch>'9') {if (ch=='-') f=-1; ch=getchar();}
	while(ch>='0'&&ch<='9') {x=x*10+ch-48; ch=getchar();}
	x = x*f;
}
template<class T>
void write(T x){
    static int sta[65];
    int top = 0;
    do {sta[top++] = x % 10; x /= 10; } while(x);
    while(top) putchar(sta[--top] + 48);
}

struct matrix{
    int n, m;
    long long a00, a01, a02, a10, a11, a12, a20, a21, a22;
    void init(int N, int M){
        n = N, m = M;
        a00 = a01 = a02 = a10 = a11 = a12 = a20 = a21 = a22 = 0;
    }
    void mkunit(int N, int M){
        n = N, m = M;
        a00 = a11 = a22 = 1;
        a01 = a02 = a10 = a12 = a20 = a21 = 0;
    }
};

matrix operator+ (matrix a, matrix b){
    a.a00 += b.a00; a.a01 += b.a01; a.a02 += b.a02;
    return a;
}

matrix simple_mul(matrix a, matrix b){
    matrix ans; ans.init(a.n, b.m);
    ans.a00 = a.a00 * b.a00 + a.a02 * b.a20;
    ans.a01 = a.a00 * b.a01 + a.a01 * b.a11 + a.a02 * b.a21;
    ans.a02 = a.a02 * b.a22;
    return ans;
}

matrix operator*(matrix a, matrix b){
    matrix ans; ans.init(a.n, b.m);
    ans.a00 = a.a00 * b.a00;
    ans.a01 = a.a00 * b.a01 + a.a01 * b.a11;
    ans.a11 = a.a11 * b.a11;
    ans.a20 = a.a20 * b.a00 + a.a22 * b.a20;
    ans.a21 = a.a20 * b.a01 + a.a21 * b.a11 + a.a22 * b.a21;
    ans.a22 = a.a22 * b.a22;
    return ans;
}

matrix t[N << 2], tag[N << 2];
bool havetag[N << 2];

void build(int i, int l, int r){
    tag[i].mkunit(3, 3);
    if(l == r){
        t[i].init(1, 3); t[i].a02 = 1;
        return;
    }
    build(ls, l, mid); build(rs, mid + 1, r);
    t[i] = t[ls] + t[rs];
}

void pushdown(int i){
    if(!havetag[i]) return;
    if(havetag[ls]) tag[ls] = tag[ls] * tag[i];
    else tag[ls] = tag[i];
    if(havetag[rs]) tag[rs] = tag[rs] * tag[i];
    else tag[rs] = tag[i];
    havetag[ls] = havetag[rs] = 1;
    t[ls] = simple_mul(t[ls], tag[i]); t[rs] = simple_mul(t[rs], tag[i]);
    havetag[i] = 0;
}

void update(int ql, int qr, matrix v, int i, int l, int r){
    if(ql <= l && r <= qr){
        if(havetag[i]) tag[i] = tag[i] * v;
        else tag[i] = v;
        t[i] = simple_mul(t[i], v);
        havetag[i] = 1;
        return;
    }
    pushdown(i);
    if(ql <= mid) update(ql, qr, v, ls, l, mid);
    if(mid < qr) update(ql, qr, v, rs, mid + 1, r);
    t[i] = t[ls] + t[rs];
}

long long query(int ql, int qr, int i, int l, int r){
    if(ql <= l && r <= qr) return t[i].a01;
    pushdown(i);
    if(ql <= mid && qr > mid) return query(ql, qr, ls, l, mid) + query(ql, qr, rs, mid + 1, r);
    if(ql <= mid) return query(ql, qr, ls, l, mid);
    return query(ql, qr, rs, mid + 1, r);
}

vector<pair<int,int> > vp[N];
int a[N], last[N], ytxy[N];
long long answer[N];

signed main(){
    read(n);
    build(1, 1, n);
    for(rint i=1;i<=n;i++){
        read(a[i]);
        ytxy[i] = last[a[i]];
        last[a[i]] = i;
    }
    read(q);
    for(rint i=1;i<=q;i++){
        int l, r;
        read(l); read(r);
        vp[r].push_back({l, i});
    }
    matrix rever; rever.init(3, 3);
    rever.a00 = -1; rever.a11 = rever.a20 = rever.a22 = 1;
    matrix uni; uni.mkunit(3, 3);
    uni.a01 = 1;
    for(rint i=1;i<=n;i++){
        update(ytxy[i] + 1, i, rever, 1, 1, n);
        update(1, n, uni, 1, 1, n);
        for(int j=0;j<vp[i].size();j++){
            int l=vp[i][j].first,id=vp[i][j].second;
            answer[id] = query(l, i, 1, 1, n);
        }
    }
    for(rint i=1;i<=q;i++) write(answer[i]), putchar('\n');
    return 0;
}

// Written by xiezheyuan
```
